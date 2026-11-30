# Fusion gotchas

Converted from `AGENTS.md` of Fusion 2.1.5 Release Candidate, build 2599. Use this list when code compiles but does not work.

| Symptom | Cause |
|---|---|
| `InvalidOperationException` when accessing a networked property | It is accessed before `Spawned()` or after `Despawned()` |
| A networked property does not sync, or the weaver ignores the class | The assembly is not in `AssembliesToWeave`, or the property is not an auto-property |
| A value resets or snaps back | It was written by a peer without state authority. The authority's value overwrites it |
| An effect plays several times on clients in Host Mode | A side effect in `FixedUpdateNetwork()` runs again during resimulation. Move it to `Render()` or guard it with `Runner.IsForward` |
| A late joiner is missing state | The state was sent with an RPC instead of a `[Networked]` property |
| `GetInput` is always false | It is called on a proxy, or `OnInput` is not registered on the runner's callbacks |
| A scene object is missing on clients | The scene objects were not baked, or the scene was loaded with `SceneManager` instead of `Runner.LoadScene()` |
| Jittery movement | The transform is moved in `Update()` or with `Time.deltaTime`, or a `NetworkTransform` or interpolation is missing |
| A script edited outside the editor has no effect | Unity has not recompiled and woven it yet. See "The weaver" in `project-layout.md` |

For anything else, read the FAQ, Known Issues and Analyzing Disconnects pages listed in `doc-map.md`.
