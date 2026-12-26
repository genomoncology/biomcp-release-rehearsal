# 1677 — CPIC pages and older gene symbols reach every row

Status: OPEN.

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a pharmacogenomics curator who follows BioMCP's own next step loses six of seven drug-gene pairs.
Reported by: a review Ian asked for on December 26, 2026, after public issue 299 ("see if we can find anything else that's related", "let's get them fixed now and bundled into 1.0.3"). Reproduced on the published 1.0.2 with real names and checked at the publisher.
Files: crates/biomcp-query/src/pgx.rs, crates/biomcp-query/src/pgx/ (search.rs, next.rs), crates/biomcp-query/src/gene/name_rule.rs (the previous-symbol part only), crates/biomcp-adapters/src/cpic/, crates/biomcp-adapters/src/monarch/phenotype/sections.rs, crates/biomcp-query/src/phenotype/sections.rs, tests/cases/pgx/ and tests/cases/phenotype/ with their replies, CHANGELOG.md

## Outcome

Every page and next step of a CPIC search reaches the rows that the first page counted, and a gene that CPIC lists under an older symbol opens.

## What 1.0.2 does

- `search pgx --source cpic --drug Coumadin --limit 1` finds warfarin and 7 pairs. Its own next page, `--offset 1`, says complete, total 0. Plavix does the same with 2. The page step is built from the typed name, and `pgx/search.rs` doesn't look names up when there is an offset.
- `search pgx --gene GBA1 --source cpic` finds a pair under GBA and offers `get pgx --gene GBA`, which says "CPIC has no gene record for GBA1". CPIC has GBA. An empty card counts as found in `pgx.rs`, so the previous symbols are never tried.
- `search pgx --gene ARX --source cpic` takes 23 seconds: two requests for each of 12 symbols at one a second. One request with all 12 takes 0.3 seconds.
- Small, same kind: `get phenotype HP:0001250 synonyms --source monarch` counts 6 synonyms where there are 3, and lists each once without its relationship and once with it.

## Decisions

- PM decision, December 26, 2026: page steps carry the name that CPIC was asked for, with all filters. A typed brand with an offset resolves like the first page when the typed name's own total is 0. The total decides, never the number of rows, so a true end page stays an end page.
- The approved symbol is asked first. On a miss, all previous symbols go in one escaped request, under the one deadline, and the established order picks. Totals of different symbols are never added.
- A read that fails is never taken for "no record".
- Monarch: a synonym with a relationship replaces the same text without one, before counting and paging. Different relationships for one text all stay.

## Keeps

Level filters, letter-case matching, the one-a-second limit for CPIC, real empty cards and end pages, and every reply format.

## Proof

Cases for each fault that fail on main and pass after. Live: walk Coumadin and Plavix page by page to the end and compare with CPIC's own list; ARX with its request count and time.
