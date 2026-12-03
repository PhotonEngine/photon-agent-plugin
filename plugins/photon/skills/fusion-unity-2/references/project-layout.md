# Fusion project layout

Written for Fusion 2.1.5 Release Candidate, build 2599. Paths are relative to the Unity project folder and are valid only when a project with the SDK is open.

## Where things are

| Path | Purpose |
|---|---|
| `Assets/Photon/Fusion/**` | The SDK. Overwritten on SDK upgrade. Do not edit |
| `Assets/Photon/Fusion/AGENTS.md` | The SDK's guide for AI agents, from build 2599. `CLAUDE.md` next to it only imports it |
| `Assets/Photon/Fusion/FusionDocumentation.zip` | The manual as markdown, from build 2599 |
| `Assets/Photon/Fusion/Documentation~/` | The installed manual. Index: `index.md`. Version: `version.txt` |
| `Assets/Photon/Fusion/build_info.txt` | SDK version and build |
| `Assets/Photon/Fusion/release_history.txt` | Changes per version |
| `Assets/Photon/Fusion/Assemblies/` | The SDK assemblies with their XML documentation |
| `Assets/Photon/Fusion/Runtime/`, `Editor/`, `CodeGen/` | The Unity integration and the weaver, as C# source |
| `Assets/Photon/Fusion/Resources/NetworkProjectConfig.fusion` | Project settings. The project's own file |
| `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset` | App ID and connection settings. The project's own file |
| `Assets/Photon/FusionMenu/Photon-Fusion-Menu-<version>.unitypackage` | The SDK's ready-made main menu, not yet imported. See "Menu and connection UI" in `common-tasks.md` |
| `Assets/Photon/FusionDemos/Photon-Fusion-Intro-Shared-<version>.unitypackage` | The Intro sample, a small Shared Mode game, not yet imported |

Game code goes anywhere outside `Assets/Photon/`. An SDK update deletes the `Photon` folder and imports the new package, and the two settings files under `Resources` are then restored from source control.

## Config objects

| Object | Open with | Holds |
|---|---|---|
| `PhotonAppSettings` | `Tools > Fusion > Realtime Settings` | App ID, region and connection settings. Code can override them through `StartGameArgs` |

## The App ID: works out of the box

- The App ID goes in the `PhotonAppSettings` asset, `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset`, field `AppSettings.AppIdFusion`. `FusionBootstrap`, the Fusion Menu and `NetworkRunner.StartGame` read it from there.
- A delivered build must play online when started normally. Never make online play depend only on an environment variable, a command-line argument or a file the user must create. An optional override, for example through `StartGameArgs.CustomPhotonAppSettings`, is fine as long as the default works.
- Getting an App ID belongs to the `photon-get-started` skill. Ask the user for it, and never invent one.
| `NetworkProjectConfig` | `Tools > Fusion > Network Project Config` | Tick rate, peer mode (single or multiple), assemblies to weave, prefab table, lag compensation |
| `StartGameArgs` | In code | Per-session settings passed to `NetworkRunner.StartGame()`: `GameMode`, session name, scene, player count, session properties |
| `NetworkRunner` prefab or scene object | In the scene | Holds the scene manager, the object provider and the `INetworkRunnerCallbacks` |

## Installing the documentation

The Fusion manual is installed as markdown into `Documentation~`. The index is `Assets/Photon/Fusion/Documentation~/index.md`. When the SDK is a registry or git UPM package, the folder is `PackagesDocumentation/<package name>/Documentation~` in the project folder, next to a copy of the agent guide.

If the folder is missing or outdated:

- **Editor open:** `unity command script eval 'Fusion.Editor.FusionDocumentation.Install();' --project-path <project>`
  This needs the `com.unity.pipeline` package. Alternatively run the same C# through another editor bridge or MCP tool.
- **Editor closed:** `unity run <project> -- -executeMethod Fusion.Editor.FusionDocumentation.Install`
  `unity run` starts the project's editor version in batch mode. It fails while the project is open in an editor.
- **With the user:** Fusion Hub, menu `Tools > Fusion > Fusion Hub`. Widgets on the welcome page extract the documentation and set up the agent guide.

Builds before 2599 ship no manual. For them, and for any project where the manual is not installed, use the packaged copy in `docs/`, next to this file. Installing the manual into the project is then optional.

## The weaver

Networked code is IL-woven after compilation. Only assemblies listed in `NetworkProjectConfig > AssembliesToWeave` are woven. The default list is `Assembly-CSharp`, `Assembly-CSharp-firstpass` and `Fusion.Unity`.

**A new assembly definition that contains `NetworkBehaviour`s must be added to that list**, and it must reference `Fusion.Unity` and the Fusion dlls.

Unity notices file changes only when the editor window gets focus. Scripts edited from outside the editor are not recompiled and woven until then. Trigger it explicitly:

- **Editor open:** `unity command script eval 'UnityEditor.AssetDatabase.Refresh();' --project-path <project>`, or the same through another editor bridge or MCP tool. This imports the changed scripts. They then recompile and get woven.
- **Editor closed:** `unity run <project> -- -executeMethod Fusion.Editor.ILWeaverUtils.RunWeaver`
- **With the user:** `Tools > Fusion > Run Weaver`.

Check the console or log for compile and weaver errors before assuming that networked properties work.

## Menu items and the methods behind them

| Menu | Method |
|---|---|
| `Tools > Fusion > Run Weaver` | `Fusion.Editor.ILWeaverUtils.RunWeaver()` |
| `Tools > Fusion > Rebuild Prefab Table` | `Fusion.Editor.NetworkProjectConfigUtilities.RebuildPrefabTable()` |
| `Tools > Fusion > Scene > Bake Scene Objects` | `Fusion.Editor.NetworkObjectPostprocessor.BakeAllOpenScenes()`, which bakes the open scenes |
| `Tools > Fusion > Change Dll Mode > Debug` or `Release` | `Fusion.Editor.ChangeDllManager.ChangeDllModeToSharedDebug()` or `ChangeDllModeToSharedRelease()` |

## Logging

- Log levels and trace channels are set by scripting defines: `FUSION_LOGLEVEL_DEBUG`, `FUSION_LOGLEVEL_INFO`, `FUSION_LOGLEVEL_WARN`, `FUSION_LOGLEVEL_ERROR`, `FUSION_LOGLEVEL_NONE`, and `FUSION_TRACE_*`, for example `FUSION_TRACE_OBJECT` and `FUSION_TRACE_NETWORK`.
- The debug dlls contain extra checks and logs that the release dlls compile out. Switch with `Tools > Fusion > Change Dll Mode > Debug` or `Release`.

## Looking up an API in the project

The SDK ships as assemblies (Common, Log, Sockets, Realtime, Runtime) plus the Unity integration as C# source. For example, `NetworkRunner`, `NetworkObject` and `NetworkBehaviour` live in `Fusion.Runtime.dll`, while `FusionBootstrap`, `NetworkCharacterController` and the default scene manager are source files under `Runtime/`.

XML code documentation, under `Assets/Photon/Fusion/`:

| Assembly | XML documentation |
|---|---|
| Fusion Runtime | `Assemblies/Fusion.Runtime.xml` |
| Fusion Common | `Assemblies/Fusion.Common.xml` |
| Fusion Log | `Assemblies/Fusion.Log.xml` |
| Fusion Sockets | `Assemblies/Fusion.Sockets.xml` |
| Fusion Realtime | `Assemblies/Fusion.Realtime.xml` |
| Fusion Unity | `Editor/EditorResources/Fusion.Unity.xml` |
| Fusion Unity Editor | `Editor/EditorResources/Fusion.Unity.Editor.xml` |

Without a project, use the online API reference: https://doc-api.photonengine.com/en/fusion/v2/index.html
