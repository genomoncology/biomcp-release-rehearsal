# 1672 — A disease search lists only its own ontology

Status: COMPLETE.
Landed: 02a5100e5a6313638cff134d9ad3fbe021ed01cf

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a disease search gives wrong facts: it calls a body part, a sugar or a symptom a MONDO disease.
Reported by: public issue 299 on genomoncology/biomcp, part 2.
Files: crates/biomcp-adapters/src/ols/, crates/biomcp-query/src/disease/, crates/biomcp-query/src/prepare.rs, crates/biomcp-query/src/next.rs, tests/cases/disease/, tests/replies/disease/, tests/replies/same-question/, the docs pages that describe disease search, CHANGELOG.md

## Outcome

A disease search lists only terms that belong to the ontology it names, and BioMCP never suggests a command that it would itself refuse.

## Cause, found on 1.0.2

- MONDO's file holds about 26,700 terms from other ontologies, and DOID's about 4,900 (NCIT has none). OLS returns them in a search of that ontology, even with `ontology_prefix` MONDO. `ols/search.rs` (`search`) and `ols/named.rs` (`exact`) pass them on with our own label. Ticket 1147 kept such rows on purpose, with only genes in mind.
- `search disease` for fever, liver, glucose, headache and "Homo sapiens" puts HP, UBERON, CHEBI, HP and NCBITaxon terms first. With `--ontology doid`, seizure and fever put SYMP terms first and liver a UBERON term.
- The suggested `get disease HP:0002047 --ontology mondo --source ols` exits 2. `disambiguate` in `disease/ols.rs` skips only HGNC and NCBIGene IDs, while `get_supported` in `prepare.rs` accepts only MONDO, DOID and NCIT. Two rules for one question.

## Decisions

- PM decision, December 26, 2026: this overrides 1147. Imported terms are left out, gene rows too. `search disease SLC6A1` no longer lists the gene as a MONDO disease.
- PM decision: ask OLS for the ontology's own terms with its `local=true` parameter, in both searches. It works for one ontology, several, and with `exact=true`, and keeps `numFound` and paging right. Don't filter rows after paging. A row that comes back foreign all the same must not be shown as the ontology's own.
- Delete what only imported rows needed: the gene namespaces in `search_iri_id` and the HGNC and NCBIGene exception, unless something else uses them.
- PM decision: one rule for suggested commands. A suggested command that `prepare` would refuse is never sent, for every entity, at the one place where all suggestions pass. If that place can't hold it, say why and use `get_supported` in `disambiguate`.
- A phenotype ID typed into `get disease` still exits 2, but its next step is the `get phenotype` command for that ID, not a `get disease` command that is refused as well.

## Keeps

Every MONDO, DOID and NCIT term that a search returns now. Offset, limit, totals and the rule that a term named exactly as typed leads. The reply schemas. `get disease "fever"` by name.

## Proof

Cases that fail on main and pass after: fever and malignant hyperthermia in MONDO, seizure in DOID, SLC6A1, an NCIT search that doesn't change, and `get disease HP:0002047`. Record the replies from OLS. One live comparison, old against new, for 60 real disease names in the three ontologies: list every row that disappears, and show that its ID belongs to another ontology.

## Where this stands

Ask OLS for local terms on both search paths, check suggested actions before publication and redirect phenotype IDs.
Remove the imported gene parsing and the two gene exceptions.
Prove the change with recorded searches, an exit-2 correction and a live comparison of 60 names across three ontologies.

On 1.0.2, the first rows for fever, malignant hyperthermia, SLC6A1 and DOID seizure were HP:0001945, HP:0002047, HGNC:11042 and SYMP:0000124. NCIT melanoma led with NCIT:C3224. A direct HP:0002047 request exited 2 with disease help.

In the original adapter, ols/search.rs:65 and ols/named.rs:103 requested all terms in each file and treated ontology_name as proof of ownership. The old ols-source-rows case required imported genes, and disease/ols.rs:53 only suppressed follow-ups for two gene prefixes. Check ordinary pages, exact matches across ontologies, possessive spellings, ID fallbacks (OBO ID, IRI and short form), missing IDs, native non-human terms and offsets. The separate get-by-name path in ols/diseases.rs:98 already checks active MONDO IDs. HPO and SEER searches use other sources.

Both OLS search requests now use `local=true`. A foreign ID invalidates the reply before display. Typed follow-ups pass through `Action::prepare` in `next::finish` before the navigation limit. An HP ID refused as a disease points to its phenotype card. Saved searches were recorded again with `--record`. The HPO correction tests use synthetic cards at recorded request addresses. Both live cards opened. The focused run passed all 68 cases, including all 76 follow-ups in the refusal sweep.

## Live comparison

Compared published 1.0.2 with this change using `biomcp search disease NAME --ontology ONTOLOGY` at the default first five rows for each of MONDO, DOID and NCIT. All 180 pairs completed. Of 868 old rows, 820 remained and all 48 removed rows had foreign prefixes as listed below. All 860 new rows matched the ontology on their row. No NCIT row disappeared. This comparison covers first pages. The recorded lymphoma walk checks all 250 rows at two page sizes.

The 60 names were fever, malignant hyperthermia, seizure, melanoma, headache, migraine, anemia, obesity, diabetes mellitus, asthma, breast cancer, ovarian cancer, prostate cancer, lung cancer, liver cancer, cystic fibrosis, Marfan syndrome, Huntington disease, Alzheimer disease, Parkinson disease, epilepsy, hypertension, arthritis, rheumatoid arthritis, osteoporosis, psoriasis, multiple sclerosis, Crohn disease, celiac disease, Down syndrome, Fanconi anemia, lymphoma, acute myeloid leukemia, leukemia, sickle cell disease, hemophilia, thalassemia, pneumonia, influenza, tuberculosis, glaucoma, cataract, depression, schizophrenia, autism, bipolar disorder, dementia, stroke, myocardial infarction, heart failure, cirrhosis, hepatitis, renal failure, chronic kidney disease, malaria, gout, eczema, retinoblastoma, glioblastoma, neuroblastoma.

| Search | Removed from MONDO | Removed from DOID |
|---|---|---|
| fever | HP:0001945 | SYMP:0000613 |
| malignant hyperthermia | HP:0002047 | MIM:145600, MIM:601887 |
| seizure | HP:0001250 | SYMP:0000124 |
| headache | HP:0002315 | SYMP:0000504, SYMP:0000130, SYMP:0000630, SYMP:0000684 |
| migraine | HP:0002076 |  |
| anemia | HP:0001903, NCBITaxon:12939 | NCBITaxon:12939, SYMP:0000208 |
| obesity | HP:0001513 | SYMP:0020018 |
| diabetes mellitus | HP:0000819 |  |
| asthma | HP:0002099 |  |
| hypertension | HP:0000822 |  |
| arthritis | HP:0001369 | SYMP:0019169 |
| rheumatoid arthritis | HP:0001370 |  |
| osteoporosis | HP:0000939 |  |
| celiac disease |  | MIM:212750, MIM:607202, MIM:609753, MIM:609754 |
| leukemia | HP:0001909 |  |
| pneumonia | HP:0002090 |  |
| influenza |  | MIM:614680, NCBITaxon:11320 |
| glaucoma | HP:0000501 |  |
| cataract | HP:0000518 |  |
| depression |  | SYMP:0000022 |
| autism | HP:0000717 |  |
| dementia | HP:0000726, NBO:0000268 |  |
| stroke | HP:0001297 |  |
| heart failure |  | SYMP:0000292 |
| cirrhosis | HP:0001394 |  |
| hepatitis | HP:0012115 | SYMP:0000046 |
| renal failure |  | SYMP:0000731 |
| gout | HP:0001997 |  |
| eczema |  | SYMP:0000289 |
