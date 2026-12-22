# Conformance fixtures

Each `*.json` file is one backend-independent retention case
(`format: "session-cleanup/conformance-case"`). Both repositories run every
case through their own policy engine with a small test adapter; there is no
shared runtime code.

Fixtures carry their own `version`:

| Fixture version | Cases | Policy | Used for |
|---|---|---|---|
| `1` | `01`–`15` | `older_than_hours`, `keep_latest`; no `select_all` (it is `false`) | Contract versions 1 and 2. Frozen: never edited |
| `2` | `16` | Adds the required boolean `select_all`; `expected[].reasons_exclude` may be given | Contract version 2 |

Contract version 1 conformance runs the version-1 fixtures; contract version
2 conformance runs every fixture (SPEC §6).

## Format

Version 1:

```json
{
  "format": "session-cleanup/conformance-case",
  "version": 1,
  "id": "old-root-recent-descendant",
  "description": "…",
  "requires": [],
  "evaluated_at": "2026-10-25T12:00:00Z",
  "scope": {"mode": "current", "path": "/work/repo"},
  "policy": {"older_than_hours": 720, "keep_latest": null},
  "sessions": [
    {"id": "a", "parent": null, "project": "/work/repo", "hours_ago": 2160, "state": "idle", "metadata": "valid"},
    {"id": "a1", "parent": "a", "project": "/work/repo", "hours_ago": 2, "state": "idle", "metadata": "valid"}
  ],
  "expected": [
    {"group": "a", "status": "retained", "rank": 1, "reasons_include": ["newer-than-cutoff"]}
  ]
}
```

Version 2 differs only in `version`, the policy, and the optional
`reasons_exclude`:

```json
{
  "format": "session-cleanup/conformance-case",
  "version": 2,
  "policy": {"select_all": true, "older_than_hours": null, "keep_latest": null},
  "expected": [
    {"group": "a", "status": "selected", "rank": 1, "reasons_include": ["all-eligible"],
     "reasons_exclude": ["older-than", "outside-latest", "within-latest", "newer-than-cutoff"]}
  ]
}
```

| Field | Meaning |
|---|---|
| `requires` | Capabilities the case needs, named as in `capabilities` (`pinning`). A backend may skip the case only if it genuinely lacks a listed capability and reports it as `false` in its previews; the skip must be reported (SPEC §6) |
| `evaluated_at` | The planning clock |
| `scope.path` | The invoking directory, already canonical; POSIX form |
| `policy.select_all` | Version 2 only, required. `true`: the all-eligible selector (`--all`), and `older_than_hours` and `keep_latest` are `null`. `false`: at least one of them is set. Version-1 cases have no `select_all` and mean `false` |
| `policy.older_than_hours` | Duration in hours, or `null` |
| `policy.keep_latest` | Positive integer, or `null` |
| `sessions[].id` | Opaque identifier. Ordering between ids is byte-wise ascending; an adapter that must use real ids (for example UUIDs) maps them **preserving that order** |
| `sessions[].parent` | `null` for a root; otherwise the id of the parent member. Members form trees |
| `sessions[].project` | The session's verified project path |
| `sessions[].hours_ago` | `last_activity = evaluated_at - hours_ago` |
| `sessions[].state` | `idle`; `running` (the agent or a verified signal reports it running or loaded); `pinned` |
| `sessions[].metadata` | `valid`, or `malformed` (a required field the backend needs is unreadable) |
| `expected` | One entry per **in-scope** group. Groups not listed must not appear at all (out of scope) |
| `expected[].group` | Root id |
| `expected[].status` | Exact status |
| `expected[].rank` | Exact rank, or `null` for excluded groups |
| `expected[].reasons_include` | Reason codes that must be present. Backends may emit additional codes |
| `expected[].reasons_exclude` | Version 2 only, optional. Reason codes that must be absent |

## Adapter rules

- Build the backend's own session objects from `sessions`; do not shortcut
  the policy engine.
- Map `parent` onto the backend's relationship model: Codex
  `parentThreadId` descendants; Claude Code continuation links.
- Map `running` onto the strongest protection signal the backend has: Codex
  runtime status `active`; Claude Code a verified registry entry.
- Map `malformed` onto the backend's own "cannot parse a required field"
  path, so the real exclusion code is exercised.
- Map `select_all` onto the backend's own all-eligible selector (`--all`).
  Evaluate version-1 cases with it off.
- Disable backend-only guards that the case does not model (for example
  Claude Code's minimum-idle guard) or set them so they cannot trigger.
- Compare: the set of group ids, then status, rank, `reasons_include`, and
  (when given) `reasons_exclude` for each group.
- Derive skips from the backend's reported capabilities, not from a separate
  hard-coded list, so a skip cannot outlive the capability gap.

## Cases

| File | Version | Rule |
|---|---|---|
| `01-age-only` | 1 | Strict cutoff |
| `02-keep-latest` | 1 | Latest N by group |
| `03-combined-old-within-latest` | 1 | Intersection keeps old groups inside N |
| `04-combined-new-outside-latest` | 1 | Intersection keeps recent groups outside N |
| `05-exact-project-boundary` | 1 | Parent, child, sibling worktree, other project out of scope |
| `06-all-projects` | 1 | Explicit all-project scope; tie-break |
| `07-old-root-recent-descendant` | 1 | Recent descendant keeps old root |
| `08-latest-n-counts-groups` | 1 | A group counts once toward N |
| `09-protected-descendant` | 1 | Running descendant protects the group |
| `10-protected-occupies-rank` | 1 | Protected groups take ranks |
| `11-related-outside-scope` | 1 | Boundary-crossing group excluded, unranked |
| `12-equal-activity-tie-break` | 1 | Deterministic ordering by id |
| `13-malformed-root-excluded` | 1 | Malformed metadata excluded, unranked |
| `14-malformed-descendant-excluded` | 1 | Malformed member excludes the group |
| `15-pinned-group-protected` | 1 | Pinned protection (requires `pinning`) |
| `16-select-all-eligible` | 2 | `--all` selects every eligible group with `all-eligible` only; protection, exclusion (malformed, boundary-crossing), and scope still apply; nothing retained; ranks assigned, excluded groups unranked; ties by id |
