# Determinism rules

Written for Quantum 3.1.0 Stable, build 2313.

These are hard requirements for all code in the `Quantum.Simulation` assembly. Rollback executes frames again, and every client must reach the same result from the same input. Code that breaks a rule desyncs the clients.

## Rules

| Rule | Reason |
|---|---|
| Use `FP`, `FPVector2`, `FPVector3` and `FPMath`. Never `float`, `double`, `Mathf` or `Vector3` | Floating point differs across platforms. One stray `float` desyncs clients |
| No `UnityEngine` runtime APIs: `Time`, `Physics`, `Input`, `Transform`, coroutines | They are not part of the deterministic simulation. Unity attributes used for the inspector are allowed |
| Randomness only through `frame.RNG->Next()`. Never `System.Random`, `Guid.NewGuid()` or `DateTime` | Those give different values on each client and on re-simulation |
| No mutable static fields, and no state cached across frames | Rollback executes frames again. Anything not stored in the `Frame` (components, globals) desyncs without an error |
| No iteration with unspecified order, for example over a `Dictionary`, when the order affects state | The order can differ between clients |
| Use `QList`, `QDictionary` and `QHashSet` on components, not managed collections | They are allocated on the frame heap and are part of the rolled-back state |
| Views read simulation state through the `Frame` and events, and never write it | Input and commands are the only channels from Unity into the simulation |
| Never write to Quantum `AssetObject` instances at runtime | Assets are treated as immutable |
| No custom threading | Systems use the Quantum task system |

## Logging inside the simulation

- Use the `Quantum.Log` class: `Log.Info()`, `Log.Debug()`, `Log.Warn()`, `Log.Error()`, `Log.Exception()`. Do not use `Debug.Log` in simulation code.
- Log levels and trace channels are set by scripting defines: `QUANTUM_LOGLEVEL_DEBUG`, `QUANTUM_LOGLEVEL_INFO`, `QUANTUM_LOGLEVEL_WARN`, `QUANTUM_LOGLEVEL_ERROR` and `QUANTUM_TRACE_*`.
- Debug assemblies are switched with `Tools > Quantum > Toggle Debug Dlls` or `QuantumEditorMenuDllToggle.SetToDebug()`. Their dependencies are extracted from `Assets/Photon/Quantum/Assemblies/Quantum.Debug.zip`.

## Reviewing simulation code

Search the simulation code for these first:

- `float`, `double`, `Mathf`, `Vector2`, `Vector3`, `Quaternion`
- `static` fields that are not `readonly` or `const`
- `UnityEngine.` calls other than attributes
- `System.Random`, `Guid.NewGuid`, `DateTime`, `Time.`
- `Dictionary<`, `HashSet<` and `List<` fields on systems or components
- Any view code that writes to the frame or to an asset

A checksum error in the log during an online session means that one of the rules was broken.
