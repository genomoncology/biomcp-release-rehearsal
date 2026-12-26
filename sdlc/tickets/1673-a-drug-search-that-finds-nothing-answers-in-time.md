# 1673 — A drug search that finds nothing answers in time

Status: OPEN.

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a search gives no whole answer in its 20 seconds, and on biomcp.org it gave none at all.
Reported by: public issue 299 on genomoncology/biomcp, part 1.
Files: crates/biomcp-query/src/drug/aliases/, crates/biomcp-query/src/drug/alias_lookup.rs, crates/biomcp-query/src/drug/widen.rs, crates/biomcp-query/src/drug/ema.rs and the other sources that call `widen::begin` or `widen::prepare`, tests/cases/drug/, tests/replies/drug/, crates/biomcp/tests/runner/drug_name_load/, docs/configuration.md if it describes this, CHANGELOG.md

## Outcome

A drug search that finds nothing answers completely within its normal time, however many names the drug has.

## Cause, found on 1.0.2

`search drug "valproic acid" --source ema` first searches EMA's file for 30 names and finds nothing. Then `aliases/search.rs` (`search`, through `with_aliases`) runs the whole search again for each name another source states. Each run widens again: it looks the name up in MyChem, which we ask at most once a second, and searches the 30 names once more. An `strace` shows one request a second for 18 seconds. With 60 seconds allowed it finishes after 58, with 2.4 seconds of CPU. All 35 names, asked with `--exact-term`, take 0.6 seconds and find nothing. Minoxidil does the same.

The fallback dates from November 5, 2026 (0661), before searches widened by themselves on November 12 (0830). Nobody took it out for the sources that now widen. Times for a drug the source lacks: Drugs@FDA 8 to 15 seconds, FDA recalls 7.5, FDA safety labelling changes 7 to 14.

## Decisions

- PM decision, December 26, 2026: after a widened search, the fallback tries only names that search did not send, each as an exact term, with no second name lookup.
- PM decision: a name the first pass left out because it may mean another drug (too short and "mostly of other things", a component of another product) is not tried by the fallback either. A name left out only for its spelling or for the name limit may be.
- Sources that don't widen keep their fallback, one plain search per name.
- PM decision: a search that found nothing and did not finish gives no number: `result.total` is null and the reply has no `page`, as other partial replies already do. A finished search keeps 0. The schemas already allow both; if one doesn't, stop and ask.
- `get drug NAME --source ema` and the other callers of `with_aliases` share the code. Measure them for the same two drugs, and fix them here if they repeat the lookups too.

## Keeps

Rows found today through a name that another source states, on every source: find the cases that prove it and keep them passing. The one-a-second limit for MyChem, the 20-second default and the name limit: none is raised. The notice that lists the searched names. The hints and next steps of a search that finds nothing.

## Proof

- A case with recorded replies that counts requests for valproic acid on EMA: it fails on main and passes after, and the number of MyChem requests no longer grows with the number of names.
- A case for an unfinished search with no rows: no `page`, `total` null, status partial.
- Live, from a fresh home, one at a time, before and after: valproic acid, minoxidil, propofol and metamizole on ema, drugsfda, fda-dsc and fda-drug-recall. Same rows, each complete, each under 8 seconds, or say which source was slow and why.
