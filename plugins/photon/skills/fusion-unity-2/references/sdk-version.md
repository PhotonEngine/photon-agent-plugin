# SDK version this skill was written for

| | |
|---|---|
| Product | Photon Fusion 2 for Unity |
| Version | 2.1.5 Release Candidate |
| Build | 2599, dated 2026-11-25 |
| Packaged manual | `docs/`, an unchanged copy of `FusionDocumentation.zip` from this build: an export of https://doc.photonengine.com/fusion/v2/ from 2026-11-25, 280 pages. `docs/version.txt` names the export |
| Latest stable at that time | 2.1.4 Stable, build 2500, dated 2026-10-26 |

Photon's public documentation index, last reviewed 2026-10-13, lists Fusion 2 as the Fusion SDK for Unity. Give this date when you say so.

## Find the project's version

- Fusion 2 installs to `Assets/Photon/Fusion/`. The file `Assets/Photon/Fusion/build_info.txt` has the version on its first line, in the form `build: <version> <channel> <build number>`, for example `build: 2.1.5 Release-Candidate 2599`.
- If the file cannot be read, ask the user which Fusion version the project uses.
- `Assets/Photon/Fusion/release_history.txt` lists the changes per version.

The major version decides the skill:

| Major version | What to do |
|---|---|
| 2 | This skill |
| 3 | Not covered by this plugin. Fusion 3 has a different API. Do not answer with Fusion 2 material |
| 1 | Do not generate code. Point to https://doc.photonengine.com/fusion/v2/getting-started/migration/coming-from-fusion-v1 |

## What the SDK ships for agents, by build

| Build | Agent guide | Manual |
|---|---|---|
| 2.1.5, build 2599 and later | `Assets/Photon/Fusion/AGENTS.md`, and `CLAUDE.md` next to it, which only imports the guide | `Assets/Photon/Fusion/FusionDocumentation.zip`, installed into `Documentation~`. See `project-layout.md` |
| 2.1.4, build 2500 and earlier | None | None. Use the packaged manual in `docs/` and the XML documentation in the project |

All builds ship XML code documentation next to the assemblies. The list is in `project-layout.md`.

## If the Fusion 2 version differs

- Tell the user which version the project has and that this skill was written for 2.1.5.
- If the project has its own `AGENTS.md` and `Documentation~`, follow them where they differ from the packaged references.
- If the project is older than 2.1.5 and has no documentation folder, use the packaged manual and say that it describes 2.1.5. The 2.1 release notes in the manual list what changed between versions.
- Fusion 2.1 runs on Realtime 5 and Fusion 2.0 on Realtime 4. The Voice and Video packages for Fusion 2.1 are not interchangeable with those for Fusion 2.0. The matching downloads are on the SDK download page.
- A project should be upgraded to the latest 2.0.x SDK before it is upgraded to 2.1.x.
- Some pages exist once per minor version, for example the Physics Addon and Fusion Statistics pages for 2.0 and 2.1. Use the one that matches the project.

## Changes in 2.1.5 that affect generated code

From `release_history.txt` of build 2599:

- `MaxStringByteCountAttribute` was removed.
- `NetworkRunner.ReliableDataSendRate` is obsolete and has no effect in 2.1.
- The weaver warns about `NetworkArray<byte>`, `NetworkArray<ushort>` and `NetworkArray<short>`, because each element is aligned to 4 bytes. Use `NetworkArray<int>` with the new `AsBytes` or `AsSpan` accessors instead. `NetworkProjectConfig.CheckNetworkArrayElementPadding` turns the warning off.
- A `Shutdown` during `StartGame` now ends the pending `StartGame` with `ShutdownReason.OperationCanceled`.
- Prefabs listed under `Pinned Prefabs` in `NetworkProjectConfig` get the first prefab ids, in list order.

## Online documentation paths

- Fusion 2 manual pages are under `https://doc.photonengine.com/fusion/v2/`.
- Pages under `/fusion/v1/` and `/fusion/2-shared/` are not the current version. Do not use them.
