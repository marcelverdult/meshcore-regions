# meshcore-regions

Canonical, community-editable catalog of MeshCore regions used worldwide.

## What this is

A simple JSON catalog of region identifiers used across the MeshCore ecosystem. Each region has a stable `code` (e.g. `de-hh-attraktor` or `hansemesh`), a human-readable `name` (the leaf label, e.g. `Attraktor`), and optional nested children. A region's `code` never changes once published, even if it gets re-nested under a different parent.

## How to consume

Two stable raw URLs:

- Full catalog (tree + flat lookup):
  `https://raw.githubusercontent.com/marcelverdult/meshcore-regions/main/index.json`
- One country at a time:
  `https://raw.githubusercontent.com/marcelverdult/meshcore-regions/main/regions/<code>.json`

Each region node has this shape:

```json
{
  "code": "de-hh-attraktor",
  "name": "Attraktor",
  "regions": [ /* same shape, optional */ ]
}
```

`code` is stable and unique across the catalog. It usually mirrors the path from the root (e.g. `de-hh-attraktor`), but named networks that span multiple parents may keep a standalone code (e.g. `hansemesh` nested under `de`). The `flat` array in `index.json` lists every node as `{ "path": "<code>", "name": "<name>" }` for quick lookups; `path` equals the node's `code`.

## How to contribute

Pull requests may only modify files matching:

- `regions/*.json`
- `unsorted/todo.json`

Anything else (scripts, workflows, schemas, `index.json`, `README.md`) is maintained by repository maintainers via direct commits.

Rules enforced automatically by CI:

- **No new country root files.** PRs may not add files to `regions/`. The 249 ISO country codes plus `sco` and `ioi` are already seeded; if you need another root, open an issue.
- **No deletions** in `regions/`. Once a region is in the tree, it stays.
- **Moves require approval.** If your PR moves a node from one parent to another, a maintainer adds the `approved-move` label before merge.
- **Subdivision additions and name edits are free.** Add subdivisions under existing parents, fix a display name — no label needed.
- Codes are lowercase ASCII letters, digits, and hyphens. Each hyphen-separated segment is capped at 29 characters to match the MeshCore firmware region-name buffer (`char name[31]` in `RegionMap.h`, minus one byte reserved for the implicit `#` prefix the firmware prepends when deriving auto-hashtag transport keys; see meshcore-dev/MeshCore#2434). A region's `code` is immutable — once published, it does not change, even if the node is re-nested under a different parent.
- Children of any node are sorted by `code`.

## How sync works

The catalog refreshes every night from the public MeshCore map at http://map.kiekr.app. Two ways to add a new region:

- Pin your repeater on the map with the KiekR App for Android or iOS (https://kiekr.app); your region appears here on the next sync.
- Open a pull request against this repository.

## Last updates

<!-- regions:auto-status:begin -->

- Last sync: `2026-12-25T09:44:41Z`
- Roots: 252
- Total nodes: 2969
- Unsorted entries: 1482

| when (UTC) | kind | path | note |
|---|---|---|---|
| 2026-12-24T09:42:53Z | sync | 7a074f0 | Merge pull request #194 from marcelverdult/sync/auto |
| 2026-12-24T09:42:45Z | sync | 590a7ae | sync: 6 added, 0 resolved, 1481 unsorted |
| 2026-12-23T09:25:57Z | sync | 01dc009 | Merge pull request #193 from marcelverdult/sync/auto |
| 2026-12-23T09:25:50Z | sync | 267ea0c | sync: 0 added, 0 resolved, 1477 unsorted |
| 2026-12-22T09:44:36Z | sync | 3ec7d15 | Merge pull request #192 from marcelverdult/sync/auto |
| 2026-12-22T09:44:27Z | sync | 3ee1eb3 | sync: 5 added, 0 resolved, 1474 unsorted |
| 2026-12-21T09:57:26Z | sync | 6dd9aae | Merge pull request #191 from marcelverdult/sync/auto |
| 2026-12-21T09:57:18Z | sync | b281462 | sync: 5 added, 0 resolved, 1461 unsorted |
| 2026-12-20T08:55:35Z | sync | 8882f5c | Merge pull request #190 from marcelverdult/sync/auto |
| 2026-12-20T08:55:28Z | sync | c413a93 | sync: 8 added, 0 resolved, 1458 unsorted |
| 2026-12-19T08:49:30Z | sync | 44d6a0c | Merge pull request #189 from marcelverdult/sync/auto |
| 2026-12-19T08:49:24Z | sync | 13916e1 | sync: 20 added, 0 resolved, 1456 unsorted |
| 2026-12-18T09:01:43Z | sync | 1b0687f | Merge pull request #188 from marcelverdult/sync/auto |
| 2026-12-18T09:01:36Z | sync | a3b1140 | sync: 17 added, 0 resolved, 1453 unsorted |
| 2026-12-16T13:52:26Z | sync | aee6dfd | Merge pull request #187 from marcelverdult/sync/auto |
| 2026-12-16T13:52:19Z | sync | 53ad139 | sync: 1 added, 0 resolved, 1446 unsorted |
| 2026-12-15T22:28:26Z | sync | fcd9012 | Merge pull request #186 from marcelverdult/sync/auto |
| 2026-12-15T22:28:19Z | sync | eb41ccb | sync: 7 added, 0 resolved, 1441 unsorted |
| 2026-12-14T18:17:45Z | sync | a624e7c | Merge pull request #185 from marcelverdult/sync/auto |
| 2026-12-14T18:17:34Z | sync | d9d9f98 | sync: 0 added, 0 resolved, 1433 unsorted |

<!-- regions:auto-status:end -->

## License

[CC0 1.0 Universal](LICENSE) — public-domain dedication. This catalog is
released with no rights reserved: copy, modify, redistribute, and embed it
(including in firmware) for any purpose, with no attribution required.
