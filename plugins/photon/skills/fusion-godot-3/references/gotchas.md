# Gotchas: Fusion 3 for Godot

Written for 3.0.0 preview build 684, from the manual pages in `docs/` as fetched 2026-12-02.

## Symptom and cause

| Symptom | Likely cause |
|---|---|
| The Fusion section is missing in Project Settings | Use the search field or enable "Advanced Settings". If it is still missing, the extension did not load: check `addons/fusion/fusion.gdextension` and reopen the project |
| `Fusion`, `FusionSpawner` or a replicator is an unknown identifier | The addon is not in `addons/fusion/`, the project was not reopened after copying it, or the Godot version is older than the SDK supports |
| Connection fails at once | No App ID in `fusion/connection/app_id`, or the App ID is not from a Fusion app with version 3 |
| Error when connecting from `_ready()` | `connect_to_photon` was not deferred. Use `Fusion.connect_to_photon.call_deferred(...)` |
| Reconnect does nothing | `connect_to_photon` was called while the disconnect was still running. Await `disconnected_from_photon` |
| Two clients never meet | Different `app_version`, different region, different room name, or different App ID |
| A handler runs several times | The signal was connected inside a handler that runs on every click. Connect once in `_ready()` |
| A spawned scene appears only locally | It was created with `instantiate()`, or it has no replicator child, or the scene is not registered on the spawner |
| Clients spawn the wrong scene | The spawnable scenes are not registered in the same order on all clients |
| A 2D object jumps instead of moving smoothly | The Snap Distance default of `5.0` is in pixels for 2D. Raise it, for example to `50.0` |
| A value changes locally but nobody else sees it | The property is not registered in the replicator, or the client has no authority over the object |
| A value on a remote client keeps snapping back | The remote client writes to an object it does not own |
| Array elements are missing on remote clients | The array grew beyond `max_capacity`. The rest is dropped without an error |
| Crash on a remote client when an object spawns | A replicated class instance is created in `_ready()` instead of at its declaration |
| A field of a replicated class never arrives | `String`, `Node`, array and dictionary fields in element classes are skipped. Inner classes are not supported |
| A `Dictionary` property does not replicate | Not supported for replicated properties. It is allowed as an RPC argument |
| The Interpolate setting on a typed array does nothing | Typed arrays are excluded from per-property interpolation |
| A broadcast RPC is never received | The receiving node did not call `Fusion.register_broadcast_receiver(self)` |
| Crash when a broadcast RPC arrives after a scene change | A freed node is still registered. Call `unregister_broadcast_receiver` in `_exit_tree()` |
| An RPC is never sent, without an error | `@rpc("authority")` and the sender is not the authority, or `TARGET_OWNER` on a broadcast RPC |
| A late joiner misses an event | It was an RPC. State for late joiners belongs in a replicated property |
| `want_authority(true)` has no effect | Owner mode Master Client, or the owner refused in `authority_requested`, or the room is a singleplayer room |
| Scene objects show each other's state | Duplicate node names in the scene. Ids come from node names |
| Client-Server: a sound or effect plays twice | It runs during resimulation. Guard it with `is_new` |
| Client-Server: a cooldown or counter is wrong after a correction | Local variables are not rolled back. Reset them in `state_reset` |
| Client-Server: a client cannot spawn | Only the master client spawns. Send a request RPC |
| Client-Server code behaves as Shared-Authority | `fusion/simulation/mode` is still Shared, or the scene uses `FusionSharedReplicator` |
| C#: `GetNode<FusionSpawner>()` fails | Fusion nodes are not C# node types. Use `GetFusion<T>()` or `AsFusion<T>()` |
| Code from an older tutorial does not run | The API was renamed during the preview. See the renames in `sdk-version.md` |

## Mistakes in the manual

These were found in the pages of the packaged copy. Do not repeat them in generated code.

- **Quick start, Shared-Authority, step 5:** the sample connects a handler to `connected_to_photon` inside the button handler, after calling `connect_to_photon`. Each click adds another handler. Connect it once in `_ready()`.
- **`scene_load_requested`:** the Connection page documents the signal as `scene_load_requested(index: int, path: String)`, while the sample handler on the Large Scenes page takes `(index: int, scene: PackedScene)`. The C# bindings of build 684, `addons/fusion/cs/Core/Fusion.cs`, declare the event with an `int` and a `PackedScene`, which matches the Large Scenes sample.
- **Large Scenes, scene structure:** the text says to add a `FusionReplicator`. That class is abstract. Add `FusionSharedReplicator` or `FusionServerReplicator`.
- **Client-Server quick start, step 5:** the sample registers a broadcast receiver and does not unregister it. Add the `_exit_tree()` part from the RPC basics page.
- **RPC sender:** the Client-Server quick start uses `Fusion.get_rpc_sender()` and the C# Bindings page uses `Fusion.get_rpc_info()`. Both exist in the bindings of build 684. No manual page describes them further.
- **C# Bindings:** the `Main.cs` sample reads `userId` in a lambda in `_Ready()`, where it is not in scope, so it does not compile as written. A GDScript sample on that page types a parameter as `string` instead of `String`. Do not copy them unchanged.
- **Ownership Modes:** the link to Prediction and Input in the Shared-Authority tree is broken. The page is in the Client-Server tree.
- **SDK download:** the page lists a `fusion/export_templates/` folder and says to copy `fusion/`. The archive of build 684 has no `export_templates` folder and its top folder is `addons/fusion/`. See `sdk-install.md`.
