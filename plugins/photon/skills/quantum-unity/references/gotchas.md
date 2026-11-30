# Quantum gotchas

Written for Quantum 3.1.0 Stable, build 2313. Use this file when code compiles but does not behave as expected, or when a checksum error appears.

| Symptom | Likely cause | What to do |
|---|---|---|
| A change compiles but nothing happens | The system is not registered in `SystemsConfig` | Add the system to the `SystemsConfig` asset. A system that is not registered never runs, and no error is shown |
| Changes in a `.qtn` file do not show up | The codegen did not run | Trigger the codegen explicitly, see "The codegen workflow" in `common-tasks.md`. Then check the log for codegen errors |
| Checksum error or desync in an online session | A determinism rule was broken | Search the simulation code for `float`, statics, `UnityEngine` calls, randomness that does not come from `frame.RNG`, and views that write to the frame or to an asset. See `determinism-rules.md` |
| An event fires twice, or not at all | Prediction and rollback. A regular event can be rolled back and cancelled | Decide on purpose between a regular event and a `synced` event. Use `synced` when a view effect must never fire twice |
| Physics ignores edited scene geometry | The map was not baked again | Run `Tools > Quantum > Bake` after changing the scene or its prefabs |
| A component pointer is invalid, or a crash follows `f.Add` or `f.Remove` | Structural changes invalidate component pointers | Fetch the pointer again after any structural change. Never hold a pointer across one |
| In a 2D game, bodies do not fall, or they fly in a straight line | 2D physics reads gravity from the X and Y components of `SimulationConfig.Physics.Gravity`. The XML doc of that field in `Quantum.Engine.xml` says "For a 2D world set the y-component to zero", which is wrong for a side-on 2D game. The default is (0, -10, 0) | For 2D gravity, set `Gravity` to (0, -g, 0) in the `SimulationConfig` asset. Set it to (0, 0, 0) only for a top-down game without gravity, as in the Asteroids tutorial |
| The `Assets/QuantumUser` folder is missing | The Quantum user files were not installed | Install them, see "Installing the Quantum user files" in `project-layout.md` |
| The `Documentation~` folder is missing | The documentation was not installed | Use the packaged manual in `docs/`, found through `doc-map.md`. Install the project copy only if needed, see "Installing the documentation" in `project-layout.md` |

## Before reporting a fix

- Say which of these causes you found and where.
- If you could not run the project, say that the fix is untested and list what the user has to run: codegen, bake, tests or a two-client session.
