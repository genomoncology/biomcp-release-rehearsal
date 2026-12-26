# 1677 — CPIC pages and older gene symbols reach every row

Status: COMPLETE.
Landed: 3bee21a4e5bd284186d1f5506b6d8e0d83ed8e0c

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

## Where this stands

- What changes: a CPIC page step carries the name CPIC was asked for, a brand with an offset resolves whenever its own total is 0, an empty CPIC gene card counts as a miss, and one request asks CPIC which previous symbols it lists. A failed read of those symbols makes the reply partial or failed. Monarch's general synonym list drops the terms that its lists by relationship hold.
- What gets deleted: the rule that skipped a brand's other names on later pages, the two requests for each previous symbol, and the separate time budget for each of them.
- What proves it: `same-question/pgx-brand-names`, `same-question/pgx-gene-alias`, `pgx/older-symbol-read-fails` and `phenotype/monarch-synonyms-once`, and live walks of Coumadin and Plavix against CPIC's own list.

Cause: `pgx/next.rs` built the page step from the typed query, and `other_names` in `pgx/search.rs` returned early for any offset. `pgx.rs` passed `gene::found`, which sees neither a status of absent nor a page in an empty card and so calls it found. `run_named` ran the whole command once for each previous symbol, each run under a new deadline.

Why it got through: the brand case read only first pages, and the gene case opened no card for a gene that CPIC lists under an older symbol.

The same kind, checked on December 26, 2026:

- CPIC's gene table (132 genes) and pair view (574 pairs) against HGNC's full list: GBA is the only symbol that HGNC has retired. CPIC has no recommendation, guideline or diplotype for GBA, so the empty sections of GBA1 are true, and they stay as they are.
- `GLUC`, the other previous symbol of GBA1, also names GBA3, so it is never tried.
- Not changed here: the other commands that try previous symbols (pathway, protein, GWAS, study, cell line, diagnostic) still take them one at a time, and there a failed read of an older symbol can still pass for a miss.
- Not changed here: `search drug` also skips the drug's other names when the typed search has an offset (`drug/aliases/search.rs`). `search drug Coumadin --source chembl --limit 1` counts 1, and the same search with `--offset 1` counts 0. Its Drugs@FDA page step carries the saved names, so that step isn't lost.

Found while building:

- The case `reach/cpic-pairs-gba` held no reply for GBA1, and passed only because a failed read counted as a miss. It now holds them. Its HGNC rows and those of `same-question/pgx-gene-alias` gained GBA3, the other gene that `GLUC` names, so the replay asks what a live run asks.
- One 20-second budget now covers the HGNC lookup and every CPIC read of a command. A very slow first download of HGNC's file can therefore leave CPIC too little time. The reply then says partial or failed and offers the same question again.
- The case runner refuses an empty list of pairs in a drug's JSON reply, because the schema declares no empty default there. So the case checks the end pages in Markdown. The schema stays as it is.

After the review of `d028a42bc`, three faults mended:

- The HGNC read that checks a gene's previous symbols takes what the command has left. When it runs out, the reply is partial, names HGNC and offers the same question again. The other commands that try previous symbols keep a new budget for that read: they still take a failed read for a miss, so less time there could turn an answer into a false absence.
- An empty CPIC card or pair page counts as a miss only when CPIC's reply was current and whole. When a saved copy couldn't be refreshed, no older symbol stands in for the gene, and the reply is partial and says that the question is open. A brand still finds its drug's pairs from there, but the reply is partial.
- ClinPGx takes the same path as in 1.0.2: the CPIC rules apply only where CPIC's own listing is asked.

Trials: `cpic-pgx/older-symbols/card-one-deadline` and `pairs-one-deadline`, `source-data-age/stale-cpic-approved-symbol` and `stale-cpic-brand`, `clinpgx-annotations/older-symbols-unread`. Each fails on `d028a42bc`. A replay reads HGNC's file once per command, so the two HGNC trials use a local publisher.

Done: every outcome above, with the cases, the changelog lines and live walks. The CPIC, phenotype, reach, same-question, pathway, gene, protein, GWAS, study, cell-line, diagnostic, help, MCP and schema cases pass, and so do formatting, Clippy, `make ratchets` and `make site-build`. Left for the full check: the rest of the suite, and `make docs-check`, whose help-route test needs the real Git history that the quick check doesn't have.
