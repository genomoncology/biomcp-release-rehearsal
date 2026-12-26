# 1676 — A site count counts the trials that the search lists

Status: OPEN.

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
