# Trace lab: interleaved player operations

Start with players `[first, second, third]` and an existing session. Operation A adds `A`; operation B adds `B`; B resolves first and returns id b; A resolves second and returns id a. The API ledger is add(session-1,A), add(session-1,B). The state trace is initial -> append b -> append b,a. No player is lost because each setter is functional.

Trace table:

| Time | Event | State before | State action | State after |
| --- | --- | --- | --- | --- |
| t0 | add A/B start | first,second,third | none | same |
| t1 | B resolves | same | append b | first,second,third,b |
| t2 | A resolves | latest | append a | first,second,third,b,a |
| t3 | remove first resolves | latest | filter first | second,third,b,a |

Now trace two removes for first and second resolving in either order. Each filter removes one id from the current array, so third remains. Trace a rejection: the await throws, catch records error, and no setter executes. Trace blank input: trim yields empty, so no deferred request exists. Finally trace first-session creation and note that the replacement setter intentionally produces only the created player list.

For a senior trace, add a session change between t1 and t2. The current code has no request identity check, so a successful old response can update the new page state. Mark that as an unverified risk and propose a cancellation or generation token in a separate change.
