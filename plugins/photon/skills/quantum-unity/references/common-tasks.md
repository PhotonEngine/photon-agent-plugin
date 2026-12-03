# Common Quantum tasks

Written for Quantum 3.1.0 Stable, build 2313. In the examples, `f` is the Quantum `Frame`.

Commands that start with `unity` need command-line access to the project. Without it, use the menu path and ask the user to run it.

Each task names the types involved. For the full API, read the manual page from `doc-map.md` before writing code.

## The codegen workflow

Components, input, signals, events, globals and flags are declared in `.qtn` files (the Quantum DSL). They can sit anywhere in the project. Edit the `.qtn` file, never the generated C#.

```qtn
component Health {
  FP Current;
  FP Max;
}
signal OnDamage(EntityRef target, FP amount);
event HealthChanged { EntityRef Entity; FP Current; }
```

Unity runs the codegen when it imports a `.qtn` file, but it notices file changes only when the editor window gets focus. After editing `.qtn` files from outside the editor, trigger the codegen:

- **Editor open:** `unity command script eval 'UnityEditor.AssetDatabase.Refresh();' --project-path <project>`, or the same call through another editor bridge. This imports the changed `.qtn` files and runs the codegen. The scripts then recompile.
- **Editor closed:** `unity run <project> -- -executeMethod Quantum.Editor.QuantumCodeGenQtn.Run`
- **With the user:** `Tools > Quantum > CodeGen > Run Qtn CodeGen`

Check the console or log for codegen errors before assuming that the generated types exist.

## Baking a map

- A Quantum map is the counterpart of a Unity scene. Only one map is loaded at a time at runtime. The map to start with is set on the `RuntimeConfig`.
- A map consists of static colliders, navmeshes and Quantum entity prototypes.
- After changing the scene or its prefabs, bake again with `Tools > Quantum > Bake`.
- From an editor script, also in batch mode:
  - `QuantumEditorAutoBaker.BakeMap(mapData, QuantumMapDataBakeFlags.BakeMapData | QuantumMapDataBakeFlags.GenerateAssetDB)` bakes one `QuantumMapData`.
  - `QuantumEditorAutoBaker.BakeCurrentScene_MapData()` bakes all loaded scenes. It is the menu `Tools > Quantum > Bake > MapData`.
  - `QuantumMapDataBaker.BakeMapData(mapData, true)` is the lower-level call.
- Save the scene before baking, because the map stores the scene name. Building the scene, prefabs and prototypes from a script, assigning the map to `RuntimeConfig` and adding the scene to the build are in `sample-patterns.md`, section 5.

## Tasks

**Entity**
- Create with `f.Create(prototypeAssetRef)`, destroy with `f.Destroy(entity)`.
- Visuals bind through a `QuantumEntityView` under a `QuantumEntityViewUpdater`.
- Create dynamic entities from prototypes. Author the level in the scene and bake it. Do not build the world in code. See `sample-patterns.md`, section 5.

**Component**
- Declare it in a `.qtn` file.
- Add it with `f.Add(entity, component)`. Access it with `f.Unsafe.GetPointer<T>(entity)`.

**System**
- A class in `Quantum.Simulation`, for example one deriving from `SystemMainThreadFilter<Filter>`.
- Register it in the `SystemsConfig` asset. A system that is not registered never runs, and no error is shown.
- Signals are interfaces such as `ISignalOnDamage` that systems implement.
- One system per file, with a nested `Filter` struct. See `sample-patterns.md`, section 1.

**Input**
- Declare it in an `input {}` block in a `.qtn` file.
- On the Unity side, fill it in a `CallbackPollInput` subscriber with `callback.SetInput(input, DeterministicInputFlags.Repeatable)`.
- Systems read it with `f.GetPlayerInput(player)`.

**Command**
- Subclass `DeterministicCommand`.
- Register it in `Assets/QuantumUser/Simulation/CommandSetup.User.cs`.
- Send it from Unity with `game.AddCommand(command)`.
- Consume it in a system with `f.GetPlayerCommands<T>(player)`.

**Event**
- Declare it in a `.qtn` file.
- Raise it with `f.Events.HealthChanged(...)`.
- Subscribe on the Unity side with `QuantumEvent.Subscribe<EventHealthChanged>(...)`.
- Regular events can be rolled back and cancelled. Use `synced` events when a view effect must never fire twice.

**Asset**
- Subclass `AssetObject`. Reference it with `AssetRef<T>` in `.qtn` and in C#.
- Resolve it with `f.FindAsset(ref)`, which is a dictionary lookup.
- Create the Unity asset through the create menu. It registers in the `QuantumUnityDB`.
- All tuning data goes in config assets. Creating them from an editor script is covered in `sample-patterns.md`, section 3.

**View**
- Per-entity view scripts inherit from `QuantumEntityViewComponent`. Scene-level view scripts inherit from `QuantumSceneViewComponent`.
- Read from the predicted frame for visuals. Read from the verified frame for anything that must not roll back.
- Share references through a view context (`IQuantumViewContext`). Give each view class one concern. See `sample-patterns.md`, section 7.

**Start UI**
- The SDK's connection menu for local and online play. Use it instead of hand-written connection code. See `sample-patterns.md`, section 10.
- Headless:
  1. Add the `com.unity.ugui` package. It sets the `QUANTUM_ENABLE_UGUI` define, which the Start UI code needs. Then import the TextMeshPro Essential Resources, which the prefab's font needs (see "TextMeshPro resources" below).
  2. Set up the scene's `QuantumRunnerLocalDebug`.
  3. Open the game scene from an editor script and call `QuantumEditorMenuCreateScene.AddStartUI()`, the menu `Tools > Quantum > Setup > Add Start UI To Current Scene`. It copies `RuntimeConfig`, players and `SessionConfig` from the `QuantumRunnerLocalDebug`.
  4. Save the scene. The call does not save it.

**Sample menu**
- The SDK also bundles a full main menu, the Quantum Menu, as `Assets/Photon/Quantum/PackageResources/Quantum-Menu.unitypackage`. Use it for a game with a main menu instead of writing one.
- Headless: `AssetDatabase.ImportPackage("Assets/Photon/Quantum/PackageResources/Quantum-Menu.unitypackage", false)`. Then list the game scenes in `QuantumMenuConfig.AvailableScenes`. See `sample-patterns.md`, section 10.

**TextMeshPro resources**
- Both SDK menus use TextMeshPro's `LiberationSans SDF` font. A new project lacks it until the TMP Essential Resources are imported, and the menu text stays blank. Import them; don't replace the menu.
- Headless: `AssetDatabase.ImportPackage(UnityEditor.PackageManager.PackageInfo.FindForAssetPath("Packages/com.unity.ugui").resolvedPath + "/Package Resources/TMP Essential Resources.unitypackage", false)`. With the user: `Window > TextMeshPro > Import TMP Essential Resources`. See `sample-patterns.md`, section 10.

## Simulation tests

`Quantum.Testing.FrameEmulator` steps a single verified frame without a `QuantumGame`, session or runner. It runs only the systems passed to it. Use it for NUnit tests of simulation code.

- `SetInput()` stays in effect for all following steps. Also available: `AddCommand()`, `AddPlayer()`, `RemovePlayer()`. Then call `Step(ticks)`.
- Raised events are in `Events` until the next step.
- Provide assets through `Args.Assets` or `CreateAndAddAsset()`, or use the project's assets with `Args.ResourceManager = QuantumUnityDB.Global`.
- Exceptions in the simulation are not caught. They are thrown from `Step()` and fail the test.
- Not covered: prediction and rollback, input prediction, checksums, snapshots, event confirmation, `RuntimePlayer` serialization and views. Test those with a real session.

```csharp
[Test]
public void Ship_MovesUp() {
  using var emulator = FrameEmulator.Create(new MovementSystem());
  var f = emulator.Frame;
  var ship = f.Create();
  f.Add(ship, Transform2D.Create());
  emulator.SetInput(0, new Input { Up = true });
  emulator.Step(10);
  Assert.That(f.Get<Transform2D>(ship).Position.Y > 0);
}
```

Sample tests in the SDK:

- `Assets/Photon/Quantum/Tests/Runtime/Quantum.Simulation.Tests`
- `Assets/Photon/QuantumAsteroids/Tests/Runtime/Asteroids.Unity.Tests` (Edit Mode tests)

The `Quantum.Simulation.Tests` sources are part of the dotnet export, as the project `Quantum.Simulation.Dotnet.Tests`, and run outside Unity with `dotnet test`.

## Verifying a change

1. **Compile.** Simulation errors show up in the `Quantum.Simulation` assembly. The menu `Tools > Quantum > Export > Dotnet Quantum.Simulation - Generate Project` produces a standalone project for the simulation assembly that compiles with dotnet: `../Quantum.Dotnet/Quantum.Simulation.Dotnet/Quantum.Simulation.Dotnet.csproj`
2. **Unit tests.** Run the Edit Mode and Play Mode tests of the user project, or the exported `Quantum.Simulation.Dotnet.Tests` with `dotnet test`.
3. **Local play mode.** Use a `QuantumRunnerLocalDebug` and enter Play mode. This runs the full simulation and needs no App ID or connection.
4. **Several clients.** Build a standalone client and test an online session together with the editor.
5. **Determinism check.** A checksum error in the log during multiplayer (`checksum mismatch`, desync detection) means that a determinism rule was broken. See `determinism-rules.md`.
6. **Replays.** They serve as regression tests. The same replay must produce the same checksums.
