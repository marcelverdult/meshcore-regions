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

- Last sync: `2026-12-06T11:15:06Z`
- Roots: 252
- Total nodes: 2872
- Unsorted entries: 1409

| when (UTC) | kind | path | note |
|---|---|---|---|
| 2026-12-05T11:23:42Z | sync | 4ca7dcb | Merge pull request #176 from marcelverdult/sync/auto |
| 2026-12-05T11:23:35Z | sync | ba1af0a | sync: 6 added, 0 resolved, 1408 unsorted |
| 2026-12-04T03:47:34Z | sync | 6fc6447 | Merge pull request #175 from marcelverdult/sync/auto |
| 2026-12-04T03:47:26Z | sync | 074f8df | sync: 1 added, 0 resolved, 1402 unsorted |
| 2026-12-03T01:24:56Z | sync | 99e14db | Merge pull request #174 from marcelverdult/sync/auto |
| 2026-12-03T01:24:50Z | sync | 2c50dd7 | sync: 2 added, 0 resolved, 1396 unsorted |
| 2026-12-01T20:14:02Z | sync | 88fd306 | Merge pull request #173 from marcelverdult/sync/auto |
| 2026-12-01T20:13:54Z | sync | 7e70d88 | sync: 5 added, 0 resolved, 1393 unsorted |
| 2026-11-30T12:45:24Z | sync | 633877d | Merge pull request #172 from marcelverdult/sync/auto |
| 2026-11-30T12:45:18Z | sync | 1206205 | sync: 3 added, 0 resolved, 1389 unsorted |
| 2026-11-29T11:19:10Z | sync | 148431d | Merge pull request #171 from marcelverdult/sync/auto |
| 2026-11-29T11:19:02Z | sync | 42c68b8 | sync: 3 added, 0 resolved, 1388 unsorted |
| 2026-11-28T11:14:15Z | sync | 4fd5e5d | Merge pull request #170 from marcelverdult/sync/auto |
| 2026-11-28T11:14:09Z | sync | 800fc12 | sync: 6 added, 0 resolved, 1386 unsorted |
| 2026-11-27T11:39:02Z | sync | 859a9f8 | Merge pull request #169 from marcelverdult/sync/auto |
| 2026-11-27T11:38:55Z | sync | de84149 | sync: 3 added, 0 resolved, 1379 unsorted |
| 2026-11-26T11:45:32Z | sync | c7435c4 | Merge pull request #168 from marcelverdult/sync/auto |
| 2026-11-26T11:45:24Z | sync | 7cab60a | sync: 2 added, 0 resolved, 1376 unsorted |
| 2026-11-25T11:57:15Z | sync | 006dc18 | Merge pull request #167 from marcelverdult/sync/auto |
| 2026-11-25T11:57:06Z | sync | 97e8ab9 | sync: 0 added, 0 resolved, 1371 unsorted |

<!-- regions:auto-status:end -->

## License

[CC0 1.0 Universal](LICENSE) — public-domain dedication. This catalog is
released with no rights reserved: copy, modify, redistribute, and embed it
(including in firmware) for any purpose, with no attribution required.
