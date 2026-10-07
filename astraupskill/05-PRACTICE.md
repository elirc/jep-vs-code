# Graduated practice

Level one: predict the final ids for two existing-session additions A and B when B resolves before A. Then predict a delayed remove of `first` racing an add of `new`. Explain why each functional updater sees a different current list. Write the API calls separately from local state effects.

Level two: trace a rejected remove. Which calls happen? Does the filter setter run? What error string is stored? Repeat for blank add input and identify why the create and add APIs are both skipped. These exercises test failure and authorization-adjacent boundaries without inventing server policy.

Level three: review the first-session branch. Two clicks can both observe no session before either create resolves. Propose a lock, request token, or server-side session creation policy, and describe which state writes must be guarded. Do not change the staged source; this is a design exercise outside the six cases.

Level four: design a mounted React test that renders the page, supplies a session API, clicks Add twice, resolves promises out of order, and checks visible names. Add a session-change case where an old response arrives after navigation. State why the current VM test remains valuable even after a mounted test exists: it isolates handler ordering and makes deferred completion deterministic. Self-grade on trace accuracy, failure assertions, and honest limits.

Level five (verified seam): find the response-shape mismatch described in [04](04-TESTING-AND-DEBUGGING.md). Goal: show from source that the test double and the real client disagree about what `sessionApi.addPlayer` resolves with, and name the one-line fix.
**Check:** `grep -n "(response) =>" Jeopardy-Game/frontend/src/api/client.js` prints line 34 returning `response`; `grep -n "data:{id" tests/runtime-player-state.test.mjs` shows doubles resolving with `{data:{id:...}}`; `grep -n "success: true, data" Jeopardy-Game/backend/src/controllers/sessionController.js` shows the envelope. Your fix must change exactly one place so that every page, not only this one, gets the payload.

A strong answer records both server intent and visible state for every operation. It should say whether a request was made, whether it resolved or rejected, whether a setter ran, and which ids remained. Do not call a server mutation rolled back merely because the local setter did not run.
