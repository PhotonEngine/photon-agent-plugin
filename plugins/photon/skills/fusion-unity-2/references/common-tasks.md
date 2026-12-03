# Fusion common tasks

Converted from `AGENTS.md` of Fusion 2.1.5 Release Candidate, build 2599. Each task names the types involved. Read the manual page from `doc-map.md` for the full API before writing code.

## Tasks

| Task | How |
|---|---|
| Start a session | Create a `NetworkRunner` and call `runner.StartGame(new StartGameArgs { GameMode = ..., SessionName = ..., Scene = ... })`. `FusionBootstrap` does this for quick testing |
| Menu and connection UI | Do not write a menu of your own. The SDK has two ready-made options. **`FusionBootstrap`** (`Assets/Photon/Fusion/Runtime/`) with its `FusionBootstrapDebugGUI`: start buttons for prototypes and tests, or `StartMode = Automatic` to start without UI. **Fusion Menu**, bundled in the SDK as `Assets/Photon/FusionMenu/Photon-Fusion-Menu-<version>.unitypackage`: a full main menu with name entry, region, party code, scene selection and settings. Import it with the Fusion Hub, or from an editor script with `AssetDatabase.ImportPackage(path, false)`. It needs `com.unity.ugui`, which also provides TextMeshPro on Unity 6. It creates `Assets/Photon/FusionMenu/` with `FusionSampleMenu.unity`, `Runtime/RuntimeAssets/FusionMenu.prefab` (`FusionMenuUIController`), `FusionMenuConnectionBehaviourSdk` and `FusionMenuConfig.asset`. Add each game scene to `FusionMenuConfig`'s `AvailableScenes` (name, scene path, preview) or as a `FusionMenuSceneInfo` asset (`Create > Fusion > Menu > Menu Scene Info`), and put the menu scene first in the build settings. For a working example, the SDK also bundles the Intro sample as `Assets/Photon/FusionDemos/Photon-Fusion-Intro-Shared-<version>.unitypackage` |
| Networked prefab | Add a `NetworkObject` to the prefab root. It registers in the prefab table automatically. If it does not, run `Tools > Fusion > Rebuild Prefab Table`. Spawn with `Runner.Spawn(prefab, position, rotation, inputAuthority)` |
| Scene objects | A `NetworkObject` placed in a scene must be baked with `Tools > Fusion > Scene > Bake Scene Objects`, and the scene must be in Build Settings. Load scenes with `Runner.LoadScene()`, not `SceneManager` |
| Player join and leave | Implement `IPlayerJoined` and `IPlayerLeft` on a `SimulationBehaviour`, or `INetworkRunnerCallbacks.OnPlayerJoined`. In Host Mode the host spawns the player objects. In Shared Mode each client spawns its own on `PlayerJoined` when `player == Runner.LocalPlayer` |
| Input in Host and Server Mode | Define a `struct : INetworkInput`. Fill it in `INetworkRunnerCallbacks.OnInput` with `input.Set(data)`. Consume it with `GetInput` in `FixedUpdateNetwork()`. Use `NetworkButtons` for button presses |
| RPC | `[Rpc(RpcSources.InputAuthority, RpcTargets.StateAuthority)] void RPC_DoThing(int value) { }` on a `NetworkBehaviour`. The method name must start or end with `Rpc` |
| Transform sync | Use `NetworkTransform` in all cases, including rigidbodies with Forecast Physics. The only exception is the Physics Addon: rigidbodies then use its `NetworkRigidbody3D` or `NetworkRigidbody2D`, which also needs `RunnerSimulatePhysics3D` or `RunnerSimulatePhysics2D` on the runner. Never put both on the same object |
| Character movement | `NetworkCharacterController` for simple cases. Otherwise the Simple KCC or Advanced KCC addon |
| Hit detection | Add `HitboxRoot` and `Hitbox`, and query with `Runner.LagCompensation.Raycast(...)` from the state authority |

## Verifying a change

1. **Compile.** Check the Unity console. Weaver errors appear there too. Force weaving with `Tools > Fusion > Run Weaver`, or with the commands in `project-layout.md`.
2. **Unit tests.** Run the edit mode and play mode tests the project has.
3. **Local play mode.** `GameMode.Single`, or a `FusionBootstrap` in the scene. No second client is needed.
4. **Several peers in one editor.** Set `NetworkProjectConfig > Peer Mode` to `Multiple` and use `FusionBootstrap` with several clients. Inspect each peer with `Tools > Fusion > Windows > Network Runner Controls`.
5. **Several clients.** Build a standalone client and test an online session together with the editor. Test both the host or authority and a remote client.
6. **Bad network.** Enable network condition simulation, described on the manual page "Simulating Network Conditions", to surface prediction and resimulation bugs that a LAN hides. The Fusion dlls must be in debug mode for this.

Without a project, steps 1 to 6 are the user's. List them and do not report any of them as done.
