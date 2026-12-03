# Quantum sample patterns

Written for Quantum 3.1.0 Stable, build 2313.

These are the patterns that Photon's Quantum game samples share: [Platform Shooter 2D](docs/game-samples/platform-shooter-2d/overview.md), [Friendslop](docs/game-samples/friendslop/overview.md), [Sports Arena Brawler](docs/game-samples/sports-arena-brawler.md) and [Twin Stick Shooter](docs/game-samples/twin-stick-shooter.md). New code follows them unless the user asks for something else. Where the samples differ, the rule below says which way to go. The snippets use the names of a small example game and leave out lines that do not matter for the rule.

## 1. One system per file

- Each system is a `public unsafe class XxxSystem` in its own file, `XxxSystem.cs`, in namespace `Quantum`.
- The components a system iterates go in a nested `public struct Filter` with an `EntityRef Entity` field and one pointer field per component.
- Pick the base type by what the system does:
  - `SystemMainThreadFilter<XxxSystem.Filter>`: the default, for logic that runs on every entity matching the filter.
  - `SystemMainThread`: game flow that does not iterate a filter, for example the match phase.
  - `SystemSignalsOnly`: logic driven only by signals or physics callbacks. It has no `Update`.
- Signals (`ISignalOnXxx`) are implemented on the systems that react to them.
- Register every system in the `SystemsConfig` asset, in the order it must run. A system that is not registered never runs.

```csharp
using Photon.Deterministic;

namespace Quantum
{
    /// <summary>
    /// Moves each character from its player's input.
    /// </summary>
    public unsafe class MovementSystem : SystemMainThreadFilter<MovementSystem.Filter>
    {
        public struct Filter
        {
            public EntityRef Entity;
            public Transform2D* Transform;
            public Character* Character;
            public PlayerLink* PlayerLink;
        }

        public override void Update(Frame frame, ref Filter filter)
        {
            MovementConfig config = frame.FindAsset(filter.Character->MovementConfig);
            Input* input = frame.GetPlayerInput(filter.PlayerLink->Player);
            // ...
        }
    }
}
```

Read: [`manual/quantum-ecs/systems.md`](docs/manual/quantum-ecs/systems.md)

## 2. Enums for states, phases and results

- Declare match phases, results and entity states as `E`-prefixed enums in the DSL, with `None` as the first value. Never use plain ints with C# constants for them.
- Keep the match phase as an enum field in a `global` block, or in a singleton component.

```qtn
enum EMatchPhase { None, Countdown, Playing, Ended }
enum EMatchResult { None, Win, Draw }

global
{
    EMatchPhase Phase;
    EMatchResult Result;
    PlayerRef Winner;
    FrameTimer PhaseTimer;
}
```

Read: [`manual/quantum-ecs/dsl.md`](docs/manual/quantum-ecs/dsl.md)

## 3. Tuning data in `AssetObject`s

- Every tuning value goes in an `AssetObject` subclass named `XxxConfig` or `XxxData`: speeds, forces, cooldown lengths, match length, counts and sizes. Systems contain no gameplay magic numbers.
- Reference the config from the feature's component with `asset_ref<XxxConfig>` in the `.qtn`, or from `RuntimeConfig` for match-wide settings. Resolve it with `frame.FindAsset(...)`.
- Use a polymorphic asset, an abstract base with virtual methods, for behaviour variants such as weapon or ability types.
- Wrap view-only fields, such as prefabs, sprites and sounds, in `#if QUANTUM_UNITY`. The simulation is also built without Unity.
- Assets are read-only at runtime. Never write to a config from a system.

```csharp
using Photon.Deterministic;

namespace Quantum
{
    /// <summary>
    /// Tuning for character movement.
    /// </summary>
    public class MovementConfig : AssetObject
    {
        public FP Speed = 6;
        public FP JumpImpulse = 10;

#if QUANTUM_UNITY
        [UnityEngine.Header("View")]
        public UnityEngine.AudioClip JumpSound;
#endif
    }
}
```

```qtn
component Character
{
    asset_ref<MovementConfig> MovementConfig;
}
```

Match-wide settings go in the `RuntimeConfig` partial in `Assets/QuantumUser/Simulation/RuntimeConfig.User.cs`. Add a public field and nothing else. `RuntimeConfig` and `RuntimePlayer` are serialized as JSON, and the old `SerializeUserData` method is obsolete.

```csharp
namespace Quantum
{
    public partial class RuntimeConfig
    {
        public AssetRef<MatchConfig> MatchConfig;
    }
}
```

In a system: `MatchConfig config = frame.FindAsset(frame.RuntimeConfig.MatchConfig);`

**Creating the asset in the editor:** the class must be in a file of the same name. Then use `Assets > Create > Quantum > Asset...` and pick the type. The SDK's asset postprocessor gives the new asset its GUID and registers it in the `QuantumUnityDB`. No `[CreateAssetMenu]` attribute is needed.

**Creating the asset from an editor script, also in batch mode:** put the script under `Assets/QuantumUser/Editor`. The target folder must exist.

```csharp
using Quantum;
using Quantum.Editor;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class ConfigSetup
    {
        public static void CreateConfigs()
        {
            // In batch mode the DB refresh is otherwise only scheduled and may never run.
            QuantumUnityDBUtilities.SetQuantumUnityDBRefreshMode(true);

            MovementConfig movement = ScriptableObject.CreateInstance<MovementConfig>();
            AssetDatabase.CreateAsset(movement, "Assets/QuantumUser/Resources/Configs/MovementConfig.asset");
            AssetDatabase.SaveAssets();
            QuantumUnityDBUtilities.RefreshGlobalDB();
        }
    }
}
```

Run it with `-executeMethod MyGame.Editor.ConfigSetup.CreateConfigs`. The asset's GUID is valid only after the import, so assign references to it after `SaveAssets` and `RefreshGlobalDB`.

Read: [`manual/assets/assets-simulation.md`](docs/manual/assets/assets-simulation.md), [`manual/assets/assets-unity.md`](docs/manual/assets/assets-unity.md)

## 4. `FrameTimer` for every cooldown and duration

- Use the SDK's `FrameTimer` for cooldowns, durations, respawn delays and match countdowns. Never use raw tick counters, and never decrement an `FP` field by hand.
- `FrameTimer` works as a field in components and in `global`.
- If the game changes `Frame.GameTimeScale`, use `GameTimer` instead for timers that should pause or slow down with it. It has the same API.

```qtn
component Weapon
{
    asset_ref<WeaponConfig> Config;
    FrameTimer Cooldown;
}
```

```csharp
WeaponConfig config = frame.FindAsset(weapon->Config);
if (weapon->Cooldown.IsRunning(frame))
    return;

weapon->Cooldown = FrameTimer.FromSeconds(frame, config.Cooldown);
```

```csharp
if (frame.Global->PhaseTimer.HasStoppedThisFrame(frame))
{
    frame.Global->Phase = EMatchPhase.Ended;
}
```

Other members: `FromFrames(frame, frames)`, `IsSet`, `Restart(frame)`, `RemainingSeconds(frame)`, `RemainingFrames(frame)` and `DurationNormalized(frame)`, for example to fill a cooldown icon.

Read: [`concepts-and-patterns/frame-timer.md`](docs/concepts-and-patterns/frame-timer.md)

## 5. Baked map and entity prototypes, no procedural world

- Author level geometry, static colliders (`QuantumStaticBoxCollider2D` and the other `QuantumStatic...` components) and spawn points in the Unity scene, and bake them into the Quantum map.
- Create every dynamic entity from an entity prototype with `frame.Create(prototypeRef)`. A prototype is a prefab with a `QuantumEntityPrototype` component. The SDK creates its `.qprototype` asset next to the prefab. The prototype refs come from config assets or `RuntimeConfig`.
- Initial component values and physics callback flags (`PhysicsCollider.CallbackFlags` on the `QuantumEntityPrototype`) live on the prototype, not in code.
- Put a `QuantumEntityView` on the same prefab to give the entity its view.
- Systems do not build the world in `OnInit`. `OnInit` may allocate collections or set globals.

```csharp
public class WeaponConfig : AssetObject
{
    public FP Cooldown = 1;
    public AssetRef<EntityPrototype> ProjectilePrototype;
}
```

```csharp
EntityRef projectile = frame.Create(config.ProjectilePrototype);
frame.Unsafe.GetPointer<Transform2D>(projectile)->Position = muzzlePosition;
```

**Building the scene, prefabs and map from an editor script (batch mode).** Run these steps from an editor script under `Assets/QuantumUser/Editor` with `-executeMethod`. Each method below exists in this SDK build.

1. Create and open the scene with `EditorSceneManager`. Then call `QuantumEditorMenuCreateScene.SetupNewQuantumScene(mapAssetPath, runtimeConfig)`. It adds a `QuantumMapData` with a new `Map` asset, a `QuantumRunnerLocalDebug` whose `RuntimeConfig.Map` points to that map, a `QuantumEntityViewUpdater` and a `QuantumDebugInput`. It returns the `QuantumMapData`. The menu equivalent is `Tools > Quantum > Setup > Add Quantum To Current Scene`.
   `QuantumEditorMenuCreateScene.CreateNewQuantumScene(scenePath, mapAssetPath, saveScene, addToBuildSettings, createSceneInfoAsset)` does the same for a new scene and can also save, add to the build and bake it. Its menu is `Tools > Quantum > Setup > Create New Quantum Scene`.
2. Build the level geometry as scene objects with static collider components.
3. Build each prototype prefab: a GameObject with `QuantumEntityPrototype`, the generated `QPrototypeXxx` component for each `.qtn` component, and a `QuantumEntityView`. Save it with `PrefabUtility.SaveAsPrefabAsset`. Load its prototype asset with `AssetDatabase.LoadAssetAtPath<EntityPrototype>(QuantumEntityPrototypeAssetObjectImporter.GetPathForPrefab(prefabPath))` and assign it to the config field.
4. Place spawn-point prototypes in the scene. They are baked into the map as map entities.
5. Save the scene, then bake. The map stores the scene name, so the scene must be saved first.
   - `QuantumEditorAutoBaker.BakeMap(mapData, QuantumMapDataBakeFlags.BakeMapData | QuantumMapDataBakeFlags.GenerateAssetDB)` bakes one `QuantumMapData`.
   - `QuantumEditorAutoBaker.BakeCurrentScene_MapData()` bakes all loaded scenes. The menu is `Tools > Quantum > Bake > MapData`.
   - `QuantumMapDataBaker.BakeMapData(mapData, true)` is the lower-level call that the other two use.
6. Save the scene and the assets again.

**Map, `RuntimeConfig` and the build.**
- `QuantumMapData.AssetRef` holds the map. Its old field `Asset` is obsolete.
- The map to play is `RuntimeConfig.Map`. `SetupNewQuantumScene` sets it on the `QuantumRunnerLocalDebug`, and `AddStartUI()` copies it from there (see section 10).
- With the default `SimulationConfig.AutoLoadSceneFromMap`, starting a session loads the map's scene (`Map.Scene`). The scene must therefore be in the build settings: `QuantumEditorMenuCreateScene.AddScenePathToBuildSettings(scenePath, false)`, or the menu `Tools > Quantum > Setup > Add Current Scene To Build Settings`.
- The `Baking` section of `QuantumEditorSettings` bakes automatically on scene save, play mode and build. Its defaults are `AutoBuildOnSceneSave`, `AutoBuildOnPlaymodeChanged` and `AutoBuildOnBuild`, all set to `BakeMapData`. Keep it on.

Read: [`manual/maps/map-baking.md`](docs/manual/maps/map-baking.md), [`manual/entity-prototypes.md`](docs/manual/entity-prototypes.md)

## 6. Players join through `RuntimePlayer` and the avatar prototype

- `RuntimePlayer.PlayerAvatar` holds the character prototype.
- A system implementing `ISignalOnPlayerAdded` creates the character with `frame.Create(...)`, links it to the `PlayerRef` and places it at a spawn point.
- Handle disconnects with `ISignalOnPlayerDisconnected`, or by checking `DeterministicInputFlags.PlayerNotPresent` in `frame.GetPlayerInputFlags(player)`.
  - The connected and disconnected signals come from the SDK's `PlayerConnectedSystem`. It must stay in `SystemsConfig`, and the default config includes it.
  - Both the signals and the input flags are reliable only on verified frames.

```qtn
component PlayerLink
{
    PlayerRef Player;
}
```

```csharp
namespace Quantum
{
    /// <summary>
    /// Creates a character for each player that joins and removes it when the player leaves.
    /// </summary>
    public unsafe class PlayerSpawnSystem : SystemSignalsOnly, ISignalOnPlayerAdded, ISignalOnPlayerDisconnected
    {
        void ISignalOnPlayerAdded.OnPlayerAdded(Frame frame, PlayerRef player, bool firstTime)
        {
            RuntimePlayer data = frame.GetPlayerData(player);
            EntityRef character = frame.Create(data.PlayerAvatar);
            frame.Unsafe.GetPointer<PlayerLink>(character)->Player = player;

            foreach (EntityComponentPair<SpawnPoint> pair in frame.GetComponentIterator<SpawnPoint>())
            {
                // Pick the spawn point for this player and copy its Transform2D.
            }
        }

        void ISignalOnPlayerDisconnected.OnPlayerDisconnected(Frame frame, PlayerRef player)
        {
            // Destroy or take over the player's character.
        }
    }
}
```

The character prototype has a `PlayerLink` component, so `GetPointer` is safe here. The avatar is set on the `RuntimePlayer` that the client passes: in `QuantumRunnerLocalDebug.LocalPlayers` for local play, and on the Start UI for online play.

Read: [`manual/player/player.md`](docs/manual/player/player.md), [`manual/player/input-flags.md`](docs/manual/player/input-flags.md)

## 7. View: view context and view components, one concern per class

- A `CustomViewContext : MonoBehaviour, IQuantumViewContext` holds shared view references, such as the camera or the local player's view. Put it on the `QuantumEntityViewUpdater` GameObject or a child of it.
- Per-entity visuals derive from `QuantumEntityViewComponent<CustomViewContext>`. They sit on the entity's view prefab, next to its `QuantumEntityView`.
- Scene-level views, such as the HUD, camera and scoreboard, derive from `QuantumSceneViewComponent<CustomViewContext>`. They sit under the `QuantumEntityViewUpdater`, or reference it through their `Updater` field.
- Each class has one concern and is named `XxxView`, or `UIXxx` for UI. No single client class may do menu, connection, input, HUD and test code together.
- Overrides: `OnInitialize()`, `OnActivate(Frame frame)`, `OnUpdateView()`, `OnLateUpdateView()` and `OnDeactivate()`. Properties: `PredictedFrame`, `VerifiedFrame`, `ViewContext` and, on entity views, `EntityRef`.

```csharp
// CustomViewContext.cs
using Quantum;
using UnityEngine;

namespace MyGame
{
    /// <summary>
    /// Shared references for all view components.
    /// </summary>
    public class CustomViewContext : MonoBehaviour, IQuantumViewContext
    {
        public Camera MainCamera;
    }
}
```

```csharp
// UIMatchTimer.cs
using Quantum;
using UnityEngine;
using UnityEngine.UI;

namespace MyGame
{
    /// <summary>
    /// Shows the time left in the current match phase.
    /// </summary>
    public unsafe class UIMatchTimer : QuantumSceneViewComponent<CustomViewContext>
    {
        public Text Label;

        public override void OnUpdateView()
        {
            Frame frame = VerifiedFrame;
            Label.text = frame.Global->PhaseTimer.RemainingSeconds(frame).ToString();
        }
    }
}
```

Read: [`manual/entity-view-component.md`](docs/manual/entity-view-component.md), [`manual/entityview.md`](docs/manual/entityview.md)

## 8. Events, and which frame a view reads

- Views react to one-off outcomes, such as a hit, a death or the end of a match, through events. They do not poll the frame to detect changes.
- Subscribe with `QuantumEvent.Subscribe<EventXxx>(this, OnXxx)`. The subscription ends when the listener is destroyed.
- Mark game-flow events `synced`, for example match started and match ended. A synced event is dispatched only once the frame is verified, so it fires exactly once. Feedback events (hits, sounds, particles) stay regular, so they show without delay.
- Views read `PredictedFrame` for visuals and `VerifiedFrame` for authoritative UI: score, timer and result.

```qtn
synced event MatchEnded { PlayerRef Winner; }
event ProjectileHit { EntityRef Target; FPVector2 Position; }
```

```csharp
private void Start()
{
    QuantumEvent.Subscribe<EventMatchEnded>(this, OnMatchEnded);
}

private void OnMatchEnded(EventMatchEnded matchEnded)
{
    // Show the result screen.
}
```

The simulation raises the event with `frame.Events.MatchEnded(winner);`.

Read: [`manual/quantum-ecs/game-events.md`](docs/manual/quantum-ecs/game-events.md), [`concepts-and-patterns/events-vs-polling.md`](docs/concepts-and-patterns/events-vs-polling.md)

## 9. Input: poll every tick, keep it small

- One small input poller subscribes to `CallbackPollInput` and calls `callback.SetInput(input, DeterministicInputFlags.Repeatable)` on every tick. On Unity 6, it reads the Unity Input System.
- Input uses `button` fields and small types. Do not send per-tick counters or large vectors when a button or a compact value will do. Input is sent for every player on every tick, so its size multiplies.
- Use `DeterministicCommand`s only for rare, discrete actions, such as choosing a character. Never use them instead of per-tick input.

```qtn
input
{
    button Left;
    button Right;
    button Fire;
}
```

```csharp
using Photon.Deterministic;
using Quantum;
using UnityEngine;
using UnityEngine.InputSystem;

namespace MyGame
{
    /// <summary>
    /// Sends the local player's input to the simulation on every tick.
    /// </summary>
    public class LocalInputPoller : MonoBehaviour
    {
        private void Start()
        {
            QuantumCallback.Subscribe(this, (CallbackPollInput callback) => PollInput(callback));
        }

        private void PollInput(CallbackPollInput callback)
        {
            Quantum.Input input = default;
            Keyboard keyboard = Keyboard.current;
            if (keyboard != null)
            {
                input.Left = keyboard.aKey.isPressed;
                input.Right = keyboard.dKey.isPressed;
                input.Fire = keyboard.spaceKey.isPressed;
            }

            callback.SetInput(input, DeterministicInputFlags.Repeatable);
        }
    }
}
```

In the simulation, `input->Fire.WasPressed` is true only on the tick the button went down.

Read: [`manual/input.md`](docs/manual/input.md), [`manual/commands.md`](docs/manual/commands.md)

## 10. Startup: `QuantumStartUI` by default

- The SDK ships two ready-made menus. Use one of them before writing any menu or connection UI:
  - **Start UI** (`QuantumStartUI`), built into the SDK under `Assets/Photon/Quantum/Runtime/StartUI/`: a small connection panel on top of the game scene. Use it for a simple game or a prototype.
  - **Quantum Menu** (the sample menu), bundled in the SDK as `Assets/Photon/Quantum/PackageResources/Quantum-Menu.unitypackage`: a full main menu with name entry, region, party code, scene selection and settings. Use it for a game with a main menu.
- Keep a `QuantumRunnerLocalDebug` in the game scene for offline play and tests. It disables itself while an active `QuantumStartUI` is in the scene, so both can stay.
- Avoid to write connection or menu code of your own: avoid `OnGUI` menu and no hand-made matchmaking. To change the look or flow, customize the SDK's menu.

**Both menus need the TextMeshPro Essential Resources.** Their prefabs use the `LiberationSans SDF` font from TextMeshPro's essential resources, which a new project does not have. Without them the menu text has no font and stays blank. A missing font is no reason to write a menu of your own: import the resources once, after `com.unity.ugui` is resolved and before adding either menu.

- With the user: `Window > TextMeshPro > Import TMP Essential Resources`.
- From an editor script in batch mode:
  ```csharp
  var ugui = UnityEditor.PackageManager.PackageInfo.FindForAssetPath("Packages/com.unity.ugui");
  AssetDatabase.ImportPackage(ugui.resolvedPath + "/Package Resources/TMP Essential Resources.unitypackage", false);
  ```
- The import creates `Assets/TextMesh Pro/`. Let it finish before the next step, for example by running it in its own batch run.
- On Unity versions before 2023.2, TextMeshPro is the separate `com.unity.textmeshpro` package. Use that package name in the call.

**Adding the Start UI from an editor script (batch mode):**

1. Add the `com.unity.ugui` package to `Packages/manifest.json`. The SDK compiles the Start UI code only under the `QUANTUM_ENABLE_UGUI` define, which the `versionDefines` of `Quantum.Unity.asmdef` and `Quantum.Unity.Editor.asmdef` set when `com.unity.ugui` is installed. Let Unity resolve the package and recompile before the next step, for example in a separate batch run. Then import the TextMeshPro Essential Resources as described above.
2. Set up the `QuantumRunnerLocalDebug` first: its `RuntimeConfig` (map, systems, configs) and `LocalPlayers` (with `PlayerAvatar`). The Start UI copies them.
3. Open the game scene from an editor script and call `QuantumEditorMenuCreateScene.AddStartUI()`. The menu equivalent is `Tools > Quantum > Setup > Add Start UI To Current Scene`. The call:
   - creates a Canvas with the `QuantumStartUI` prefab
   - adds `QuantumStartUIConnection`
   - fills its `ServerSettings` from `PhotonServerSettings` and its `SessionConfig`
   - copies `RuntimeConfig`, `LocalPlayers` and `SessionConfig` from a `QuantumRunnerLocalDebug` in the scene
4. Save the scene. `AddStartUI()` only marks it dirty.

```csharp
#if QUANTUM_ENABLE_UGUI
EditorSceneManager.OpenScene("Assets/Game/Scenes/Game.unity");
QuantumEditorMenuCreateScene.AddStartUI();
EditorSceneManager.SaveScene(SceneManager.GetActiveScene());
#endif
```

By default the Start UI derives the app version from `AppVersionMachineId`, so only builds from the same machine are matched together. When players use builds from different machines, clear `AppVersionMachineId` and set `AppVersionOverride` on the `QuantumStartUIConnection`. Both are serialized fields: set them in the inspector, or through `SerializedObject` from an editor script.

**Adding the Quantum Menu (the bundled sample menu):**

1. Import the package that ships with the SDK. With the user: the Quantum Hub, or `Assets > Import Package > Custom Package`. From an editor script in batch mode:
   ```csharp
   AssetDatabase.ImportPackage("Assets/Photon/Quantum/PackageResources/Quantum-Menu.unitypackage", false);
   ```
   It needs the `com.unity.ugui` package, which also provides TextMeshPro on Unity 6, and the TextMeshPro Essential Resources described above.
2. The import creates `Assets/Photon/QuantumMenu/` with the menu scene `QuantumSampleMenu.unity`, the prefab `Runtime/RuntimeAssets/QuantumMenu.prefab` with its `QuantumMenuUIController`, the connection behaviour `QuantumMenuConnectionBehaviourSDK`, and the config `QuantumMenuConfig.asset`.
3. Make the game scene selectable: add an entry for it to the `AvailableScenes` list of `QuantumMenuConfig`, with its name, scene path, preview, Quantum map and `SystemsConfig`. The config's inspector buttons `AddCurrentSceneToAvailableScenes` and `InitializeAllBuildSettingsScenes` fill entries automatically. Set the player count in the same config.
4. Put the menu scene first in the build settings and the game scenes after it.

The package lives in the SDK folder, so an SDK upgrade replaces `Assets/Photon/QuantumMenu/`. Keep your own scene info assets and any menu changes outside that folder, as described on the manual page.

Read: [`manual/game-session/start-ui.md`](docs/manual/game-session/start-ui.md), [`manual/sample-menu/sample-menu-customization.md`](docs/manual/sample-menu/sample-menu-customization.md)

## 11. App ID: works out of the box

- The App ID goes in the `PhotonServerSettings` asset, `Assets/QuantumUser/Resources/PhotonServerSettings.asset`, field `AppSettings.AppIdQuantum`. The Start UI and the Quantum Menu read it from there.
- A delivered build must play online when started normally. Never make online play depend only on an environment variable, a command-line argument or a file the user must create.
- An optional override is fine as long as the default works.
- Getting an App ID belongs to the `photon-get-started` skill. If the user has none yet, say that online play needs one and leave the field for them to fill.

## Project layout at a glance

A small 2-player example game. Simulation code is grouped by feature. The folders follow `project-layout.md`.

```
Assets/
├── QuantumUser/
│   ├── Simulation/                     Quantum.Simulation, namespace Quantum
│   │   ├── Match/
│   │   │   ├── Match.qtn               EMatchPhase, global, synced events
│   │   │   ├── MatchSystem.cs          SystemMainThread
│   │   │   └── MatchConfig.cs          AssetObject
│   │   ├── Player/
│   │   │   ├── Player.qtn              PlayerLink, Character, SpawnPoint
│   │   │   ├── PlayerSpawnSystem.cs    ISignalOnPlayerAdded
│   │   │   ├── MovementSystem.cs
│   │   │   └── MovementConfig.cs
│   │   ├── Input/Input.qtn             input { button ... }
│   │   ├── RuntimeConfig.User.cs       AssetRef<MatchConfig> MatchConfig
│   │   └── Generated/                  codegen output, never edit
│   ├── View/                           Quantum.Unity, one project namespace
│   │   ├── CustomViewContext.cs
│   │   ├── CharacterView.cs            QuantumEntityViewComponent<CustomViewContext>
│   │   ├── UIMatchTimer.cs             QuantumSceneViewComponent<CustomViewContext>
│   │   └── LocalInputPoller.cs
│   ├── Editor/GameSetup.cs             batch-mode setup: configs, prefabs, scene, bake
│   └── Resources/
│       ├── Configs/                    MatchConfig.asset, MovementConfig.asset, SystemsConfig
│       └── PhotonServerSettings.asset  App ID
└── Game/
    ├── Scenes/
    │   ├── Game.unity                  map geometry, spawn points, runner, Start UI
    │   └── GameMap.asset               baked Quantum map
    └── Prefabs/
        ├── Character.prefab            QuantumEntityPrototype + QuantumEntityView + CharacterView
        └── CharacterEntityPrototype.qprototype
```
