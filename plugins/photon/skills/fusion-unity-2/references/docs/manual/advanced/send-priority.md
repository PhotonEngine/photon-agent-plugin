---
title: Send Priority
url: https://doc.photonengine.com/fusion/v2/manual/advanced/send-priority
product: fusion
version: v2
language: en-us
description: Lower the send rate of individual NetworkObjects in Fusion 2.1 with Send Priority, set globally or per player for distance-based bandwidth reduction.
---

# Send Priority

## Overview

> **Warning: Fusion 2.1 Only**
> 
> Send Priority is available starting with Fusion 2.1.

Send Priority gives control over how often a `NetworkObject` is sent. Each object has a priority value that determines how many ticks pass between sends:

- A priority of `1` means the object is sent each send tick.
- `2` means the object is sent every other send tick, resulting in a send rate of `SendRate/2`.
- `3` means the object is sent every third send tick, resulting in a send rate of `SendRate/3`, and so on.

Objects use a priority of `1` by default, so every `NetworkObject` is updated each send tick unless a different priority is configured.

Lowering the send rate by raising the priority value reduces bandwidth for an object at the cost of less frequent updates.

Send Priority complements [Interest Management](interest-management.md): Interest Management decides whether a player receives updates for an object at all, Send Priority decides how often.

## Per Player Priority

It is possible to adjust the send rate of an object to a specific player.
This can be used for instance to adjust the priority of an object based on the distance to the player, providing an additional way to reduce bandwidth for far away objects besides hiding the object using [Area Of Interest](interest-management.md#area-of-interest).

Per-player priority overrides the object's default priority of `1` for that specific player.
Players without a per-player priority set continue to use the default priority of `1`.

Per Player Priority is available in **Host, Server and Shared Mode**.


To set the priority for a specific player call:

```cs
NetworkObject.SetPriority(PlayerRef player, int priority)
```

In Shared Mode, each call to `SetPriority()` sends a message, so call it once when the priority changes, not every frame or tick.
See [APIs That Send a Message](../data-transfer/bandwidth-limits.md#apis-that-send-a-message) for the limits.

- In **Host / Server Mode** the host / server is in control of priority and has to set it for every player-object pair.
- In **Shared Mode** each client is in control of the send rate of objects it receives. So it is only **valid** to call `SetPriority` with the local `PlayerRef` (`NetworkRunner.LocalPlayer`).


To clear the priority (the object returns to the default priority of `1`, sending every send tick) use:

```cs
NetworkObject.ClearPriority(PlayerRef player)
```

## Distance-Based Priority Example

A common use case is throttling distant objects without removing them from interest. The following iterates over a list of `NetworkObject`s and tiers each object's per-player priority based on its distance to each player.

**Host / Server Mode**

```csharp
public float NearDistance = 32f;
public float FarDistance = 128f;

public void UpdateDistanceBasedPriority(List<NetworkObject> objects)
{
  if (!Runner.IsServer) return;


  float nearSqrDistance = NearDistance * NearDistance;
  float farSqrDistance = FarDistance * FarDistance;

  foreach (var player in Runner.ActivePlayers)
  {
    if (!Runner.TryGetPlayerObject(player, out var playerObject)) continue;
    Vector3 playerPosition = playerObject.transform.position;

    foreach (var obj in objects)
    {
      float sqrDistance = (obj.transform.position - playerPosition).sqrMagnitude;

      int priority;
      if (sqrDistance < nearSqrDistance)     priority = 1;
      else if (sqrDistance < farSqrDistance) priority = 2;
      else                                   priority = 4;

      obj.SetPriority(player, priority);
    }
  }
}
```

**Shared Mode**

```csharp
public float NearDistance = 32f;
public float FarDistance = 128f;

public void UpdateDistanceBasedPriority(List<NetworkObject> objects)
{
  if (!Runner.TryGetPlayerObject(Runner.LocalPlayer, out var localObject)) return;
  Vector3 localPosition = localObject.transform.position;

  float nearSqrDistance = NearDistance * NearDistance;
  float farSqrDistance = FarDistance * FarDistance;

  foreach (var obj in objects)
  {
    float sqrDistance = (obj.transform.position - localPosition).sqrMagnitude;

    int priority;
    if (sqrDistance < nearSqrDistance)     priority = 1;
    else if (sqrDistance < farSqrDistance) priority = 2;
    else                                   priority = 4;

    obj.SetPriority(Runner.LocalPlayer, priority);
  }
}
```



## Raising the Send Rate for Nearby Objects

> **Info: Fusion 2.1.4 and later**
> 
> Starting with Fusion 2.1.4, Fusion adjusts the interpolation delay of each remote object based on its send rate, so objects with a lower send rate still interpolate smoothly.
> Before Fusion 2.1.4, all objects shared the same interpolation delay, which limited how far the priority value of moving objects could be raised.

By default, Fusion sends state every other tick, so the send rate is half the tick rate.
The [send rate](../network-project-config.md#simulation) can be configured to send every tick instead, but this sends every object twice as often and usually uses more bandwidth than necessary.

Instead, set the send rate to the tick rate and give all objects priority `2`.
Each object is then still sent every other tick, which is effectively the same setup as the default settings.
Selected objects, such as objects near the player, can then be set to priority `1` to benefit from the full send rate.
Far-away objects can optionally be set to a larger priority value, for example `4` for half the default send rate.
This works well for sessions with many players or a lot of networked state, where sending every object every tick would use too much bandwidth.

This results in:

| Mode | Tick rate | Previous send rate | New send rate | Priority `1` | Priority `2` | Priority `4` |
| --- | --- | --- | --- | --- | --- | --- |
| Host / Server Mode | `64` | `32` | `64` | `64Hz` | `32Hz` | `16Hz` |
| Shared Mode | `32` | `16` | `32` | `32Hz` | `16Hz` | `8Hz` |


Most of the extra bandwidth comes from the nearby objects, and lowering the rate of far-away objects can offset it. In Shared Mode, raising the send rate also raises how often each client sends its own objects, since priority only affects what a client receives.

See the [Distance-Based Priority Example](#distance-based-priority-example) for an example of how to implement distance-based priority changes.


## High Send Priority and Jerky Motion

> **Info: Fusion 2.1.4 and later**
> 
> `ObjectInactivityThreshold` is available starting with Fusion 2.1.4. Prior to this, using priorities that lower an object's update rate to around `4Hz` or less was only recommended for objects outside the view frustum.

Raising the send priority widens the time between an object's updates. Once that gap exceeds `NetworkProjectConfig.Simulation.ObjectInactivityThreshold` (in seconds, default `0.251`), interpolation for the object stops and its motion becomes visibly jerky.

`ObjectInactivityThreshold` exists to distinguish between two kinds of update gap, which need opposite handling:

- **A slowly updating object.** The object was moving during the gap, so interpolating between the two snapshots is correct and produces smooth motion.
- **An inactive object becoming active.** Objects that stop changing have no updates sent, so interpolation effectively stops. When new state eventually arrives, resuming interpolation from the stale snapshot would result in a jump. Instead, Fusion shifts the stale snapshot closer to the new one in time, so the object holds its position and starts moving from there.

So to use low update rates effectively, `ObjectInactivityThreshold` must be tuned so that objects with high priority values still fall into the first category above. If an object's regular update interval exceeds the threshold, every update is misclassified as waking from inactivity: the object holds its old position and jumps on each update.

### Choosing a Threshold Value

The time between updates is approximately `priority / send rate`, but real gaps run noticeably larger due to send schedule aliasing and network jitter (a nominal `250ms` interval has been measured at over `310ms`). As a rule of thumb:

```
ObjectInactivityThreshold = 2 * priority / send rate
```

Where `priority` is the highest priority value used on any moving object, as the threshold is global.

For example, priority `4` at a `16Hz` send rate gives `0.5` seconds. If the result is below the default, keep the default - an unnecessarily high value delays inactivity detection, restoring the jump artifact for objects that genuinely stopped changing.

The setting is not exposed in the inspector and is adjusted in code before starting the `NetworkRunner`:

```csharp
NetworkProjectConfig.Global.Simulation.ObjectInactivityThreshold = 0.5f;
```

To verify a value, enable the `SendPriority` trace channel via the `Trace Channels` field in the `NetworkProjectConfig` inspector. Each gap exceeding the threshold logs `ObjectInactivityThreshold exceeded: 0.3125 >= 0.251`. If these messages appear continuously for constantly changing objects, raise the threshold above the largest logged gap.
