# 1676 — A site count counts the trials that the search lists

Status: COMPLETE.
Landed: fafadc1f2dd05c46b78647a387c769f6d11c7b6f

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a trial planner is told that there are no trials where there are 558.
Reported by: a review Ian asked for on December 26, 2026, after public issue 299 ("see if we can find anything else that's related", "let's get them fixed now and bundled into 1.0.3"). Reproduced on the published 1.0.2 with real names and checked at the publisher.
Files: crates/biomcp-query/src/trial.rs, crates/biomcp-query/src/trial/ (condition.rs, site_count.rs, drug_names.rs), crates/biomcp-adapters/src/ctgov/site_count.rs, tests/cases/trial/ with their replies, docs pages on site counts, CHANGELOG.md

## Outcome

`--site-count` counts the sites of exactly the trials that the same search lists, and is complete only when that search is.

## What 1.0.2 does

- `search trial --condition 'multiple myeloma' --exact-condition --intervention bortezomib --exact-term --limit 1` finds 558. The same with `--site-count` says complete, 0 trials, 0 facilities. The site branch in `trial.rs` returns before `condition.rs` finds the registered spellings of the condition. At the registry the 558 trials have 8,150 distinct facilities.
- With several drug names, cold (melanoma, Opdivo, Libtayo, Tecentriq, Bavencio), the site count said complete with 464 trials while two name lookups had run out of time. A second run found 476. The branch returns before the check for an unfinished lookup that the list view makes.

## Decisions

- PM decision, December 26, 2026: prepare the search once, conditions, drug names, filters, notices and what is unfinished, and only then choose the view. Both views share it, so the next filter can't be forgotten in one of them.
- An unfinished site count keeps the counts it has, says partial and names the input that is unfinished.

## Keeps

A facility counted once per study, the large page, the page limit, and every reply format. A site count with nothing to prepare makes no new request.

## Proof

Cases for both faults that fail on main and pass after. For every filter that a trial search takes, one check that list and site count send the registry the same filters. Live: five real searches whose totals agree in both views.

## Where this stands

Prepare one ClinicalTrials.gov search for the trial list and the site count.
Remove the early return that skips registered condition spellings and unfinished drug lookups.
Prove both faults with recorded replies, check each filter against paired registry requests and compare five live totals.

On 1.0.2 the myeloma command above listed 558 trials and counted zero. The four-brand list was partial at 464 and the next, warm site count reached 476. In `crates/biomcp-query/src/trial.rs:85–92` the site branch returns before `send` adds registered spellings and before `unfinished_lookup` accounts for missing names. The existing site cases check pagination and duplicate sites, while the exact condition and timeout cases check only rows or totals.

The other first-page decisions are retries with typed terms, broader facility and sponsor names after zero matches, and replacing an obsolete NCT ID. The adapter also builds the condition ID parameter twice. The filter checks cover text, repeated conditions, exact spelling, condition ID, interventions, keywords, exact terms, gene, variant, criteria, acronym, official title, phase, status, study type, sex, age, country, radius, facility, sponsor, role, funding, date bounds, results, stop reason and ID. Pagination, arm projection and NCI-only filters do not select trials for a site count.

Before the fix, `cargo test --locked -p biomcp --test cases trial/site-count` passed both existing cases and the paired filter checks. The exact spelling, unread spelling, broader name and obsolete ID cases listed a study but counted zero. In the timeout case the CLI called the count complete despite a skipped MyChem source and a lookup notice for Libtayo. The replay uses a two-second command budget, with ChEMBL and label fallback disabled.

The trial list and site count now share the prepared request, registered spellings, typed-term retry, deadline, version check and partial status. The site adapter uses the list's resolved parameters and the same registry name and alias helpers. The general text-condition tip stays on the list to preserve the site reply's byte ceiling. The spelling and lookup notices appear in both views.

A review of `fc1da2be8` found two faults, both fixed since. A refused second page read as a refusal of the whole search, so the count searched again as typed and could say complete with zero trials. Now only a refused first page is searched again. Any failed later page leaves a partial count that states the trials read and matched, or a failed reply when the registry gave no total to state. With an offset, the count broadened an empty sponsor or facility search that the list did not. Both views now ask `broadens_names` in `ctgov/search_query.rs`. The cases `trial/site-count-refused` and `trial/site-count-offset` fail on `fc1da2be8`. The list has its 1.0.2 notice for a failed spelling read again; only the site count names the condition in it.

Live comparisons with `search trial --limit 1`, once with and once without `--site-count`, agreed on the following totals.

| Filters | Trials | Facilities |
| --- | ---: | ---: |
| `--condition "multiple myeloma" --exact-condition --intervention bortezomib --exact-term` | 558 | 8,150 |
| `--condition melanoma --intervention Opdivo --intervention Libtayo --intervention Tecentriq --intervention Bavencio` | 476 | 7,012 |
| `--condition "pancreatic cancer" --variant G12D --status RECRUITING` | 31 | 641 |
| `--id NCT03734029 --sponsor AstraZeneca` | 1 | 208 |
| `--id NCT01141231` | 1 | 36 |
| `--condition melanoma --intervention pembrolizumab --exact-term --country Canada --phase 3` | 15 | 2,169 |

The first four-brand count with an empty cache said partial with 464 trials and 6,913 facilities. The 476 above followed completed lookups. Registry figures can change. The focused checks cover both original faults, a failed spelling read, broader names, an obsolete ID, unchanged filters and pagination. The full check and landing remain with the manager.
