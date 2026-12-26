# 1678 — Main is ready for the 1.0.3 release

Status: COMPLETE.
Landed: c098b414208a9088273f24bbdd7d8cef60a701fb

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

## Where this stands

- **What changes:** the 1.0.3 entry in `CHANGELOG.md`, the date in `CITATION.cff`, the star count (706 to 710), the schema baseline, the plan and ten lines in `sdlc/ideas.md`; the line of 1651 goes, because 1675 did it.
- **Release notes in `release/notes.md`:** nothing to add. No reply schema has a new major version.
- **Each command in the changelog was run live on December 26, 2026,** on the published 1.0.2 and on the program of 1675's final commit. 1.0.2's disease searches timed out at the Ontology Lookup Service that day; what 1.0.2 lists comes from issue 299 and 1672. The late failure of a long site count and the hosted calls come from recorded cases (1676, 1674).
- **Schema baseline** cut from main's 1fb0fe804 with `make schema-baseline-cut` (job 5631): 331 schemas. The comparison with 1.0.2 passed before the cut. The archive did not change, so no schema did.
- **The reviewer** refused the first text for seven sentences that promised too much and four differences it left out. All are corrected, except the time of EMA lookups by name: 3 to 4 seconds now, and the figures for 1.0.2 were taken under other conditions, so the changelog claims nothing.
- If publication moves to another day, both dates change.
