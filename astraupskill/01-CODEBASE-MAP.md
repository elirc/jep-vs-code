# Codebase map: setup page player lifecycle

Start at [GameSetupPage.jsx](../Jeopardy-Game/frontend/src/pages/GameSetupPage.jsx). The page owns `players`, `session`, `newPlayerName`, loading flags, and error text. `handleAddPlayer` trims input, returns for blank names, creates a session if none exists, calls `sessionApi.addPlayer`, and updates local state. `handleRemovePlayer` calls `sessionApi.removePlayer` and then removes the matching player from local state. The JSX renders the list and wires each Remove button to the player id.

There are two add paths. A first add creates a session, stores it, and replaces the empty player list with the returned player. An add to an existing session calls the same API for the current session and appends through `setPlayers(currentPlayers => [...currentPlayers, player])`. The updater is important because `currentPlayers` is evaluated when React applies the update, rather than when the async handler began. Remove uses the corresponding filter updater, preserving players appended while a delete request awaited the server.

Trace table: click Add -> trim -> session branch -> API promise -> setter -> list render; click Remove -> API promise -> filter setter -> list render; rejected promise -> catch -> error setter -> no player setter. Blank text exits before an API request or state write. The runtime test executes the exact handler section with a modeled setter, not a copied predicate.

The page does not own server transactionality or authentication. API doubles show the handler contract, while real API latency, React scheduling, first-session races, and replay behavior need additional tests. The preserved original is in `astraupskill/snapshots/GameSetupPage.jsx.original.txt`.

When reading this page, keep remote records and local records in separate columns. The API owns persistence and authorization; the component owns the displayed projection and error message. A correct trace shows when those columns can temporarily disagree and how a rejection leaves the local projection untouched.
