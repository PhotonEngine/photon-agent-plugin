# Fusion networking rules

Converted from `AGENTS.md` of Fusion 2.1.5 Release Candidate, build 2599. These are hard requirements for networked code. Read them before writing or reviewing any.

## Networked state

```csharp
public class Health : NetworkBehaviour {
  [Networked, OnChangedRender(nameof(OnCurrentChanged))]
  public float Current { get; set; } = 100;

  [Networked, Capacity(8)]
  public NetworkArray<int> Scores => default;

  public override void FixedUpdateNetwork() {
    // gameplay logic, uses Runner.DeltaTime
  }

  void OnCurrentChanged() {
    // visuals only
  }
}
```

- A `[Networked]` property must be an auto-property (`{ get; set; }`). The weaver replaces its body.
- Collections use `NetworkArray`, `NetworkLinkedList`, `NetworkDictionary` and `NetworkString<_N>` with `[Capacity]`. Initialize them with the exact syntax from the manual page "Network Collections".
- Networked types must be unmanaged: primitives, Unity math structs, `NetworkObject` and `NetworkBehaviour` references, `PlayerRef`, `TickTimer`, or an `INetworkStruct`. No classes, `string`, `List<T>` or managed arrays.
- Networked properties are accessible only between `Spawned()` and `Despawned()`. Accessing them in `Awake` or `Start` throws.
- Only the state authority's writes persist. Elsewhere a write is a local prediction that gets overwritten.
- Every `NetworkBehaviour` needs a `NetworkObject` on the same GameObject or on a parent.

## Rules for all modes

- Use `Render()`, `OnChangedRender` or a `ChangeDetector` for visuals. Never change networked state from `Render()`.
- Use `TickTimer` for timers, not `float` countdowns or coroutines.
- Never call `Instantiate` or `Destroy` on an object with a `NetworkObject`. Use `Runner.Spawn()` and `Runner.Despawn()`.
- RPCs are for one-off events. Late joiners never receive them, so persistent state goes in `[Networked]` properties.

## Host Mode and Server Mode

- Change gameplay state in `FixedUpdateNetwork()`, never in `Update()`. Use `Runner.DeltaTime`, never `Time.deltaTime`.
- `FixedUpdateNetwork()` is resimulated on clients. Side effects that must happen once, such as sounds, VFX, spawns of non-networked objects and UI, belong in `Render()` or behind a `Runner.IsForward` check.
- Read input with `GetInput(out T input)` in `FixedUpdateNetwork()`. It returns true only for the input authority and the state authority. Never read Unity input directly in tick code.

## Shared Mode

- Check `HasStateAuthority` before moving an object or writing to it. Inside `FixedUpdateNetwork()` the check is not needed, because it runs only on the state authority.
- Read Unity input locally.
- `Update()` can be used for gameplay. Match the pattern the project already uses.
