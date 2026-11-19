## User Roles and Permissions
The concept of roles in this application is applicable when discussing events. An event is created by a host - anyone can be a host so long as they are the ones who created it in the first place. A host can invite a limited set of members each of whom can be delegeated either an Editor or Viewer role. 

### How it's represented
1. A policy engine that sits in front the events API in the backend
2. An isomorphic authorization library that restricts data and components in the frontend

Each one defines a set of roles, actions, and resources. By laying this out in a structured and consistent format, I can easily configure the permissible action space for any given role.

### How permissions are enforced in an event
Once a user navigates to an event, a few crucial things happen in sequential order:
1. A GET request is sent to the events details endpoint which first checks if the user is a member.
2. The response will include a payload that tells the client what role they are assigned to for this event.
3. The client will consume this metadata and enforce the role's permission across the user interface, preventing unauthorized access to sensitive or restricted actions/components.
4. All API calls afterwards are intercepted by a middleware that checks the user's assigned role. If the caller making this request has the right to perform a specific action on the requested resource, they can proceed. Otherwise, a 401 Unauthorized Error is returned.


## Reordering Events
To accomplish reordering, the frontend and backend agree on a fractional-indexing system. This provides a performant way to update the list without having to recalculate the entire sort order for every other element. While this approach is nice, it does come with a glaring issue. One of the biggest problems occurs when two or more requests want to move a different stop to the same position. When this occurs, you can end up with duplicate keys and so fractional-indexing fails in these scenarios.

The obvious solution to this would be to introduce a row level lock `SELECT FOR NO KEY UPDATE`. In a traditional sense, a transaction trying to edit a stop's order would have to wait for another transaction to commit its changes. This helps with serializability and deterministic updates so that users don't work with stale data. This approach works although it requires more server-side validation. However, in large connection pools where multiple users edit the same data, this pessimistic locking can potentially lead to connection starvation and bad user experience. 

My goal here was twofold: Minimize collisions and provide low latency. So I settled with a slightly different approach - the happy path (almost). The idea here is that we use jittering when generating the fractional indexes. This introduces randomness so that even when two clients happen to move a stop to the same position, slight deviations will almost always ensure unique keys and the stops still adhere to our sorting constraints. No locks required. But in the rare chance the keys are the same, we still want to ensure the clients see a deterministic ordering of stops going forward. The fix then is to introduce something called suffix validation; this involves adding a unique identifier like a stop's ID or a user's ID at the end of the key so that we avoid collisions in the first place. 


## Real-time Updates
Omilos uses AWS AppSync Events to push changes to everyone viewing an event, and TanStack Query to keep each client's cached data up to date.

### Why AppSync?
A custom WebSocket server in Go would have been a reasonable choice for this project. However, it would have meant building connection and reconnection handling, authentication, and fan-out to every event's subscribers ourselves. AppSync Events provides all of that as a managed service that scales on its own, so the app only has to publish messages and subscribe to channels.

### Why TanStack Query?
Most of the event page is client components that fetch their own data. TanStack Query caches that data and tracks each request through its lifecycle. It also has APIs to mark cached data stale and refetch it, which is what the real-time layer is built on.

### How they work together
Connecting
When a user opens an event, the client opens a WebSocket to AppSync and subscribes to that event's channel, /events/<eventId>. AppSync is configured with Clerk as an OIDC provider:

Every connection, subscription and publish request carries the user's Clerk session token (a JWT).
AppSync checks each token's signature against Clerk's published keys.
Only signed-in users can connect.

### Publishing changes
When a user makes a change, such as reordering stops or editing a member's role, this happens:

A server action writes the change through the Go API.
If the write succeeds, the server publishes a short message to the event's channel, such as { "type": "stops" }.
Every subscribed client receives it and maps the message type to the query keys it affects. For example, stop_deleted refreshes both the stop list and the event.
Those queries are invalidated and refetched from the API.
Messages only say what changed and never carry the data itself, so the API remains the single source of truth.

Role changes also open a modal for the affected user, asking them to refresh so their new permissions apply.

### Avoiding snap-back during your own edits
Invalidating a query as soon as a message arrives can undo your own optimistic updates. For example:

You drag a stop to a new position. The UI updates immediately, before the server has confirmed it.
While your request is in flight, another member's change triggers a stops message.
Refetching right away returns the stop order from before your write committed. Your stop jumps back to its old position.
Your request finishes, the data refetches again, and the stop jumps forward again.
The same thing happens when you make two edits in quick succession: your first edit's own message refetches data that doesn't yet include your second edit.

To prevent this, the hook queues invalidations while you have changes in flight:

- Queueing: Incoming query keys are added to a pending map. Keys are deduplicated, so several messages for the same data cause only one refetch.
- Fast path: If no mutation is running, which is the usual case, the keys are invalidated immediately.
- Waiting: Otherwise, a listener on TanStack Query's mutation cache checks after every mutation update. Once no mutations are running, it invalidates all queued keys at once.
The trade-off is that while you're editing, other members' changes appear a few hundred milliseconds later than they otherwise would. That's much better than a visible snap-back.

### Reconnecting
If the connection drops, the client reconnects with exponential backoff, starting at 1 second and capped at 30 seconds. Each attempt uses a fresh Clerk token. AppSync doesn't replay messages that were missed, so after a reconnect the client refetches the event, its stops and its members once to catch up.

### Location sharing
Live locations use a separate channel, /locations/<eventId>. Clients publish their own position every 30 seconds while sharing is on. Each client keeps other members' positions in local state rather than in TanStack Query, because they change constantly and never need to be fetched from the API.

### Current limitations
AppSync doesn't yet check event membership on subscribe, so any signed-in user could subscribe to any event's channel.
Any signed-in client could publish to the events channel. The potential fix is to publish from the Go backend using IAM credentials.



 