# 1672 — A disease search lists only its own ontology

Status: OPEN.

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
