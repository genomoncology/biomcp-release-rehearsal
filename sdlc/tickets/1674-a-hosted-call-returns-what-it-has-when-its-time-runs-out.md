# 1674 — A hosted call returns what it has when its time runs out

Status: OPEN.

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a person asking on a hosted server gets no answer at all, where the command line shows what it found.
Reported by: Ian, December 26, 2026 ("If there's any known related bugs, let's get them fixed now and bundled into 1.0.3"), after `search drug "valproic acid" --source ema` and the same for minoxidil ended on biomcp.org in a bare "Tool deadline exceeded". Seen before on December 24 (sdlc/ideas.md).
Files: crates/biomcp/src/mcp/http/call.rs, crates/biomcp/src/mcp/protocol.rs, crates/biomcp-fetch/src/cancellation.rs, crates/biomcp/tests/runner/hosted_deadline.rs, docs/configuration.md, sdlc/ideas.md, CHANGELOG.md

## Outcome

A hosted call whose sources use up its time returns the reply it has, partial and naming what did not answer, as the command line does.

## Cause, read in the code

In `mcp/http/call.rs` the worker and the thread that waits for it share one end (`Cancellation::hosted`). A command that works until its deadline finishes building its reply a moment after the waiter has given up, so `protocol::timeout` goes out instead. The trial `mcp-hosted/replay-partial-at-deadline` covers this only in replay, where time is virtual. See it fail in real time first.

## Decisions

- PM decision, December 26, 2026: source work still ends at the call's deadline. The waiter then allows a short, fixed time for the reply alone, at most 2 seconds, and takes the reply if it comes. No source request starts or goes on in that time.
- A worker that still hasn't answered then gets the timeout error as now: code -32000, the same leading text and the same `data.reason`, because front ends rely on them. After the leading text it says how long the call had, and that repeating it may finish because answers already read are kept. Say that only if it is true.
- A client that leaves, a server shutdown and an operator's cancel end the call at once, as now.
- The command that uses the last of its time keeps its own format: no new field.

## Keeps

`command_timeout_seconds` and its 20-second default, slow sources' own longer budgets, queue time counted against the call, capacity limits, and that a timed-out worker keeps its slot until it stops.

## Proof

- A hosted trial in real time, with a short `command_timeout_seconds` and a source that never answers: a partial or failed reply naming the source, not a JSON-RPC error. It fails on main.
- A worker that never returns still gets the timeout error, within the deadline plus 2 seconds.
- Stdio MCP and plain HTTP checked for the same fault: fix it there too if they have it, or say why they don't.
