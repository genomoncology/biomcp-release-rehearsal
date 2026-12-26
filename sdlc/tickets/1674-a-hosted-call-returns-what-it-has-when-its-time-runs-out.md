# 1674 — A hosted call returns what it has when its time runs out

Status: COMPLETE.
Landed: 79ab3c923cbf1622718e32a6321ddd63468d7b37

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

## Where this stands

Keep the source deadline and give the hosted server a short, separate wait for the command's reply.
Remove the rule that discards a reply the moment source time runs out.
Prove this with a silent local source and a blocked settings reader, and keep the replay, cancellation and capacity checks.

On the original branch, `crates/biomcp/src/mcp/http/call.rs:252-262` uses the source deadline both to stop waiting and to reject a reply already received. The replay trial spends virtual time, so the wall clock never reaches that check. All hosted tool calls share this waiter, including calls that wait for a slot, use a longer source budget or pay for trial pacing. A slow last source can leave partial results or a failed command. A blocked settings read leaves no reply. Client departure and shutdown must still cancel work. Plain HTTP waits on `recv()` in the same file and stdio delivers `Event::Completed` in `mcp.rs` unless explicitly cancelled. Neither checks the source deadline again.

On unchanged 1.0.2 code at `006578d0ad`, `BIOMCP_CASE_FILTERS="silent-source-at-deadline whole-call-deadline replay-partial-at-deadline" cargo test --locked -q -p biomcp --test cases` returned the bare `-32000 Tool deadline exceeded` for both hosted cases. The blocked reader returned after 2.035 seconds. The same silent proxy passed on stdio and plain HTTP, and the replay partial passed. The source expectation comes from `protein/slow-uniprot.yaml`.

The hosted waiter now stops source work at the original deadline and allows one second from that deadline for the reply. An explicit cancel ends both waits. The fallback gives the effective budget and keeps its code, prefix and reason. Retry advice is conditional because `cache_request.rs` saves eligible source replies as they arrive, but a server can disable caching or fail to store a reply.

The silent proxy now returns a failed command naming UniProt with `deadline-exceeded`. The blocked reader kept the typed error with the two-second budget and retry guidance, within four seconds, and the server answered again. Stdio, plain HTTP and replay still passed. The test uses isolated local sockets and the 1.0.2 source tree. No external source or public server was needed.

The focused run passed with Rust 1.95.0. The case filters `mcp-hosted/ mcp-http/ mcp-parity/ mcp-call-queue/ protein/slow-uniprot` passed 254 cases, `mcp::` passed 9 unit tests, and fetch `transport:: record::command_budget:: quotas::` passed 39 tests. Two tests were already ignored. Formatting, Clippy and `make docs-check` passed. The first documentation run had an empty Git commit for tests that clone HEAD. The repeat used a snapshot verified against the worktree's Git tree. The full check and landing remain with the manager.
