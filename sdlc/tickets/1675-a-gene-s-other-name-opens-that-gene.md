# 1675 — A gene's other name opens that gene

Status: COMPLETE.
Landed: 5d3c766d52ed75741dc86e27e3759ca900639837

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

## Where this stands

Check exact reviewed human UniProt names after HGNC misses, including in article and trial searches, and say which name a protein search used.
Remove the three separate decisions to try another spelling first and the claim that every protein hit belongs to one gene.
Prove the reported names and nearby controls through the commands and compare every eligible C synonym with its reviewed records.

On the starting revision, gene/name_rule.rs:208, gene/get.rs:293 and protein/get.rs:288 try the shorter name before asking UniProt. Article/term.rs:53 and trial.rs:460 stop after HGNC. The existing spelling case has no competing exact name, and gene-symbol-also-alias requires the misleading notice without checking the first row. Include gene/mod.rs for the shared exports. The shared rule also serves variant, study, pathway, PGx, cell line, diagnostic gene and GWAS queries. The FDA companion biomarker filter separately offers alternative literal spellings. It is outside the gene inputs covered here.

### Results

The unchanged main executable returned KCNE1 for CISK, CDKN1B for CKIP1, TBP for CTBP and APC for CAPC. CISK also gave protein P15382 and ClinVar term KCNE1[GENE]. HER1 stopped at HGNC in article and trial search. TTF1 and MST1 protein searches claimed one gene while showing the other gene first. The supplied published executable was for Linux, so the before and after commands used the same build host and the starting revision c91f9eebdb for the before run.

The live commands and the 523 focused cases now pass. CISK gives SGK3, Q96BR1 and SGK3[GENE]. CKIP1 gives PLEKHO1 and CTBP gives CTBP1. CAPC offers SMC4 and LRRC26. Both HER1 searches reach EGFR. TTF1 and MST1 keep the native first rows P43699 and Q13043 and name NKX2-1 and STK4. A single unshared primary protein match keeps the compact reply with the searched gene in the query and row. A failed synonym read stays partial. The spelling controls cMYC, c-MYC and MST-1 and HGNC names ERK2, p53 and HER2 still resolve.

For the sweep, the reviewed human UniProt export (organism 9606, reviewed true, accession, gene_primary and gene_synonym) contained 20,429 records and 3,506 distinct C synonyms ignoring case. HGNC listed 3,261 as symbols, previous symbols or aliases, and the recorded withdrawn table listed one further name. Of the 244 left, 36 also matched an HGNC name after removing C. Each name ran alone through get gene with the complete HGNC table, the recorded withdrawn table, and exact search replies built from the export's accessions, primary names and synonyms. MyGene summaries were off. Comparing each answer's full symbol set with the export gave 238 resolved and six ambiguous, zero missing or wrong. Seven names had two records, one pair for the same gene. Using individual inputs keeps CNA in the ID position.

The first combined check exposed the missing empty UniProt recording in the PubTator scope case, an unjoinable PDF hit in the synthetic HGNC subset and the protein reply size constraint. The case now includes the existing empty recording, an unjoinable exact hit stops spelling fallback, and the size check is unchanged. No limits changed. The docs tests clone the source and require a complete Git snapshot. The full check and landing remain with the manager.

### After the first review

A review found six ways an exact name could still choose a gene it had not settled. The rule is now that a UniProt name settles a gene only when the read was current, whole and readable, and only for the gene that itself carries the name. The adapter (uniprot/gene_name.rs) reads every page and keeps each entry's genes apart. The resolver (gene/name_rule.rs, `fallback`) decides once for every command.

1. The name belongs to the gene that lists it. H2ABBD opens H2AB3, H4FO opens H4C15 and SCYA4L2 opens CCL4L2, in gene cards and in article and trial searches.
2. A gene that HGNC does not list, or that has no symbol, stays in the reply by name. The matched genes are offered, none is chosen, and the reply is partial.
3. A record whose gene names cannot be fully read leaves the name open. No other spelling is tried.
4. An expired answer that could not be refreshed can show a gene, never that none exists.
5. The search is read to its end. If the end cannot be read, the genes found so far are candidates.
6. With UniProt switched off, cMYC still opens MYC, and the reply is partial and says that UniProt's names were not checked. Article and trial searches say the same instead of reporting an absence.

`search protein --gene NF15S2` now also names STK4. A name with a space, such as "c MYC", is put in quotes for UniProt before another spelling is tried.

The cases are gene-in-shared-entry, gene-name-unsettled, gene-spelling, gene-uniprot-synonym and gene-symbol-also-alias in tests/cases/same-question, and the trials source-data-age/stale-gene-name-miss and stale-gene-name-hit. All but the stale hit, which guards what already worked, fail on 50393e517.

A new sweep used the reviewed human UniProt export of December 26, 2026 (20,429 entries, 68 with several genes) and HGNC's complete and withdrawn files. Each name ran alone through get gene, and the genes offered were compared with the genes whose own block carries the name.

- 306 names starting with C that HGNC does not list (synonyms, locus and ORF names): 300 opened the one gene and 6 offered every gene. One more, C1orf193, is withdrawn in HGNC and stays withdrawn.
- 433 names from entries with several genes: HGNC does not list 35 of them. 26 opened the one gene, 8 offered every gene and 1 found nothing: "H3FC HIST1H3C", two names that UniProt holds as one. HGNC lists the other 398 and answers for them as before. For 26 of those its genes differ from UniProt's, such as CCL4L, which is CCL4L1 in HGNC.
- Two further groups, 109 names: all 53 names that UniProt gives to a gene HGNC does not list were left open with that gene named, and all 56 names whose other spelling names an HGNC gene gave the genes that carry the name itself.
- No name opened or offered a gene that does not carry it.

One test expected the old rule. The batch case tests/cases/gene/multi-id.yaml used PDF as its absent name, but UniProt gives PDF to two genes that the case's small HGNC table lacks, so by point 2 it is unsettled. The case now uses NOTAREALGENEX, which UniProt does not list.

Joined with ticket 1677 (December 26, 2026): `run_named`, `run_named_for` and `run_listed` are thin entries to one shared `run_by_rule`, which takes both what the name is used for and the source's own listing of previous symbols. A CPIC command therefore spends one budget on HGNC, UniProt and CPIC. Two steps for HER1 on CPIC in `same-question/gene-uniprot-synonym` cover the two rules together.
