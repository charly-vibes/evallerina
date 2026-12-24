# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- evallerina-8li — Revalidate :free model registry — 3 of 4 models return http_error on 100% of cells (status: open; priority: 1; age: 59d)
- evallerina-9yy — Implement Hegel property tests (status: open; priority: 1; age: 38d; blocked by: evallerina-w6l)
- evallerina-w6l — Research: Hegel property-based testing plan (antithesis-research) (status: open; priority: 1; age: 38d)
- evallerina-17o — Persist tier-2 rotation JSONL + dashboard into reports/ in-repo (status: open; priority: 2; age: 59d)
- evallerina-a3a — Resolve 'openrouter/free' model-id provenance; record concrete resolved id per trial (status: open; priority: 2; age: 59d)
- evallerina-a5x — Enroll evallerina in ddl gates standard (status: in_progress; priority: 2; age: 0d)
- evallerina-cc1 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 2; age: 38d)
- evallerina-e4r — feedback: adopt genesis::feedback (new feedback subcommand) (status: open; priority: 2; age: 27d)
- evallerina-el4 — doc-audit routing: tokens don't distinguish tools sharing a repo (ah/espectacular) (status: open; priority: 2; age: 65d)
- evallerina-vvt — ablate: schedule ablation cells in the weekly tier-2 rotation (status: open; priority: 2; age: 59d)
- evallerina-1h8 — Route ERR_ENVELOPE_HINT_BLINDNESS signal to genesis AIX (cross-repo, needs authorization) (status: open; priority: 3; age: 59d; blocked by: evallerina-8li, evallerina-a3a)
- evallerina-41g — ablate: wire AblationReport deltas into ddl-family-evaluation value plan (status: open; priority: 3; age: 59d; blocked by: evallerina-vvt)
- evallerina-73q — Validation + dogfood rotation (add-ecosystem-doc-evals phase 6) (status: open; priority: 3; age: 65d; blocked by: evallerina-t7n)
- evallerina-jzq — Doc-findability scenarios: testaruda, ah (post-turu extension) (status: open; priority: 3; age: 65d)
- evallerina-t7n — Edge-exploration scenarios + classifier (add-ecosystem-doc-evals phase 5) (status: open; priority: 3; age: 65d)

## Blocked / waiting

- evallerina-9yy — Implement Hegel property tests (status: open; priority: 1; age: 38d; blocked by: evallerina-w6l)
- evallerina-1h8 — Route ERR_ENVELOPE_HINT_BLINDNESS signal to genesis AIX (cross-repo, needs authorization) (status: open; priority: 3; age: 59d; blocked by: evallerina-8li, evallerina-a3a)
- evallerina-41g — ablate: wire AblationReport deltas into ddl-family-evaluation value plan (status: open; priority: 3; age: 59d; blocked by: evallerina-vvt)
- evallerina-73q — Validation + dogfood rotation (add-ecosystem-doc-evals phase 6) (status: open; priority: 3; age: 65d; blocked by: evallerina-t7n)

## Next / ready

- evallerina-8li — Revalidate :free model registry — 3 of 4 models return http_error on 100% of cells (status: open; priority: 1; age: 59d)
- evallerina-w6l — Research: Hegel property-based testing plan (antithesis-research) (status: open; priority: 1; age: 38d)
- evallerina-17o — Persist tier-2 rotation JSONL + dashboard into reports/ in-repo (status: open; priority: 2; age: 59d)
- evallerina-a3a — Resolve 'openrouter/free' model-id provenance; record concrete resolved id per trial (status: open; priority: 2; age: 59d)
- evallerina-cc1 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 2; age: 38d)
(5 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- f41c68d07272113102db8367899f230382f49a9b chore(reports): append tier-2 rotation rows (2026-12-21) (2026-12-21T12:06:27Z)
- f30ddae5f5e2d6bfdded387200ca89f09e2edef2 Merge pull request #2 from charly-vibes/feat/fleet-pass-0.15.0 (2026-12-15T20:02:18Z)
- d94cf4157858c4c96cfa4731002e5e500241106d style: cargo fmt - clears the fmt-check drift exposed by the first CI run (2026-12-15T19:57:34Z)
- 54a3fe01326eb9bd7f06ab5c785d5370267d8b0a chore: micro-pass follow-up - add .wai symlink for released wai (2026-12-15T19:39:43Z)
- c33573eef29a654ed6aad13d007c5b4a41d20237 chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink (2026-12-15T19:38:40Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 8 commits in the 14-day window link no tracker id or open work-item path: 32f91be73ade64af62464a173f05bde8dfeb2ce4 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11)); 54a3fe01326eb9bd7f06ab5c785d5370267d8b0a (chore: micro-pass follow-up - add .wai symlink for released wai); acaed470beaa43ed4dadf0be536cbe1fd62c143e (chore: declare the tool environment (DDL-5f0m rollout - no-CI repo)); c33573eef29a654ed6aad13d007c5b4a41d20237 (chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink); cb0768b769bf24d271e910751ef10a0c424292c5 (chore(reports): append tier-2 rotation rows (2026-12-14)); d94cf4157858c4c96cfa4731002e5e500241106d (style: cargo fmt - clears the fmt-check drift exposed by the first CI run); ef88c5d82ef699722da8396378228696ab6cf573 (chore: fleet pass - ddl 0.15.0, verified bajan/kaya/podras releases, retire versions.ddl.toml, drop unverified escape); f41c68d07272113102db8367899f230382f49a9b (chore(reports): append tier-2 rotation rows (2026-12-21))
- signal: orphan commits — 8 commits in the 14-day window link no tracker id or open work-item path: 32f91be73ade64af62464a173f05bde8dfeb2ce4 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11)); 54a3fe01326eb9bd7f06ab5c785d5370267d8b0a (chore: micro-pass follow-up - add .wai symlink for released wai); acaed470beaa43ed4dadf0be536cbe1fd62c143e (chore: declare the tool environment (DDL-5f0m rollout - no-CI repo)); c33573eef29a654ed6aad13d007c5b4a41d20237 (chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink); cb0768b769bf24d271e910751ef10a0c424292c5 (chore(reports): append tier-2 rotation rows (2026-12-14)); d94cf4157858c4c96cfa4731002e5e500241106d (style: cargo fmt - clears the fmt-check drift exposed by the first CI run); ef88c5d82ef699722da8396378228696ab6cf573 (chore: fleet pass - ddl 0.15.0, verified bajan/kaya/podras releases, retire versions.ddl.toml, drop unverified escape); f41c68d07272113102db8367899f230382f49a9b (chore(reports): append tier-2 rotation rows (2026-12-21))

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-24T19:45:52Z | fresh | none |
| git | present | 2026-12-21T12:06:27Z | fresh | none |
| openspec | present | 2026-10-26T20:47:44Z | stale | none |
| whisper | present | 2026-10-26T19:22:04Z | stale | none |
| curation | missing | none | unknown | .podras/curation.toml does not exist |

Curation: updated_at none; confirmed_at none.

Freshness: generated_at 2026-12-24T19:46:14Z; per-source observed_at and staleness are listed above.
