---
title: Network Project Config
url: https://doc.photonengine.com/fusion/v2/manual/network-project-config
product: fusion
version: v2
language: en-us
description: "Configure your Fusion 2 project with the NetworkProjectConfig asset: version, simulation settings, network conditions, and the prefab and object registries."
timestamp: 2026-11-19
---

# Network Project Config

## Overview

`Network Project Config` is an asset that contains a variety of information and parameters that affect the associated Photon Fusion project such as:

- Version
- Peer Mode
- Default Player Count
- Network Condition Testing
- Encryption
- Prefab Inspection

This asset is located under `Assets/Photon/Fusion/Resources/NetworkProjectConfig.fusion`. You can also access this by selecting `Tools > Fusion > NetworkProjectConfig` from the top Unity Editor menu. Any changes to this asset must be applied, so make sure to click the *Apply* button near the bottom of the Inspector to do so or confirm to save changes when prompted.

![Default view of the Network Project Config Asset.](https://doc.photonengine.com/docs/img/fusion/v2/manual/network-project-config-inspector.jpg)

*Default view of the Network Project Config Asset.*

## Modifying the Config at Runtime

Some properties are not exposed in the inspector and have to be modified at runtime via code.

Get the config via `NetworkProjectConfig.Global`, modify it and pass it to `StartGame` via `StartGameArgs.Config`.

```csharp
var config = NetworkProjectConfig.Global;

config.Simulation.PlayerCount = 4;

runner.StartGame(new StartGameArgs(){
  GameMode = GameMode.Shared,
  Config = config
});
```

When `StartGameArgs.Config` is not set, the runner uses `NetworkProjectConfig.Global`.
Changes have to be made before calling `StartGame`, changes made after the runner started have no effect on it.

Modifying `NetworkProjectConfig.Global` affects every runner started afterwards.
In the Unity Editor, these changes modify the loaded asset and can persist after exiting play mode.

## Fusion Version

This first section lists what version of Fusion is currently being used. When expanded, the dropdown shows more detailed information about each dynamic-link library (`DLL`) used by Fusion.

## Scene Settings

- `Peer mode`:
  - `Single`: the normal use case in which the build or editor runs a single server, host, or client peer.
  - `Multiple`: allows multiple peers in the editor.

Setting `Peer Mode` to `Multiple` can be useful for testing multiple peers within a Game Session without having to make a build.
[You can read more about Multi-Peer Mode here.](testing-and-tooling/multipeer.md)


## Lag Compensation

Enabling `Lag Compensation` allows hitbox detection to be more accurate to what players are seeing currently and very useful for fast-paced games such as first-person shooters. This is done by storing a set of snapshots of the game's hitboxes. These settings let users define how much information is stored within each snapshot, affecting the hitbox detection's accuracy.

> **Info**
> 
> Lag Compensation is only available in `Server Mode` and `Host Mode`.
> It is not required for `Shared Mode` because each client performs their own hitbox detection locally.

- `Hitbox Buffer Length In Ms`: specifies the length buffer in which hitbox data will be stored in milliseconds; the longer the time, the longer hitbox snapshots will be stored before being overwritten by new ones.
- `Hitbox Default Capacity`: the default number of hitbox values stored per snapshot. Has a minimum of 16.
- `Cached Static Colliders Size`: the size of the cached static colliders (PhysX or Box2D) array of the default `Lag Compensation` Queries.

[You can read more about Lag Compensation here.](advanced/lag-compensation.md)


## Physics

From Fusion 2.1.x. Enabling `Physics Forecast` enables extrapolation of `NetworkTransforms` with `Rigidbodies`. This puts these objects into local time and enables smooth interaction on all clients.

[You can read more about Physics here.](physics/physics-overview.md)

## Miscellaneous

This section contains settings that handle miscellaneous parameters regarding Fusion projects.

- `Enqueue Incomplete Synchronous Spawns`: if enabled, synchronous incomplete spawns (Addressables, etc.) get enqueued instead of throwing an exception. They will instead return `Fusion.NetworkSpawnStatus.Queued` and an attempt to spawn the object will occur on the next frame. Enabling this can be useful for transitioning from Fusion 1.x.
- `Invoke Render In Batch Mode`: if this is enabled, `Fusion.SimulationBehaviour.Render` callbacks will be invoked when playing a game in Batch Mode. Batch mode refers to the `-batchmode` parameter that can be passed to the Unity build executable. Disabling this may be useful for a game using a headless server that is run in Batch Mode. [You can read more about Unity's Batch Mode here.](https://docs.unity3d.com/Manual/CLIBatchmodeCoroutines.html)
- `Network Id Is Object Name`: when checked, the name of newly spawned objects will be modified to include the Network Id in them as follows: `[Network Id] Original Object Name`.
- `Hide Network Object Inactivity Guard`: nested inside `NetworkObjects`, a GameObject named `NetworkObjectInactivityGuard` tracks the OnDestroy message of `NetworkObjects` that are destroyed before being activated. If this option is checked, these guards will not be visible in the hierarchy.

- `Allow Client Server Modes in WebGL`: By default, when using Client Server Mode, WebGL builds are disabled. They are not recommended since they can lead to degraded performance and Client Host are not reliable and often lead to disconnects in WebGL. If checked, this setting will allow Client Servers to be utilized despite these limitations. You can [read more about these limitations here.](../fusion-intro.md)

From 2.1.x onwards the following new settings exist:

- `Allow Master Client Reassign Request`: when enabled, non-master clients are allowed to request to be elected as the new master client
- `Clients Record Frame And Packet Timing Traces`: when enabled, each client records its frame and packet timing information to a local file (one file per session written to `Application.persistentDataPath`).
  Timing issues depend on many external factors and are hard to reproduce on demand; capturing a trace once allows the issue to be replayed and troubleshooted more effectively.


## Simulation

The following settings handle how the Fusion Simulation behaves:

- `Replication Features`:
  - `None`: this is ideal if the project never exceeds per tick data limits during gameplay.
  - `Scheduling`: the default. For `Network Objects` not replicated by the server to a client due to culling (as the data per tick limit was reached) the server increases the priority of that `Network Object` for the next outgoing `Tick` update to that client.
  - `Scheduling and Interest Management`: in addition to scheduling, `Interest Management` features are enabled, both `Area of Interest` and `Explicit Interest`. [You can read more about Interest Management here.](advanced/interest-management.md)
- `Input Transfer Mode` determines how input is transferred over the network:
  - `Redundancy`: send delta compressed and redundant input, used for most games.
  - `Latest State`: only send the latest input state. Useful for games that utilize large input structs such as VR, which often contain positional data for the head and hands.
- `Player Count`: ranging from 1 to 255, this is the default player count that will be used if one is not specific when starting a new Fusion session.


> **Info**
> 
> Note: in Shared Mode the following tick & send rate settings cannot exceed `32`! In Fusion 2 both values were locked (to `32` & `16`, respectively) and could not be changed, but starting in Fusion 2.1 they can be adjusted within this limit.

- `Client & Server Tick Rate`: the tick rate at which servers & clients are updated. Previously this was restricted to a limited set of options, but starting in Fusion 2.1 it can be set to any value between 8 and 256.
- `Client Send Rate`: the rate at which the client sends data to the server, represented by an interval in the 1-8 range. A value of `1` means data is sent every tick, `2` means it's sent every second tick, etc. Available interval values (and therefore the resulting send rates) are restricted to those which divide evenly into the chosen tick rate.
- `Server Send Rate`: the rate at which the server sends data to clients. This value is subject to the same options and restrictions which apply to the `Client Send Rate`.

In Shared Mode tick & send rates can also be limited in the following way to ensure a malicious client cannot set an undesired value:

1. They can be overridden for all sessions via the [dashboard](advanced/dashboard-config.md)
2. Or overridden via [Webhooks](advanced/webhooks.md#sharedtickconfig)


## Time

> **Warning: Fusion 2.1 Only**
> 
> Time Settings are available starting with Fusion 2.1.


`Input Receive Buffer Settings` control how early the client should send inputs to the server.

- `Max Late Inputs`: The client will send its inputs early enough to cover all but this percent of packet jitter. This is essentially a tail cutoff for jitter.
  - If this value is 3%, the client will use the 97th percentile jitter value (ignoring the worst 3%) to determine how early to send.
- `Redundant Inputs`: The client will send its inputs early enough that they should arrive on time even if this many input packets are lost consecutively. This is essentially a multiplier on the percentile value derived from `Max Late Inputs`.
- `Input Receive Buffer Delay Added`: The client will send its inputs even earlier, by this many milliseconds or ticks.

`Input Delay Settings` control how much the client's local time should be delayed behind sending inputs.

- `Minimum Input Delay`: The player's input delay will be at least this many milliseconds or ticks.
- `Clients Can Add Input Delay To Limit Resims`: If checked, clients will add enough input delay to keep the number of predicted ticks below `Client Max Resims Per Frame`.
- `Client Max Resims Per Frame`: The maximum number of predicted ticks that should happen per frame. This is essentially an upper bound on how far ahead clients can predict.

> **Info**
> 
> Input delay is only supported in `Server Mode` and `Host Mode`.

`State Receive Buffer Settings` control how much the client's remote time should be delayed behind receiving snapshots.

- `Max Late Snapshots`: The client will delay snapshot interpolation long enough to cover all but this percent of packet jitter. This is essentially a tail cutoff for jitter.
  - If this value is 3%, the client will use the 97th percentile jitter value (ignoring the worst 3%) to determine how long to delay.
- `Redundant Snapshots`: The client will delay snapshot interpolation long enough that it should remain smooth even if this many snapshot packets are lost consecutively. This is essentially a multiplier on the percentile value derived from `Max Late Snapshots`.
- `State Receive Buffer Delay Added`: The client will delay snapshot interpolation longer by this many milliseconds or ticks.

[You can read more about Time Synchronization here.](advanced/time-synchronization.md)

## Encryption

This toggle enables or disables the Fusion Encryption System for the project.
The Fusion Encryption System is optional and requires the `DatagramEncryption` plugin.
It is not necessary to protect authentication data or `UserId`s, Photon encrypts these by default.
When you enable the toggle, also set the `Encryption Mode` in the `PhotonAppSettings`.
See [Connection Encryption](advanced/encryption.md) for when to use it and for the setup.

## Network Conditions

Network Conditions allow users to simulate and test different network conditions such as latency and loss.

- `Enabled`: if checked, more options will appear.
- `Delay Shape` sets the pattern of the delay oscillation:
  - `Noise`;
  - `Sine`;
  - `Square`;
  - `Triangle`;
  - `Saw`;
  - `Reverse Saw`.
- `Delay Min`: minimum delay, in seconds, ranging from 0 to 0.5.
- `Delay Max`: maximum delay, in seconds, ranging from 0 to 0.5.
- `Delay Period`: rate at which the delay will oscillate in seconds between `Delay Min` and `Delay Max`.
- `Delay Threshold`: when the oscillation falls below this value, which ranges from 0 to 1, the delay will be set to `Delay Min`.
- `Additional Jitter`: after the oscillator determines the next delay value, a random value ranging from 0 to this in seconds will be added to the delay.
- `Loss Chance Shape`: sets the pattern of the loss oscillation.  Choices are identical to `Delay Shape`
- `Loss Chance Min`: the lowest chance value that a loss will occur, ranging from 0 (0%) to 1 (100%).
- `Loss Chance Max`: the highest chance value that a loss will occur, ranging from 0 (0%) to 1 (100%).
- `Loss Chance Threshold`: when the oscillation falls below this value, which ranges from 0 to 1, the delay will be set to `Loss Chance Min`.
- `Loss Chance Period`: the rate at which the loss chance oscillate between `Loss Chance Min` and `Loss Chance Max` in seconds.
- `Additional Loss`: after the oscillator determines the next loss chance value, an additional random value ranging from 0 to this (normalized) percentage of loss chance is added.

Loss has nearly identical settings; instead of the amount of time in seconds, the values determine the percentage, ranging from 0% to 100%, that a loss will be simulated.

## Heap

Allows users to define an amount of preallocated memory for use with Fusion, which helps with optimizing memory management and improving efficiency.

- `Page Shift`: determines the size of each `Heap Page`, which impacts the granularity of memory allocation. It ranges from 1 KB to 256 KB at powers of 2. A lower shift results in smaller memory allocations, while a higher shift allows for larger allocations.
- `Page Count`: specifies the initial number of pages allocated for the heap. Ranging from 16 to 4096, this defines the number of pages allocated for the heap and influences the total, initial memory allocated.

## Weaver Settings

These are settings that affect the Fusion IL Weaver, which is used to generate low-level netcode and inject it into the `Assembly-CSharp.dll`.

- `Assemblies to Weave`: list of assemblies that are going to be weaved. They are not case sensitive. By default, these following are included:
  - `Fusion.Unity`;
  - `Assemble-CSharp`;
  - `Assembly-CSharp-firstpass`;
  - `Fusion.Addons.Physics` (if the project is using Fusion's physics systems).
- `Use Serialized Dictionary`: if checked, `Fusion.SerializeableDictionary` will be used to store the initial value of Networked Properties. If unchecked, weaver will use `System.Generic.Dictionary` instead; though this type is not Unity-serializable, custom serializers such as Odin may support it.
- `Null Checks for Networked Properties`: if set, the weaver will add a check if any `Fusion.NetworkBehaviour` with Networked properties have an associated Fusion.NetworkObject attached to them.
- `Check Rpc Attribute Usage`: if set, the weaver will check if `Fusion.RpcAttribute` is used in types that do not support it. For example, if `Fusion.RpcAttribute` is added to a `Unity.MonoBehaviour` method and this is checked, a warning will be logged, specifying that RPCs can only be added to `Fusion.NetworkBehaviour` and `Fusion.SimulatedBehaviours`; however, requires all types to be scanned and can increase weaving and script compilation time.[You can read more about rules regarding RPCs here.](data-transfer/rpcs.md)
- `Check Networked Properties Being Empty`: if checked, users will get a warning if they try to define a property with the `Fusion.NetworkedAttribute` improperly. The getters and setters for these properties should be empty, such as with the following:

```csharp
[Networked]
public int NetworkedProperty {get; set;}
```

[You can read more about setting up Networked Properties properly here.](data-transfer/networked-properties.md)

## Prefabs

These two settings handle how prefabs are unloaded.

- `Unload Prefab On Releasing Last Instance`: if true, prefabs will be unloaded when the last instance is released.
- `Unload Prefabs On Shutdown`: if true, all prefabs will be unloaded on shutdown.

Unloading prefabs no longer needed can help improve memory usage but will require them to be reloaded if needed again.

## Log

These settings control logging from Fusion. They are not written to the config, but instead control Unity's `Scripting Define Symbols` (in `Player Settings`) so changing either value will result in a script recompile. Keeping logging compile-time gated means log levels and channels can be stripped from a build entirely, removing runtime overhead they would otherwise carry.

- `Log Level`: A dropdown that sets the minimum severity of message that gets compiled in. Anything below the selected level is removed.

- `Trace Channels`: Controls the set of channels which logging will be compiled in for, use this to selectively enable logging for specified sub-systems.


## Auto-Generated

This section shows off automatically generated information.

- `Show Network Prefab Inspector`: opens up a window, allowing users to look at the different prefabs in the project that contain a `Fusion.NetworkObject` component and have `Fusion.NetworkObject.IsSpawnable` enabled.
- `Prefabs`: below the previously mentioned button is a dropdown list of each prefab that would be listed `NetworkObject` prefab in the project. This list cannot be updated by the user directly; however, additional prefabs can be registered at runtime with `Fusion.NetworkPrefabTable.TryAddSource`.
- `Behaviour Meta`: an auto-generated list containing meta information about all the `Fusion.SimulationBehaviours` in the project such as execution order.

## Network Prefabs Inspector

As previously mentioned, the `Network Prefabs Inspector` allows users to inspect prefabs that contain a `Fusion.NetworkObject` component and have `Fusion.NetworkObject.IsSpawnable` enabled in more detail.

![Example view of the Network Prefabs Inspector.](https://doc.photonengine.com/docs/img/fusion/v2/manual/network-prefabs-inspector.png)

*Example view of the Network Prefabs Inspector.*

The main toolbar of this window has the following functionality:

- `Refresh`: refreshes the list and updates it if any new prefabs are made;
- `Sync Selection`: if turned on, Unity will select the prefab asset that is highlighted in the window;
- `Loaded Only`: if turned on, only prefabs that are loaded will be displayed.

Each row presents a different prefab; each column in this window represents the following:

- `State`: shows whether or not the prefab is currently loaded.
- `Type`: shows what kind of prefab this object is, referring to how it will be loaded.
  - `R`: A prefab placed in a `Resources` folder;
  - `SL`: A static prefab placed outside of a `Resources` folder;
  - `A`: A prefab loaded as an `Addressable` (not pictured.)
- `PrefabId`: the id assigned to the prefab by Fusion.
- `Path`: the file path to the prefab.
