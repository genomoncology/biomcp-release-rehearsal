# 1675 — A gene's other name opens that gene

Status: OPEN.

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a person who types a gene's real other name gets a different gene's evidence.
Reported by: a review Ian asked for on December 26, 2026, after public issue 299 ("see if we can find anything else that's related", "let's get them fixed now and bundled into 1.0.3"). Reproduced on the published 1.0.2 with real names and checked at the publisher.
Files: crates/biomcp-query/src/gene/ (name_rule.rs, get.rs, resolve.rs), crates/biomcp-query/src/protein/, crates/biomcp-query/src/article/term.rs, the gene lookup that crates/biomcp-query/src/trial.rs calls, tests/cases/same-question/gene-symbol-also-alias.yaml and other gene, protein, article and trial cases with their replies, docs pages that describe gene names, CHANGELOG.md

## Outcome

A gene name that reviewed human UniProt records list opens that gene, or its candidates, in every command, and no reply says it is for a gene whose record it doesn't show.

## What 1.0.2 does

- **Wrong gene.** `get gene CISK` opens KCNE1, but CISK is a name of SGK3 (Q96BR1). `CKIP1` opens CDKN1B, but it is PLEKHO1 (Q53GL0). `CTBP` opens TBP, but it is CTBP1 (Q13363). `CAPC` opens APC, but it is a name of both LRRC26 and SMC4. Protein and variant searches follow. After a miss in HGNC, `gene/name_rule.rs` (from `gene/get.rs` and `protein/get.rs`) drops the leading C before anyone looks at exact synonyms.
- **Wrong claim.** `search protein --gene TTF1` says "this answer is for TTF1" and shows P43699, NKX2-1, first. `--gene MST1` does the same with STK4. UniProt's gene search includes synonyms, so both rows are real hits, but the sentence is wrong. The case gene-symbol-also-alias requires that sentence.
- **Dead end.** `get gene HER1` opens EGFR. `search article --gene HER1` says absent, and `search trial --gene HER1` says not found, with no next step: neither reaches the synonym check.

## Decisions

- PM decision, December 26, 2026: one order after a miss in HGNC, in one place, for every command: exact reviewed human UniProt synonyms, and only after a clean miss there the respelling that drops a leading c. One gene opens with the notice that says so. Several come back as candidates and none is chosen. A UniProt read that fails is partial, never a miss, and never falls through to the respelling.
- The leading-c respelling stays for cMYC and its like: it ends in 1.1 (`sdlc/decisions/what-comes-in-1-1.md`), not here.
- Protein search by gene says what it searched and that rows can carry the name as another name. It names both genes when HGNC knows both. UniProt's order, rows and totals stay.
- Article and trial searches use the same resolution. Don't add spelling guesses to them.

## Keeps

Approved symbols, previous symbols and HGNC aliases resolve as now and with no new request. Withdrawn and ambiguous names as now. Every reply format.

## Proof

Cases that fail on main and pass after, for each name above, plus cMYC, ERK2, p53 and HER2 unchanged. A sweep over every reviewed human UniProt gene synonym that starts with C and isn't in HGNC: none opens a gene that doesn't carry the name. State the counts.
