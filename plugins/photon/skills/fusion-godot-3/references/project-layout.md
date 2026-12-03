# Project layout: Fusion 3 for Godot

Written for 3.0.0 preview build 684. Sources: the SDK archive of that build and the manual pages named below.

## Paths

| Path | What it is |
|---|---|
| `addons/fusion/` | The SDK. Do not edit files in it. An SDK update replaces the folder |
| `addons/fusion/fusion.gdextension` | The GDExtension descriptor. Its presence shows that the SDK is installed. `compatibility_minimum` is the oldest supported Godot version |
| `addons/fusion/bin/` | Native libraries: editor and export builds for Windows, Linux and macOS, export builds for Android, iOS and web |
| `addons/fusion/cs/` | C# bindings as source, namespace `FusionGodot`. Used by Godot .NET projects. Also a name reference for GDScript, see below |
| `project.godot` | Holds the Fusion project settings once they differ from the default |

The SDK download page also lists `fusion/export_templates/`, "required for WebGL builds". The archive of build 684 has no such folder. For a web export, read the SDK download page and the release notes online first, and tell the user about the difference.

## Looking up a name

The SDK has no generated API reference online. Use, in this order:

1. The packaged manual in `docs/`, through `doc-map.md`.
2. `addons/fusion/cs/`. Each binding class lists the native names it calls as strings, in nested classes such as `MethodName`, for example `"add_spawnable_scene"`. These are the GDScript names of build 684. `Core/FusionEnums.cs` has every enum with its values.
3. The Godot editor's built-in class reference, opened with F1 or Help > Search Help, which lists the classes the extension registers.

A name found in none of them is unconfirmed.

## Project Settings

Fusion adds a section to Project Settings. External GDExtension settings show up only when the search field is used or "Advanced Settings" is enabled in the Project Settings window.

| Setting | Meaning |
|---|---|
| `fusion/connection/app_id` | The Photon App ID |
| `fusion/connection/app_version` | A version string that separates matchmaking, for example `"1.0"`. Players with different values do not meet |
| `default_region` under Fusion > Connection | The Photon region, for example `"us"` or `"eu"` |
| `fusion/simulation/mode` | Shared, the default, or Client Server. See `topologies.md`. Read it at runtime with `Fusion.get_simulation_mode()` |
| `fusion/serialization/float_compression` | Default compression of replicated floats. See the Syncing Properties page |
| `fusion/interest_management/area_of_interest_cell_size` | Cell size of the interest grid. See the Interest Area page |

Godot writes a project setting to `project.godot` only when it differs from its default. A missing `fusion/simulation/mode` therefore means the default mode, Shared. Prefer changing these settings in the editor. If you edit `project.godot`, do it while the editor is closed, and confirm the exact key and value form by looking at a setting the editor has already written.

## The App ID: works out of the box

- The App ID goes in Project Settings, `fusion/connection/app_id`. `Fusion.connect_to_photon()` reads it from there. The manual recommends this path.
- The app must be created in the Photon Dashboard as a **Fusion** app with **version 3**. An App ID of a Fusion 2 app or of another Photon product does not work. Getting the App ID belongs to the `photon-get-started` skill.
- An exported game must play online when started normally. Never make online play depend only on an environment variable, a command-line argument or a file the user must create.
- `Fusion.set_app_id("...")` overrides the setting at runtime. It must be called before `connect_to_photon()`. Use it only when the user needs an App ID chosen at runtime, for example per build flavour, and keep the Project Settings value as the default.
- Do not invent an App ID and do not put a placeholder in the settings without saying so. Without a valid App ID only `Fusion.create_singleplayer_room()` works.

## Scenes and nodes

| Node or object | Where it goes |
|---|---|
| `Fusion` | The singleton. Not a node to add. In C# the static class `Fusion` in `FusionGodot` |
| `FusionSpawner` | In the game scene. Lists the spawnable scenes |
| `FusionSharedReplicator` | Child of the root of each networked scene, in Shared-Authority mode |
| `FusionServerReplicator` | Child of the root of each networked scene, in Client-Server mode |
| `FusionInterestArea` | On the node that defines what a player receives, when interest management is used |
| `FusionRoomOptions` | Created in code and passed to the room calls |

Replicated properties are registered in the replicator's bottom panel in the editor, the Fusion Replication Editor, and saved in the scene as a `FusionReplicationConfig`. Prefer the editor for this. If you cannot use it, write the script and list the properties for the user to add.

## Testing with several instances

Debug > Customize Run Instances... > Enable Multiple Instances, set to 2 or more, then press Play. Each instance is its own client. In Client-Server mode the first instance that creates the room is the simulation server.

Debugger > Fusion Network in the editor shows bandwidth, RTT, authority and word count per object.

## Samples

Both are for Shared-Authority mode and ship with the addon included. They are downloaded from their manual pages, not from the SDK archive.

| Sample | Manual page |
|---|---|
| Fusion Starter: third person character, platformer, shooter | [`game-samples/fusion-starter/overview.md`](docs/v3-shared-authority/game-samples/fusion-starter/overview.md) |
| Racing Starter Kit: `RigidBody3D` cars with forecast physics | [`game-samples/racing-starter-kit.md`](docs/v3-shared-authority/game-samples/racing-starter-kit.md) |

The samples prefix replicated properties with `net_`.
