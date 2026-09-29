# Solutions and review rubric

Level one solution: B resolves first and appends B to the original list; A then appends to the latest list, producing both B and A. A delayed remove filters only `first`, so `new` remains. Level two solution: rejected add or remove calls `setError` only; player ids and setter count remain unchanged. Blank input returns before create or add. These are observable contracts, not assumptions about React internals.

Level three solution: concurrent first-session creates can produce two sessions or attach players inconsistently. A client lock reduces duplicate creates but does not replace server authorization or durable idempotency. A request token can ignore stale responses after session change, but the team must decide whether ignoring a successful server mutation is acceptable. Level four solution: the mounted test validates rendering and event wiring; the VM test remains a focused ordering test with precise deferred promises.

Review rubric: 2 points for both add and remove functional setters; 2 for success-only state mutation; 2 for out-of-order behavior; 2 for blank/error paths; 1 for first-session preservation; 1 for limits. Reject review comments that call the test an expression-only check or claim three tests when six cases execute. Reject claims of session-race safety, request idempotency, or React mount coverage.

Before approval, compare [GameSetupPage.jsx](../Jeopardy-Game/frontend/src/pages/GameSetupPage.jsx) with its snapshot, inspect the test's setter model, and read the root evidence record. The bounded fix improves existing-session CRUD while leaving broader lifecycle design visible.

A reviewer should also check that the remove path passes the intended session and player identifiers to the API, rather than filtering locally first. Local-first removal can make the interface look correct while a failed remote delete leaves the server authoritative record unchanged. The staged order avoids that false success.
