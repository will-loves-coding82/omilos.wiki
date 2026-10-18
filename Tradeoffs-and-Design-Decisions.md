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
When it comes to real time collaboration, one of the biggest problems occurs when two or more requests want to update the same resource. In the case of reordering event stops, it's very likely that any single stop can undergo several writes. To accomplish reordering, the frontend and backend agree on a fractional-indexing system. This provides a performant way to update the list without having to recalculate the entire sort order for every other element. While this approach greatly reduces the chances of collision - say two editors happen to move the same stop to an identical position with an identical fractional index key - it doesn't guarantee 100% uniqueness.

The obvious solution to this would be to introduce a row level lock `SELECT FOR NO KEY UPDATE`. In a traditional sense, a transaction trying to edit a stop's order would have to wait for another transaction to commit its changes. This helps with serializability and deterministic updates so that users don't work with stale data. But in large connection pools where multiple users edit the same data, this pessimistic locking can potentially lead to connection starvation and bad user experience. 

My goal here was to prioritize low latency. So I settled with a slightly different approach - the happy path (almost). The idea here is that we use jittering when generating the fractional indexes. This introduces randomness so that even when two clients happen to move a stop to the same position, slight deviations will almost always ensure unique keys and the stops still adhere to our sorting constraints. No locks required. But in the rare chance the keys are the same, we want to ensure the clients see a deterministic ordering of stops going forward. The fix here is to introduce suffix validation; this involves adding a unique identifier like a user's ID at the end of the key so that we avoid collisions in the first place. 