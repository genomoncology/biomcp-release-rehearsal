# 1673 — A drug search that finds nothing answers in time

Status: COMPLETE.
Landed: 35e692934b6c4a58b31737309138203cb6e0ed47

Kind: bug.
Milestone: 1.0.3.
Worth: A, because a search gives no whole answer in its 20 seconds, and on biomcp.org it gave none at all.
Reported by: public issue 299 on genomoncology/biomcp, part 1.
Files: crates/biomcp-query/src/drug/aliases/, crates/biomcp-query/src/drug/alias_lookup.rs, crates/biomcp-query/src/drug/widen.rs, crates/biomcp-query/src/drug/ema.rs and the other sources that call `widen::begin` or `widen::prepare`, tests/cases/drug/, tests/replies/drug/, crates/biomcp/tests/runner/drug_name_load/, docs/configuration.md if it describes this, CHANGELOG.md

## Outcome

A drug search that finds nothing answers completely within its normal time, however many names the drug has.

## Cause, found on 1.0.2

`search drug "valproic acid" --source ema` first searches EMA's file for 30 names and finds nothing. Then `aliases/search.rs` (`search`, through `with_aliases`) runs the whole search again for each name another source states. Each run widens again: it looks the name up in MyChem, which we ask at most once a second, and searches the 30 names once more. An `strace` shows one request a second for 18 seconds. With 60 seconds allowed it finishes after 58, with 2.4 seconds of CPU. All 35 names, asked with `--exact-term`, take 0.6 seconds and find nothing. Minoxidil does the same.

The fallback dates from November 5, 2026 (0661), before searches widened by themselves on November 12 (0830). Nobody took it out for the sources that now widen. Times for a drug the source lacks: Drugs@FDA 8 to 15 seconds, FDA recalls 7.5, FDA safety labelling changes 7 to 14.

## Decisions

- PM decision, December 26, 2026: after a widened search, the fallback tries only names that search did not send, each as an exact term, with no second name lookup.
- PM decision: a name the first pass left out because it may mean another drug (too short and "mostly of other things", a component of another product) is not tried by the fallback either. A name left out only for its spelling or for the name limit may be.
- Sources that don't widen keep their fallback, one plain search per name.
- PM decision, December 26, 2026, final, after a review of the formats and of the branch: no reply format changes. An **unfinished** drug search that found nothing claims no number, on every drug source. EMA and label searches leave out `page` and `result.total`. Every source whose result requires an integer total leaves out `page` and the whole `result`, which every published format allows, as a failed search does. This replaces the 1.1 line, which goes.
- **Unfinished means that something the search needed was not read:** a name lookup that failed, ran out of time or was switched off, a retry left unanswered, an archive or page left unread. It does not mean the status `partial` by itself: a search that finished and carries a coverage or date warning keeps its `page` and its 0.
- A search that finished but could not look up other names is not `complete`: it says partial and why.
- `get drug NAME --source ema` and the other callers of `with_aliases` share the code. Measure them for the same two drugs, and fix them here if they repeat the lookups too.

## Keeps

Rows found today through a name that another source states, on every source: find the cases that prove it and keep them passing. The one-a-second limit for MyChem, the 20-second default and the name limit: none is raised. The notice that lists the searched names. The hints and next steps of a search that finds nothing.

## Proof

- A case with recorded replies that counts requests for valproic acid on EMA: it fails on main and passes after, and the number of MyChem requests no longer grows with the number of names.
- A case for an unfinished EMA search with no rows: no `page`, no `result.total`, status partial. One for a source with a required total: no `page`, no `result`, status partial. One for a finished search with a coverage warning: `page` and its 0 stay.
- Live, from a fresh home, one at a time, before and after: valproic acid, minoxidil, propofol and metamizole on ema, drugsfda, fda-dsc and fda-drug-recall. Same rows, each complete, each under 8 seconds, or say which source was slow and why.

## Where this stands

Retry a safe name exactly when the first pass could have missed it. Keep plain retries on sources that never widen.
The source determines retry mode. A missing group notice no longer starts another expansion.
Every drug search now distinguishes a confirmed zero from an unfinished read before publishing a count.

The original schema question is settled. In `crates/biomcp-types/schemas/`, `drug-fda-page.json:528`, `drug-recall-page.json:235` and `drug-safety-communications.json:271` require integer totals. The same applies to `drug-crl-page.json:242`. EMA and labels use `drug-page.json:385`, which permits null, but `crates/biomcp-types/src/drug/response.rs:72` omits an unknown total. Answered by the PM decision above.

At `crates/biomcp-query/src/drug/aliases/search.rs:46-47`, the retry replaces only the name, so it widens again even for names already sent. This affects EMA, Drugs@FDA, FDA safety communications, recalls and labels. Complete response letters widen but bypass this retry. Preserve spelling and limit omissions as candidates, excluding ambiguous abbreviations and components. The existing `source-aliases` and `source-aliases-review-later` cases cover recovery through other names and `recall-empty` covers a completed zero, but none counts requests after a widened miss. EMA get uses native name matching in `name_pages/fallback.rs:71`. DDInter partner and WHO listing callbacks read their own sources directly.

Published 1.0.2, one fresh home, after `biomcp sync ema`. Ran `biomcp search drug NAME --source SOURCE` sequentially. Each cell gives seconds and total. An asterisk marks a partial reply. All others completed.

| Source | valproic acid | minoxidil | propofol | metamizole |
| --- | --- | --- | --- | --- |
| ema | 20.05 / 0* | 20.03 / 0* | 20.02 / 0* | 7.30 / 0 |
| drugsfda | 0.60 / 67 | 0.50 / 37 | 0.50 / 17 | 3.68 / 0 |
| fda-dsc | 20.75 / 0* | 14.40 / 0 | 4.49 / 0 | 1.04 / 0 |
| fda-drug-recall | 0.51 / 19 | 0.51 / 12 | 0.50 / 19 | 1.77 / 0 |

`biomcp get drug NAME --source ema` answered absent for valproic acid in 3.24 seconds and minoxidil in 1.20 seconds.

The runner registers the new cases in `crates/biomcp/tests/runner/drug_name_load.rs`. Exact retries need a method on `crates/biomcp-types/src/drug/search.rs` because the exact-term flag and snapshot are private. Reuse the name exclusions in `crates/biomcp-query/src/drug/name_fit.rs` so the two passes agree about unsafe names.

The affected suite also asserts the old empty partial page in `tests/cases/mcp/typed/drug-source-aliases-review-evidence.yaml` and `crates/biomcp/tests/runner/drug_names.jsonl`. Update those mirrors with the CLI assertions for the same replies.

The published recall get for a name also widens on each retry (11 MyChem requests for each drug). Its discovery search is built in `crates/biomcp-query/src/drug/resolve/named.rs`, so this file needs to distinguish a retry from the original get. No other get uses widened discovery for these names.

A filtered label miss can still spend the full budget on exact retries alone. The label search uses up to four native requests per spelling. The recorded 1.0.2 label probe with `--indication metamizole` timed out for both drugs, and even after removing repeated widening the valproic acid probe sent 66 label requests. The indication by itself matched no labels. Check the label filters once before retrying eligible names and skip those retries only on a current, explicit zero. Expose that check from `crates/biomcp-query/src/drug/openfda_label.rs`.

## Initial comparison before review

With `cargo test --locked -p biomcp --test cases drug-name-search/empty-`, the reduced valproic acid recording produced 18 MyChem requests before and four after. The four are the typed phrase, its structure record, the salt's base molecule valproate and the original free-text name. The spelling case also makes exactly those four requests, rejects DPA and a component name, and recovers the accented spelling. The unfinished EMA and recall cases used to show a zero page. The final decision also omits the recall result when unfinished. Existing `source-aliases`, `source-aliases-review-later`, `who-eml-name-matching`, `ddinter-partner-alias` and `recall-empty` still pass.

Same commands and order as above in a new isolated home, with a debug build. All 16 searches completed, with matching totals and matching hashes of the returned item arrays. Seconds below include process startup and exclude the initial EMA sync.

| Source | valproic acid | minoxidil | propofol | metamizole |
| --- | --- | --- | --- | --- |
| ema | 4.53 | 5.35 | 3.69 | 5.42 |
| drugsfda | 0.55 | 0.60 | 0.52 | 1.28 |
| fda-dsc | 0.92 | 0.33 | 0.16 | 0.55 |
| fda-drug-recall | 0.56 | 0.63 | 0.56 | 0.80 |

FDA safety communications used to run the same list search and name lookup for every alias. Separate cold recordings show MyChem phrase requests for 2-n-propyl-n-valeric acid and Alopexil after the original name, with one recorded FDA index URL per drug. MyChem admits one request per second. The list and typed-name reads were cached in the sequential comparison, but every new spelling still incurred that wait on 1.0.2. Label searches also widened again. With `--source openfda-label --indication metamizole`, both names produced 12 distinct MyChem requests and partial replies at 20 seconds on 1.0.2. Checking the empty filter once after widening now gives complete zeros in 1.29 and 1.32 seconds.

For valproic acid and minoxidil respectively, `get drug NAME --source fda-drug-recall` went from failed at 22.36 and 20.01 seconds with 11 MyChem requests each to absent at 8.03 and 8.62 seconds with four each. These are name lookups, not recall-number reads. EMA gets remained absent (9.16 and 5.99 seconds). WHO essential-medicine gets were complete and absent (4.31 and 4.74 seconds before, 6.27 and 4.39 after). DDInter needed a sync in a fresh home. After sync, `get drug warfarin interactions --source ddinter --partner NAME` completed locally in 0.09 seconds each. These three paths use native lookups without repeated widening.

## Review corrections and additional regressions

The shared search dispatch in `crates/biomcp-query/src/run.rs` must finish every drug search, including `drug/signals.rs`, after guidance. Put the shared rule in `drug.rs`. A coverage warning alone says nothing about unread work. A filtered miss may have no group notice. On EMA a word lookup cannot prove that the exact local match (including spaces and hyphens) would miss. Keep the identity check for all safe retries and preserve the stating record's preferred and official names. The local matching work is in `crates/biomcp-adapters/src/ema/` using the existing identity and salt rules.

The tests used to count lookups only after a group notice and to treat every partial zero alike. On 610352d06e, `alias_lookup.rs:258` assumed every sent name had been fully checked and `name_fit.rs:43` discarded preferred status. `aliases/search.rs:55` also used the notice to choose between literal and widening retries. This misses both the indication shortcut and an oversized typed request. Label application numbers have their own exact selector, unlike grouped names. Drugs@FDA uses the same three selectors, recalls use the same expression and safety communications use the same whole words in both modes. Complete response letters have no alias retry.

At `aliases/search.rs:21` the partial-status shortcut missed the separate dispatch in `run.rs:158` and the status reset in `aliases/named_get.rs:750`. It also suppressed the confirmed CBER zero. The label timeout exception in `widen.rs:196` incorrectly reported complete even when only typed matches were available. See the CLI and MCP cases for a missing quarter, a future quarter, disabled and timed-out lookups, an independent label hint and the finished Purple Book check.

The typed MCP quota check in `crates/biomcp/tests/runner/fda_signals_fallback.rs` also expects the old result for the unread archive. Preserve the notice identifying Q1 2007 and the check against offering sync over MCP. The label fixtures must echo openFDA's requested limit, including 50 on a name read. Otherwise a synthetic malformed reply makes that lookup genuinely unfinished.

The guard in `drug/alias_lookup.rs` now treats a group as sufficient only for the same selector. It checks eligibility before marking a name tried, so a later record can still establish that a short name is preferred. For EMA a request-local index collects the same brand, generic and single-salt identities as the exact scan. It checks the stored word index too for searches. A possible match still goes through the normal reader with all filters. No shared state, schema, deadline, request pace or name limit changed.

Commands below use the CLI. Run the constructed cases with `cargo test --locked -p biomcp --test cases drug-name-search/empty-`. The alias relationships are synthetic. The medicine names and identifiers are from the EMA export and the label from openFDA. Use `BIOMCP_CASE_FILTERS='drug/ drug-'` with the same test executable without its final filter for the full affected suite.

| Input | Regression case | On 610352d06e | After review |
| --- | --- | --- | --- |
| `search drug Alias-17 --source ema`, stated Lacetylleucine | `empty-ema-joined` | zero after sending the joined name | Aqneursa, EMEA/H/C/006327 |
| Same command, preferred Zinc, `drug_search_name_limit=1` | `empty-ema-preferred` | zero after sending only Alias-17 | Wilzin, EMEA/H/C/000535 |
| `search drug ibuprofen --source ema --indication narcolepsy` | `empty-ema-filtered` | expanded alternate names | no alternate MyChem lookups |
| `search drug Alias-17 --source openfda-label --limit 1`, stated NDA203567 | `empty-label-application` | zero after searching text | Jublia via application number |
| `--replay tests/replies/drug/safety-signals-archive search drug "Nonexistent medicine" --source fda-safety-signals` | `safety-signals-empty.yaml` | partial with two zeros | partial without page or result, sync offered |
| `search drug Yescarta --source drugsfda --exact-term` | `ema-retry-coverage.yaml` | partial with no page | partial with page and result totals both zero |
| `--disable-sources mychem search drug Jublia --source ema` | `ema-retry.yaml` | complete with two zeros | partial without page or total, label evidence retained |
| `--disable-sources mychem,openfda-label,chembl search drug missing --source fda-drug-recall` | `empty-recall-partial` | partial with result total zero | partial without page or result |

## Final live comparison

Ran `biomcp sync ema` and then `biomcp search drug NAME --source SOURCE` one at a time in a new home. All 16 completed. Totals and hashes of returned item arrays match the published comparison. Each cell gives seconds and total.

| Source | valproic acid | minoxidil | propofol | metamizole |
| --- | --- | --- | --- | --- |
| ema | 4.04 / 0 | 6.80 / 0 | 3.83 / 0 | 5.88 / 0 |
| drugsfda | 0.54 / 67 | 0.58 / 37 | 0.55 / 17 | 1.47 / 0 |
| fda-dsc | 1.04 / 0 | 0.47 / 0 | 0.22 / 0 | 0.92 / 0 |
| fda-drug-recall | 1.22 / 19 | 2.83 / 12 | 0.54 / 19 | 1.94 / 0 |

Outside that matrix, the recorded ibuprofen command above went from partial in 20.21 seconds with ten MyChem requests to complete in 11.85 seconds with three. The remaining cost includes 25 openFDA label reads for the original input and two Drugs@FDA reads. No alternate triggered expansion. The disabled-MyChem Jublia command took 1.34 seconds, returning partial with the label evidence. Yescarta took 0.86 seconds and retained both zeros.

For `biomcp get drug "valproic acid" --source ema`, built both sides with Rust 1.95.0 and `cargo build --locked -p biomcp --bin biomcp`. Each run had its own new HOME, XDG_CACHE_HOME, XDG_DATA_HOME and XDG_CONFIG_HOME and a fresh EMA sync before timing. All six answered absent. With the same debug profile, the returned branch and main originally both took about 12 seconds. Repeated local matching dominated CPU time. In the final paired runs main (006578d0ad) took 11.20, 11.09 and 11.49 seconds and the branch took 2.94, 3.99 and 2.96 seconds. CPU fell from 8.57–8.68 to 0.53–0.55 seconds. This comparison isolates the code change. The earlier published-versus-debug timing used different builds.

The final run passed all 513 cases with `BIOMCP_CASE_FILTERS='drug/ drug-' cargo test --locked -p biomcp --test cases`, plus 31 unit tests with `cargo test --locked -p biomcp-query -p biomcp-types -p biomcp-adapters --lib drug`. `cargo fmt --all -- --check`, `make lint` and `make docs-check` passed. The full gate remains with the manager.
