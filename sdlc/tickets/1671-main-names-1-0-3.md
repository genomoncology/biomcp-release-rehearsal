# 1671 — Main names 1.0.3

Status: OPEN.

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
