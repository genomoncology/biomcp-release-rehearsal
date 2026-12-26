# 1671 — Main names 1.0.3

Status: COMPLETE.
Landed: 35a306d05048d4ac8856e861c1ef0ea6c8f47d80

Kind: release.
Milestone: 1.0.3.
Worth: A, because the landing gate freezes the reply formats of the version main names, and that version, 1.0.2, is published. Nothing else can land safely first.
Reported by: Ian, December 26, 2026, who asked for the fixes to public issue 299 (genomoncology/biomcp) in 1.0.3.
Files: Cargo.toml, Cargo.lock, CITATION.cff, .zenodo.json, .claude-plugin/plugin.json, site/src/data/, release/schema-baseline.json with its archive and checksum, release/schema-reviews.json, CHANGELOG.md, release/notes.md, and the recorded examples and cases that check the current version

## Outcome

Main names version 1.0.3, and its reply formats are compared with those of the published 1.0.2.

## Starts from

Commit 8a92245ad opened 1.0.2 the same way, together with another fix. Copy its version part only, and follow docs/development.md under "Publish an approved release".

## Decisions

- PM decision, December 26, 2026: the schema baseline becomes 1.0.2's own, byte for byte as at the public tag v1.0.2.
- PM decision, December 26, 2026: CHANGELOG.md gets a 1.0.3 entry with no date yet and no invented content; the two fixes add their own lines.
- Nothing says that 1.0.3 is published, and no link or install command points to it as if it were.

## Keeps

Every reply and every schema, apart from the version number. No behavior changes.

## Proof

`make schema-check` prints that it compares with 1.0.2 and passes. The cases that check the current version fail before and pass after. A search of the tree for 1.0.2 leaves only places that mean the published release, listed in the ticket.

## Where this stands

Set the workspace, package metadata, recorded replies and command map to 1.0.3.
Remove the old release date from the citation and keep published history and install commands intact.
Prove both version commands change and compare the schemas with the public v1.0.2 files.

Cargo.toml:6 still sets the published workspace version. Both commands print that value through crates/biomcp/src/housekeeping.rs:111, and scripts/schema_release.py:292 requires exact schemas when it equals the baseline version. The old cases expected the published value too.

Both updated cases failed at step 1 with actual `biomcp 1.0.2` and expected `biomcp 1.0.3`. The source and Cargo files matched public tag v1.0.2 (cf60cf43b22bd9fae2411748196cf1078b64f11d).

The version appears in the workspace and six path pins, eight locked workspace packages, plugin, citation, Zenodo, site data, 0.9 upgrade map, recipes, and recordings for version, server health, MCP initialization and skill installation. The changelog heading and citation stay undated. No schema or review changed. The baseline JSON (including SHA-256), archive and empty reviews already match the public tag byte for byte.

Remaining matches from `git grep -lFw 1.0.2`:

- Published release and installation records in CHANGELOG.md, release/notes.md, release/schema-baseline.json and the pinned install example in site/src/data/site.json.
- Behavior introduced in that release in docs/configuration.md, site data for config settings and source cautions, and the site pages for settings, labels, FAERS, FDA drug recalls, OLS and Orphadata.
- Historical observations and planning in sdlc/ideas.md, sdlc/plan.md, sdlc/planning/slices/disease.md and tickets 1671 to 1673.
- Unrelated dependency versions in Cargo.lock (sync_wrapper), site/package-lock.json and tests/interop/package-lock.json.

Run `cargo test --locked -p biomcp --test cases readme/version` and `cargo test --locked -p biomcp --test cases local/commands` for the two commands, then `make schema-check` and `make docs-check`. Full checks and landing remain with the release team.

Both cases passed on f3a6bd0301, as did `make docs-check` with the tracked files present at HEAD. The first docs run lacked the command index in its empty Git snapshot. `make schema-check` passed generation. The target that actually prints `Schema baseline: 1.0.2` is `make schema-release-check` (Makefile:360), which also passed. No release was published.
