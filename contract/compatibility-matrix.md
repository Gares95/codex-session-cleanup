# Compatibility matrix

Contract version 2 (stable) and version 1 (stable) against each backend.
Both backends conformed to version 2 (SPEC §6) before it was explicitly
promoted from draft to stable on 2026-12-23; the promotion changed no rule,
field, schema, or fixture. Version 1 remains stable, and its record below
is unchanged.

Legend: ✅ pass · ⏭️ skipped because a required capability is unsupported
and reported as such (SPEC §6) · ❌ semantic failure.

## Version 2 (stable)

Both implementations are merged into their public `main` branches, each
with its public CI matrix passing 12/12. Neither has been tagged or released
with version 2, and neither tool version changed. Claude Code was measured
2026-12-21 on its feature branch and re-validated on `main` 2026-12-23;
Codex was measured 2026-12-22 on its feature branch and re-validated on
`main`.

| Backend | Revision measured | Status |
|---|---|---|
| Claude Code (`claude-session-cleanup`) | `main` at `aa271d7` (fast-forward of `feat/all-selector-contract-v2`; public CI 12/12; not released; tool version 1.1.0) | Conforms |
| Codex (`codex-session-cleanup`) | `main` at `70f0392` (fast-forward of `feat/all-selector-contract-v2`; public CI 12/12; not released; tool version 1.0.0; Codex CLI 0.179.0) | Conforms |

### Summary

| | Claude Code | Codex |
|---|---|---|
| Version-1 fixtures (01–15), run with `select_all: false` | 14 ✅, 1 ⏭️ (`pinning`) | 15 ✅, 0 ⏭️ |
| Version-2 fixture (16) | 1 ✅ | 1 ✅ |
| Semantic failures | **0** | **0** |
| Preview validates against `preview-v2.schema.json` | ✅ | ✅ |
| Every preview emits `schema_version: 2` and `policy.select_all` | ✅ | ✅ |
| Contract files match `SHA256SUMS` | ✅ | ✅ |
| Public `main` CI (Linux, macOS, Windows; Python 3.10–3.13) | ✅ 12/12 | ✅ 12/12 |
| Conforms to version 2 | ✅ | ✅ |

How Claude Code was measured: `tests/test_conformance.py` runs the
version-1 fixtures with `select_all` off and the version-2 fixture with it
on, through the real grouping and policy code, and checks status, rank,
`reasons_include`, and `reasons_exclude`; it also pins the SHA-256 of every
version-1 file and checks that `preview-v2.schema.json` differs from
version 1 only as documented. `tests/test_cli.py` validates previews of
every selection mode against `preview-v2.schema.json`. Full suite on
merged `main` at `aa271d7`: 293 tests, 6 skips on Linux (Python 3.12): the
pinning fixture, four packaged-script copies of tests that patch the
canonical module (run by `tools/test_agensi_bundle.py` instead), and one
test that only runs off Linux. The suite against the generated package
script: 207 tests, 1 skip (the pinning fixture). Public CI 12/12 on Linux,
macOS, and Windows with Python 3.10 to 3.13 at `aa271d7`, on both the
feature branch and `main`.

How Codex was measured: its conformance tests run all 16 fixtures through
the real policy engine with no skip path; previews (titles opt-in) validate
against `preview-v2.schema.json`; the stable version-1 hashes stay pinned and
`SHA256SUMS` is verified (23 of 23). On merged `main` at `70f0392`: full
suite 101 tests, all passing; the suite against the extracted package
script: 81 tests, all passing; shared fixtures 16 of 16 with no skips;
public CI 12/12 on Linux, macOS, and Windows. The implementation was first
measured at `e07278a` on the feature branch with the same results. A
read-only compatibility probe passed against Codex CLI 0.179.0; no real
Codex session was archived or deleted.

### Version-2 fixtures

| Case | Claude Code | Codex |
|---|---|---|
| 16 select-all-eligible | ✅ | ✅ |

The version-1 fixtures and their results are unchanged; see version 1
below.

### Claude Code `--all`

- **Selector.** `--all` (`select_all: true`) selects every in-scope group
  that is neither excluded nor protected, with `all-eligible`. It is
  refused with `--older-than` or `--keep-latest`; zero values of those stay
  refused. It is independent of `--project`: `--all` alone stays in the
  exact current directory.
- **Unchanged.** Scope, exclusion, every protection, ranking, statuses,
  titles opt-in, capabilities (`archive` and `quarantine` unsupported;
  `delete` supported only on Linux, through a reviewed saved plan), and
  pinning unsupported.
- **Saved plans** (backend-specific, SPEC §1). Format version 2 records
  `select_all`; applying an `--all` plan re-evaluates every group in its
  scope and refuses on any difference. Version-1 plans are still accepted
  as `select_all: false`; 1.1.0 refuses version-2 plans as an unsupported
  version.

### Codex `--all`

- **Selector.** The same rule: every in-scope group that is neither
  excluded nor protected is selected, with `all-eligible`; nothing is
  retained and non-excluded groups stay ranked. It is refused with
  `--older-than` or `--keep-latest`, and `--project current` stays the
  default exact scope, independent of `--all`. Text output calls an action
  that is not applied the `previewed action`.
- **Unchanged.** Capabilities: `archive` native and reversible by Codex
  (preview, then explicit `--apply`); `delete` irreversible and
  `requires_saved_plan: true` (ordinary `--apply` refused; `--save-plan`,
  review, `--apply-plan`); `quarantine` unsupported; pinning supported.
  Active and pinned protection, malformed-metadata exclusion, descendant
  cascade, locking, and per-root revalidation.
- **Saved plans** (backend-specific, SPEC §1). Codex plan format 2 records
  `selectAll`; format-1 plans are accepted only after full current
  revalidation; the previous public format-1 build refuses format-2 plans as
  an unsupported version.

## Version 1 (stable)

Contract version 1 against each backend. Codex measured
2026-10-29; Claude Code re-measured 2026-10-31 after adding permanent delete.

| Backend | Revision measured | Agent version |
|---|---|---|
| Claude Code (`claude-session-cleanup`) | `feat/safe-session-delete` at `fe91fdc` (permanent delete added to the v1.0.0 release) | storage layout of Claude Code 2.1.310, 2.1.314, and 2.1.316; deletion validated with 2.1.316 |
| Codex (`codex-session-cleanup`) | `feat/align-shared-cleanup-contract` at `9d3552e` | Codex CLI 0.164.0 |

Legend: ✅ pass · ⏭️ skipped because a required capability is unsupported
and reported as such (SPEC §6) · ❌ semantic failure.

### Summary

| | Claude Code | Codex |
|---|---|---|
| Fixtures passed | 14 | 15 |
| Skipped (unsupported capability) | 1 (`pinning`) | 0 |
| Semantic failures | **0** | **0** |
| Preview validates against `preview-v1.schema.json` | ✅ | ✅ |
| Contract files match `SHA256SUMS` | ✅ | ✅ |
| Conforms to version 1 | ✅ | ✅ |

How each result was measured:

- **Claude Code:** `tests/test_conformance.py` runs every fixture through
  the real grouping and policy code and checks status, rank, and
  `reasons_include`; `tests/test_cli.py` validates generated previews against
  the schema; the contract integrity test recomputes `SHA256SUMS`. Full suite:
  157 tests, 1 skip (the pinning fixture) on Linux and macOS; CI runs it on
  Linux, macOS, and Windows with Python 3.10 to 3.13.
- **Codex:** `ContractConformanceTests` asserts that all 15 fixtures are
  present and checks status, rank, and `reasons_include` for each, with no
  skip path; an isolated fake-Codex run validates `--json` against the
  schema; `ContractIntegrityTests` verifies `SHA256SUMS`. Full suite: 72
  tests, all passing.

### The pinning skip

Fixture `15-pinned-group-protected` requires `pinning`. Claude Code has no
pin, favourite, or equivalent marker that this tool could read, so
`claude-session-cleanup` reports `capabilities.pinning: false` in every
preview and its conformance test derives the skip from that reported value.
This is a capability gap, not a semantic deviation: every other protection,
retention, and exclusion rule applies unchanged. If Claude Code gains pinning
and the backend starts reporting `pinning: true`, the fixture must then pass.

### Claude Code permanent delete

The fixtures test selection semantics, not mutation, and are unaffected by
the actions a backend offers. Measured 2026-10-31:

- **Implemented by the tool, not by Claude Code.** No narrow native
  single-session delete was found in Claude Code 2.1.316: `claude rm`
  removes background-session records only, and `claude purge` removes a
  whole project's state (auto memory, task lists, file history,
  prompt-history lines, configuration entry), so it is not used. The tool
  removes only the files it attributes to each selected session.
- **Reviewed saved plan only.** `--action delete --save-plan PATH`, review,
  then `--apply-plan PATH`; `--apply` is refused. Applying re-evaluates the
  saved policy with its absolute cutoff and refuses with nothing deleted
  on any difference.
- **Platform-dependent.** Linux: `delete` `supported: true`,
  `requires_saved_plan: true`, validated by the tool's own destructive test
  suite and end to end on a real configuration directory. macOS and
  Windows: `supported: false`, `blocked-by-safety-requirements`, because the
  active-session checks deletion needs are not available there.
- **Unchanged:** `archive` and `quarantine` unsupported; pinning
  unsupported; fixture results 14 pass, 1 capability skip, 0 semantic
  failures.

### Conformance fixtures

| Case | Claude Code | Codex |
|---|---|---|
| 01 age-only | ✅ | ✅ |
| 02 keep-latest | ✅ | ✅ |
| 03 combined-old-within-latest | ✅ | ✅ |
| 04 combined-new-outside-latest | ✅ | ✅ |
| 05 exact-project-boundary | ✅ | ✅ |
| 06 all-projects | ✅ | ✅ |
| 07 old-root-recent-descendant | ✅ | ✅ |
| 08 latest-n-counts-groups | ✅ | ✅ |
| 09 protected-descendant | ✅ | ✅ |
| 10 protected-occupies-rank | ✅ | ✅ |
| 11 related-outside-scope | ✅ | ✅ |
| 12 equal-activity-tie-break | ✅ | ✅ |
| 13 malformed-root-excluded | ✅ | ✅ |
| 14 malformed-descendant-excluded | ✅ | ✅ |
| 15 pinned-group-protected | ⏭️ `pinning` unsupported | ✅ |

### Contract elements

| Element | Claude Code | Codex |
|---|---|---|
| Retention unit | ✅ root group: origin + continuations; subagents are data | ✅ root + `parentThreadId` descendants (the cascade set) |
| Group last activity = max over members | ✅ | ✅ |
| Latest-N ranks root groups; each counts once | ✅ | ✅ |
| Protected groups occupy ranks; excluded groups do not | ✅ | ✅ |
| Strict cutoff computed once | ✅ | ✅ |
| Tie-break by root id | ✅ | ✅ |
| Exact current-directory scope; group enters scope when any member matches | ✅ | ✅ |
| Boundary-crossing group excluded (`related-outside-scope`) | ✅ | ✅ |
| Four statuses and precedence | ✅ | ✅ |
| Reason-code registry (§3.3) | ✅ | ✅ |
| Preview JSON v1, titles opt-in (`--include-titles`) | ✅ | ✅ |
| Preview kept separate from saved-plan manifests | ✅ separate private plan format (`claude-session-cleanup-plan`) | ✅ manifests unchanged |

## Backend differences that remain by design

These are reported through `capabilities`, `activity_timestamp`, and
`extensions`; none changes a shared rule.

| Aspect | Claude Code | Codex |
|---|---|---|
| Activity source | `derived`: max of transcript mtime, artifact mtimes, message timestamps; conservative | `agent-reported`: `recencyAt`, 1 s resolution |
| Discovery coverage | Every transcript file under `projects/` | Sessions indexed in the Codex state DB; unindexed rollouts are not seen |
| Pinning | Unsupported (`pinning: false`) | Built-in `Pinned` section |
| Active-session detection | `partial`: registry + PID start time and `pidDomain` (Linux), Linux scan of Claude Code processes, background records, invoking session, minimum-idle guard | `agent-reported`: runtime status and loaded-thread list (a standalone app-server cannot see other servers' loads) |
| Sizes | Measured, per artifact kind | Not available (`null`) |
| Archive | Unsupported (`not-offered-by-backend`; Claude Code has none) | Native, reversible by Codex |
| Quarantine | Unsupported (`not-offered-by-backend`) | Unsupported (`not-offered-by-backend`) |
| Permanent delete | Linux: supported through a reviewed saved plan only, performed by the tool. macOS, Windows: unsupported (`blocked-by-safety-requirements`) | Supported through a reviewed saved plan only, performed by Codex |
| Archived sessions | ➖ | Archive policies see non-archived sessions; delete policies see both |
| Backend-only protections | `invoking-session`, `possibly-running`, `background-session`, `recently-active` | `pinned`, `ephemeral`, `unsafe-runtime-state` |
| Native retention | Claude Code's `cleanupPeriodDays` sweep reported in `extensions.claude_code` | None known |

## History

- **Draft 1 (2026-10-26).** Codex `f5fed73` measured 12/15. All three
  differences selected groups the contract keeps: descendants consumed
  individual latest-N slots (08), and boundary-crossing (11) and
  malformed-descendant (14) trees were ranked. Resolved by
  [`codex-handoff.md`](codex-handoff.md) in Codex commits `5635693` and
  `9d3552e`.
- **Version 1 (2026-10-29).** Promoted to stable after both backends reached
  conformance. The only change from draft 1 is clarifying wording (status,
  §6 Conformance, capability-dependent skips); no rule, field, schema, or
  fixture changed. Claude Code was read-only at the time: every action
  unsupported, quarantine reported as `read-only-release`.
- **Version 1, capability update (2026-10-31).** Claude Code gained
  tool-performed permanent delete on Linux. Wording only (SPEC §3.1 and
  §4.3, this matrix); no rule, field, schema, or fixture changed.
- **Draft 2 (2026-12-21).** Adds the all-eligible selector: required
  `policy.select_all`, reason `all-eligible`, `preview-v2.schema.json`, and
  fixture `16-select-all-eligible` (fixture version 2). Version 1 is kept
  unchanged as `SPEC-v1.md`, `preview-v1.schema.json`, and fixtures 01–15.
  Both backends conformed on their `feat/all-selector-contract-v2` branches
  (Claude Code `4ffd51a`, measured 2026-12-21; Codex `e07278a`, measured
  2026-12-22) while version 2 was still a draft.
- **Version 2 (2026-12-23).** Explicitly promoted from draft to stable
  after both implementations were merged into `main` (Claude Code
  `aa271d7`, Codex `70f0392`), each with public CI 12/12. Status wording
  only (SPEC status and §5, this matrix); no rule, field, schema, or
  fixture changed: `schema_version` stays 2, and `preview-v2.schema.json`
  and all 16 fixtures are byte-identical. Version 1 stays stable and
  frozen. No tool version, tag, or release changed.
