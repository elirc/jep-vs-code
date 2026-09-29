# Concepts: functional state updates and CRUD boundaries

A player id is the update identity. Add creates a server player and then adds that returned record to the local collection. Remove deletes by id on the server and then removes the same id from local state. The client must respect the order of those side effects: a failed request must not claim success locally, while a successful request should not leave a stale card visible.

Functional state updates solve a specific concurrency problem. If two add handlers start from the same rendered array and each computes `[...players, newPlayer]` from its closure, the later completion can overwrite the earlier player. `setPlayers(currentPlayers => [...currentPlayers, player])` asks React for the latest pending state when applying the updater. Remove uses `currentPlayers.filter`, so a delayed delete does not discard an addition that completed while the delete awaited the API.

This is not a transaction. The server mutation and local setter are separate effects. A network response can arrive after the user changes sessions; the current handler does not prove that such a response is still relevant. Replaying an add can create duplicates unless the API supplies an idempotency policy. First-session creation also has a race if two adds see no session and both create one. Those are explicit limits.

Authorization remains server-owned. The page passes session and player ids but does not establish who may remove a player. Error handling displays a message and leaves state unchanged for rejected calls. A review should check whether a failed server delete can be retried safely and whether stale session responses need cancellation or request tokens.
