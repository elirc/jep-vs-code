# Worked change: execute add and remove correctly

Both old paths already called the API and updated the list after success. Their problem was computing a replacement array from the captured `players` value after an await. The original setters were `setPlayers([...players, playerResponse.data])` and `setPlayers(players.filter((p) => p.id !== playerId))`. Concurrent completions could discard an addition or restore a removed player. The revised handlers use the current collection:

```js
const playerResponse = await sessionApi.addPlayer(session.id, { name });
setPlayers((currentPlayers) => [...currentPlayers, playerResponse.data]);
```

```js
await sessionApi.removePlayer(session.id, playerId);
setPlayers((currentPlayers) => currentPlayers.filter((p) => p.id !== playerId));
```

The first-session add path remains a replacement because the newly created session starts with the returned player. The existing-session path appends. Both catch API errors and call `setError` without a player state write. The blank-name guard returns before either session creation or add.

Trace table: add A starts -> API A pending; add B starts -> API B pending; B resolves -> functional append B; A resolves -> functional append A to the newest list. For remove first -> delete pending; add resolves -> append new; remove resolves -> filter old id and preserve new. For two removals, each functional filter sees the list after the other filter. For rejected operations, catch records error and state remains unchanged.

The runtime test executes the actual handler section extracted from the page, with deferred promises and a modeled functional setter. It therefore checks behavior at the handler seam. It does not prove mounted React rendering or the first-session branch under concurrent creation. The exact original page is linked in [the snapshot](snapshots/GameSetupPage.jsx.original.txt).

The paired setters are the important before/after comparison: append for a successful existing-session add and filter for a successful remove. Both receive functions, so the state transition is based on the current collection rather than the closure captured before an await. The test models exactly that distinction.
