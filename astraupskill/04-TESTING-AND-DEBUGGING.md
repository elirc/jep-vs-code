# Testing and debugging player handlers

The staged test reads the production page, locates the exact text from `handleAddPlayer` through the line before `handleKeyPress`, and evaluates that handler section with VM doubles. The fixture models `setPlayers` by applying a function to the current frozen array, records add/remove/create requests, and exposes deferred promises. This means the test observes actual handler control flow and functional updater behavior without pretending to mount React.

The six cases are a concurrency-oriented matrix. Out-of-order additions prove neither result is lost. Add plus delayed remove proves a new player survives a filter that runs later. Two removals prove neither deleted player returns. Rejected add and remove prove error reporting and zero state writes. Blank input proves the guard avoids network calls. First-session happy path preserves session creation, add using the created session id, replacement state, and stored session.

Debug with a call ledger: API operation, session id, player id or name, promise resolution order, setter invocation, and resulting ids. If an add disappears, inspect whether the update used a stale closure. If a remove resurrects a player, inspect whether it replaced the whole array from an old render. If a rejected request changes state, inspect whether the setter sits before the awaited call or outside the success path.

Native React rendering is unexecuted. The test does not prove first-session creation races, session changes during awaits, server authorization, or idempotency. Keep those as follow-up checks rather than expanding this evidence claim.

The deferred promises are intentional debugging tools. They let a reviewer choose completion order instead of relying on timing luck. A test that awaits each request serially would miss the stale-closure bug, so preserve the out-of-order cases when refactoring the fixture or the handlers.
