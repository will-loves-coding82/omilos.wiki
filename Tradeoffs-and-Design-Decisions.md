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
Omilos uses AWS AppSync to implement real-time capabilities between connected clients and TanStack Query to manage each user's cache keys to ensure their data remains up to date when something changes.

### Why AppSync?
AppSync abstracts away of lot of low level implementation when building websockets. At first, I considered making my own websocket using Golang which would have been entirely reasonable for this project. However this would mean managing client connections/disconnections, authentication, and custom fan-out logic across different events. With AppSync, all of this is handled automatically at scale.


### Why TanStack Query?
TanStack Query offers several benefits, especially when dealing with client components that need to fetch data directly. It provides APIs that monitor/manage the lifecycle of the data as it travels the network and manages server state automatically through caching strategies.


### How do these work together?
When any user opens an event, this begins a handshake request to the AppSync endpoint to open a persistent channel so they can publish and subscribe messages. For additional security, AppSync is configured so that each user's Clerk JSON Web Tokens are sent in the request's authorization header and verified against Clerk's discovery endpoint. This ensures that only authenticated users can communicate over AppSync.

At this point, when one user performs an action such as editing a member's role, this action is sent over the channel so that other subscribed clients can listen to those changes and update their UI with the freshest data. While it might be trivial to simply invalidate the user's cache key, this can lead to unintended side effects.

For example, let's say that you and another user happened to trigger a change that should udpate the stops cache on both your clients. While your mutation is in-flight, the other user's message arrives via the websocket channel and triggers an immediate refetch, overwriting any optimistic updates on your end before yours settles. To fix this, the client code will map incoming messages to their query keys - and each of these mapped query keys get stored temporarily in a pending hash table indicating that we should wait to invalidate until no mutations you incurred are in flight. A mutation cache observer will listen to the cache for any event changes, especially when your request settles, to check if there are no mutations. If so, then we invalidate all pending query keys, otherwise we wait.

This means that while you're mutating data, other member's changes won't appear a few hundred milliseconds later than they otherwise would which is much better than seeing a visual snapback.



 