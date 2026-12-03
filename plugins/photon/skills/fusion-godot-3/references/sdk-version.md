# SDK version this skill was written for

| | |
|---|---|
| Product | Photon Fusion 3 for Godot |
| Version | 3.0.0 Preview. A development preview, not intended for production use. The API may change |
| Build | 684, dated 2026-10-26 |
| Godot | 4.6 and later, from the SDK download page and `compatibility_minimum` in `fusion.gdextension` |
| Packaged manual | `docs/`, the pages of https://doc.photonengine.com/fusion-godot/ as markdown, fetched 2026-12-02: the Shared-Authority and the Client-Server tree, 48 pages. `docs/version.txt` names the export. The newest page is dated 2026-10-26 |

## Find the project's build

- The SDK installs to `addons/fusion/`. Build 684 has no version file in that folder, and the manual describes no method that returns the SDK version.
- Use, in this order: the name of the archive the SDK came from, for example `Photon-Fusion-Godot4.6-3.0.0-Preview-684.7z`; the user's answer; the date of the files in `addons/fusion/bin/` compared with the build dates in the release notes.
- If the build cannot be established, say so and continue with build 684 as the assumption.
- The release notes, [`getting-started/release-notes.md`](docs/v3-shared-authority/getting-started/release-notes.md), list the changes per build.

## What the SDK ships for agents

Build 684 ships no agent guide and no manual. The folder holds the native libraries in `bin/`, the C# bindings as source in `cs/`, `fusion.gdextension`, `LICENSE.txt` and `THIRD_PARTY_NOTICES.txt`. If a later build has `addons/fusion/AGENTS.md` or a documentation folder, follow them where they differ from the packaged references.

## If the build differs

- Tell the user which build the project has and that this skill was written for build 684.
- Newer build: read the online release notes, https://doc.photonengine.com/fusion-godot/v3-shared-authority/getting-started/release-notes.md, and use the online manual pages instead of the packaged ones.
- Older build: the packaged manual describes build 684. Check the renames below before reading the project's code as wrong, and suggest updating the SDK.

## Renames during the preview

From the release notes. Code or scene files with the old names were written for an older build.

| Old | Build 684 |
|---|---|
| `FusionClient` singleton | `Fusion` |
| `connect_to_server` and other `*_server` connection methods | `connect_to_photon` and other `*_photon` methods |
| `initialize_from_settings()` | Removed. `connect_to_photon()` reads Project Settings |
| `FusionReplicator` as the node to add | `FusionSharedReplicator` or `FusionServerReplicator`. `FusionReplicator` is their abstract base class |
| C# `AsX()` and `GetX()` extension methods | `AsFusion<T>()` and `GetFusion<T>()` |

The values of the interpolation enum changed in an earlier build. A `.tscn` file saved with an older build can hold a stale number for the replicator's interpolation mode. Check it in the inspector after an update.

## Names that are only in the release notes

The release notes mention these, but no manual page of build 684 documents them. Treat them as unconfirmed. Confirm against the editor's built-in class reference or against `addons/fusion/cs/`, as described under "Looking up a name" in `project-layout.md`, before using them:

- `FusionSpawner`: `despawn_on_disconnect`, `spawn_map_mode`, `bound_map_index`. The bindings of build 684 name the last one differently, which shows why these need checking.
- `Fusion`: a room list (`room_list`, `room_list_updated`), a signal for a change of the master client.
- `FusionRoom.players` and `FusionPlayer`.
- Replicators: `get_object_time`, `get_object_input_time`, `root_max_smooth_dist`, `root_no_smooth_dist`.

`Fusion.register_current_scene()` and the `pre_spawn_function` argument of `spawn()` are named in manual pages but not explained there.

## Online documentation paths

- The manual is under `https://doc.photonengine.com/fusion-godot/v3-shared-authority/` and `https://doc.photonengine.com/fusion-godot/v3-client-server/`. `/fusion-godot/current/` redirects to the Shared-Authority tree.
- Append `.md` to a page address to get markdown. The index of all pages is https://doc.photonengine.com/llms-fusion-godot.md
- Pages under `/fusion/` describe Fusion for Unity. Do not use them for Godot.
