# 1678 — Main is ready for the 1.0.3 release

Status: OPEN.

Kind: release.
Milestone: 1.0.3.
Worth: A, because the fixes in 1.0.3 reach nobody until it can be released.
Files: CHANGELOG.md, CITATION.cff, release/schema-baseline.json and its archive, release/schema-reviews.json, site/src/data/site.json, sdlc/plan.md, sdlc/ideas.md

## Outcome

Main holds everything a 1.0.3 release needs, so that the release run only confirms it.

## Decisions

- Nothing here publishes: no tag, no release, no upload, no website deploy. Those wait for Ian's yes.
- The changelog says what changes for a person who uses BioMCP, in the form of the 1.0.2 entry: plain words, what was wrong, what happens now. It covers the seven tickets of 1.0.3.
- It says plainly what is different: some replies that said complete now say partial.
- The schema baseline is cut with `make schema-baseline-cut`, never `recut`, because the present one is what 1.0.2 published.
- What was found on the way and is not in 1.0.3 becomes one line each in `sdlc/ideas.md`.
- No program code changes.

## Proof

- Each changelog line is checked by running what it describes, on the published 1.0.2 and on the program built from main.
- `make changed-schema-release-check` passes before the cut and `make schema-release-exact` after it.
- The landing gate passes on the final commit.
