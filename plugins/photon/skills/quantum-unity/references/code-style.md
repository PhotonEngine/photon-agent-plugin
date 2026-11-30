# Photon sample code style for Quantum

Written for Quantum 3.1.0 Stable, build 2313.

This is the C# style of Photon's sample projects, adapted for Quantum simulation and view code. Recommended when writing or reviewing C#. It covers style only. For how a Quantum game is structured, see `sample-patterns.md`. For the hard rules of simulation code, see `determinism-rules.md`, which wins where the two differ.

## Base conventions

Follow the default C# coding and naming conventions, with the exceptions below.

**LINQ**
- Use LINQ only outside gameplay: editor scripts and one-time setup.
- No LINQ in systems, view updates or other code that runs every frame. It allocates, and the allocations cause garbage-collection spikes. Use plain loops.

**Implicit typing (`var`)**
- Prefer explicit types.
- Use `var` only when the type is obvious from the right side: a `new` expression, a cast, or a factory method that names the type. It is also fine for long generic types.
- Always write built-in types explicitly: `int`, `bool`, `byte`, `string`.
- `for` loops use an explicit `int`: `for (int i = 0; i < count; i++)`. In `foreach`, use whichever is clearer.
- Explicit typing is not an invitation to use `float` in the simulation. Simulation code and `AssetObject` data use `FP`, `FPVector2`, `FPVector3` and `FPQuaternion`. `float` is fine on the Unity side and in `#if QUANTUM_UNITY` fields.

**Indentation**
- Four spaces. No tabs.

## Naming

**Fields and properties**

| Element | Casing | Example |
|---|---|---|
| Private and protected fields | `_camelCase` | `_moveVelocity`, `_isGrounded` |
| Private static fields | `_camelCase` or `s_camelCase`, the same throughout a project | `_hitBuffer` |
| Public fields | `PascalCase` | `Speed`, `JumpImpulse` |
| Properties | `PascalCase` | `IsAlive`, `CurrentHealth` |
| Constants | `PascalCase` | `MaxPlayers` |
| Local variables | `camelCase` | `moveDirection` |
| Method parameters | `camelCase` | `playerRef`, `hitNormal` |

**Types**

| Element | Convention | Example |
|---|---|---|
| Classes and structs | `PascalCase` | `Character`, `MatchSystem` |
| Interfaces | `I` prefix | `IDamageable` |
| Enums | `E` prefix, singular noun | `EMatchPhase`, `EDamageType` |
| UI classes | `UI` prefix | `UIScoreboard`, `UIMatchTimer` |
| Quantum view classes | `View` suffix | `CharacterView`, `HealthView` |

**Methods and callbacks**

| Element | Convention | Example |
|---|---|---|
| Methods | `PascalCase` | `ApplyDamage`, `PollInput` |
| Callbacks and event handlers | `On` prefix | `OnMatchEnded`, `OnProjectileHit` |

**Enums**
- `E` prefix on the type name.
- `None` is the `0` value.
- `PascalCase` values, with a trailing comma after the last one in C#.
- `[Flags]` enums use powers of 2.

```csharp
public enum EWeaponType
{
    None,
    Pistol,
    Rifle,
}
```

The same naming applies to enums declared in `.qtn` files.

## Formatting

**Braces:** Allman style. Opening and closing braces each go on their own line.

**One statement per line**
- One statement and one declaration per line.
- Jump statements (`return`, `break`, `continue`) always go on their own line, never on the line of the condition.

```csharp
// Good
if (filter.Health->IsDead)
    return;

// Bad
if (filter.Health->IsDead) return;
```

**Blank lines:** leave an empty line after a single-line `if` body, and after a closing brace.

**Early returns:** check invalid state at the top of a method and return early, so the main logic stays at low nesting.

```csharp
public override void Update(Frame frame, ref Filter filter)
{
    if (frame.Global->Phase != EMatchPhase.Playing)
        return;

    if (filter.Health->IsDead)
        return;

    // Main logic with minimal nesting.
}
```

Guard clauses are for state that can legitimately be absent. A component that the filter or the design guarantees is read directly. A missing required component is a bug and should fail loudly. `TryGet` and `frame.Exists` are right only for optional components and for entities that may be gone: destroyed earlier in the frame, or seen by a view after a rollback.

## File organization

- One public class per file. The file name matches the class: `MatchSystem.cs` holds `MatchSystem`.
- A small helper type used only by that class, such as a nested `Filter` struct, may stay in the same file.
- `.qtn` files, which declare many components, events and signals together, and generated files are exempt. Never edit generated files.
- `using` directives go outside the namespace.
- Simulation code, and partials of generated types (`RuntimeConfig`, `RuntimePlayer`, `Frame`, `Input`), are in `namespace Quantum`, so the partials bind to the generated types.
- Unity-side code (views, UI, input, editor scripts) uses one project namespace, for example `MyGame`. Feature sub-namespaces are fine in larger projects.

## Comments and documentation

- Public classes get a short `<summary>` XML comment of one or two sentences.
- Comments explain why, not what.
- Use `//` comments on their own line above the code. No `/* */` blocks and no comments at the end of a line.
- No commented-out code. Delete it.

```csharp
/// <summary>
/// Ends the match when the phase timer runs out.
/// </summary>
public unsafe class MatchSystem : SystemMainThread
```

## Code structure

- No `#region` or `#endregion`. Organize code by grouping methods and splitting classes.
- Single responsibility. Each class has one concern. Split god classes: a client class that does menu, connection, input, HUD and tests together is five classes.
- Prefer explicit interface implementation when the interface is not the class's public API. This applies to signal interfaces on systems. A removed or changed signal then becomes a compile error instead of an orphaned public method.
- No `goto`. Use `continue`, `break` or a separate method.

```csharp
public unsafe class PlayerSpawnSystem : SystemSignalsOnly, ISignalOnPlayerAdded, ISignalOnPlayerDisconnected
{
    void ISignalOnPlayerAdded.OnPlayerAdded(Frame frame, PlayerRef player, bool firstTime)
    {
        SpawnCharacter(frame, player);
    }

    void ISignalOnPlayerDisconnected.OnPlayerDisconnected(Frame frame, PlayerRef player)
    {
        RemoveCharacter(frame, player);
    }
}
```

## Unity-specific

- Inspector fields: `public` fields and `[SerializeField] private` fields are both fine. Use one style throughout a project. `public` suits beginner-focused projects.
- Group related fields with `[Header("...")]`. Explain non-obvious fields with `[Tooltip("...")]`.
- Inspector fields hold authoring data and references only. Authoritative game state lives in the frame: components and globals. It never lives in fields of a MonoBehaviour or a system, and never in static fields.

```csharp
public class CharacterView : QuantumEntityViewComponent<CustomViewContext>
{
    [Header("References")]
    public Animator Animator;
    public Transform Muzzle;

    [Header("Feedback")]
    [Tooltip("Seconds the hit flash stays visible.")]
    public float HitFlashTime = 0.1f;
}
```

## Performance

- Cache `Camera.main` and `GetComponent` results. Do not look them up every frame. In view components, look them up in `OnInitialize` or `OnActivate`.
- Pre-compute animator parameter hashes with `Animator.StringToHash`.
- Give collections a capacity where you know it: `new List<CharacterView>(8)`.
- No allocations per frame in `Update`, `OnUpdateView` or system `Update` methods.

## Anti-patterns

| Anti-pattern | Why it is bad | Do instead |
|---|---|---|
| Global mutable static state (`public static int Score;`) | No encapsulation, hard to debug. In the simulation it also breaks rollback | Keep game state in components or globals. Pass data explicitly on the Unity side |
| Commented-out code | Clutters the file and hides intent | Delete it |
| `goto` | Obscures control flow | `continue`, `break` or a separate method |
| God classes | Hard to read, maintain and extend | Split into focused classes, see `sample-patterns.md`, view |
| LINQ in hot paths (`OrderBy` in a system or `OnUpdateView`) | Garbage-collection spikes | Plain loops |
| Broad `try`/`catch (Exception)` | Hides bugs and their cause | Catch specific exceptions, or check values that can legitimately be absent |
| Magic numbers | `0.2` means nothing by itself | Simulation tuning goes in an `AssetObject` config. Elsewhere use a named constant or field |
| Defensive `TryGet` for guaranteed components | Hides a broken setup instead of failing | `frame.Unsafe.GetPointer<T>` or `frame.Get<T>`, and let it fail |

Quantum note on the last row: entities destroyed during prediction or rollback, and genuinely optional components, are the exception. Guard those with `frame.Exists(entity)` or `frame.Unsafe.TryGetPointer<T>`.

## Quantum style used in the samples

- Name the `Frame` parameter `frame` in hand-written code: `Update(Frame frame, ref Filter filter)`, `OnPlayerAdded(Frame frame, ...)`. Do not use `f`.
- Write boolean negation as `== false`: `if (weapon->Cooldown.IsRunning(frame) == false)`.
- Write `FP` values as the SDK's constants, such as `FP._0_25`, `FP._0_50` and `FP._1`, or as integer literals and integer fractions (`FP._1 * 3 / 8`). Never use `FP.FromFloat_UNSAFE` or float literals in the simulation.
- Use `frame.Unsafe.GetPointer<T>(entity)` for components the filter or the design guarantees. Use `frame.Unsafe.TryGetPointer<T>(entity, out T* component)` for optional components and for entities that may be gone.

## Mistakes found in sample code: don't repeat them

- `using UnityEngine;` in simulation files. Inspector attributes are fine, written fully qualified or inside `#if QUANTUM_UNITY`.
- Static mutable collections or fields in assets or systems.
- Copying a struct out of an array, list or component, changing the copy, and not writing it back. The change is silently lost. Use `ref` or a pointer, or write the copy back with `frame.Set`.
- Managed collections (`List<T>`, `Dictionary<TKey, TValue>`) allocated in the simulation. Use `QList`, `QDictionary` and `QHashSet` on components.
- Editing the SDK's asmdef files. Use asmref files in your own folders instead.
- Simulation files outside `Assets/QuantumUser/Simulation`. They do not compile into the simulation assembly.
- Commented-out code.
