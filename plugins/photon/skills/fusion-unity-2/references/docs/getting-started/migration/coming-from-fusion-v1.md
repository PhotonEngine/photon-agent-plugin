---
title: Coming from Fusion 1
url: https://doc.photonengine.com/fusion/v2/getting-started/migration/coming-from-fusion-v1
product: fusion
version: v2
language: en-us
description: "Upgrade a Fusion 1 project to Fusion 2: interest callbacks, new interpolation, local-space NetworkTransform, change detection and the API changes to update."
timestamp: 2026-09-03
---

# Coming from Fusion 1

## New Features

Fusion 2 brings a variety of new features and improvements to Fusion enhancing the API while keeping true to the core principles of Fusion. Here is a list of the most important improvements:

### Interest Enter/Exit Callbacks

New `IInterestEnter` and `IInterestExit` callbacks have been added to Fusion. These are fired when an Network Object enters/exists a given Player's AOI regions, as well as when a player explicitly has interest in an Object added or removed (using `Runner.SetPlayerAlwaysInterested()`). The callbacks are reliably computed on the server in Server, Host and Shared Mode.

### Interpolation Targets

Working with interpolation targets could be difficult to get right with fusion 1 especially when parenting Network Objects. With Fusion 2 we have simplified interpolation. There are no interpolation targets anymore, instead the Transform with the NetworkTransform itself is interpolated.

### NetworkTransform

There have been a few changes to `NetworkTransform`. See [Network Transform](../../manual/network-transform.md)

#### Local Space

`NetworkTransform` now stores its TRS data (Position/Rotation/Scale) in local space. This means:

- Child and Nested `NetworkTransform`s are MUCH more data efficient
- However, Area Of Interest position is no longer valid for nested `NetworkObject`s. `AreaOfInterestOverride` has been introduced to account for this, and allows a `NetworkObject` to specify another `NetworkObject` position to be used to determine Player Interest.

#### Sync Scale

The Transform's localScale now can optionally be synced.

#### Sync Parent

A `NetworkObject`s parent now can optionally be synced. A valid `NetworkBehaviour` must be present on the parent transform, and the `NetworkTransform` must be on the root of the Network Object.

### NetworkPosition / NetworkRotation

NetworkPosition and NetworkRotation are no longer available in Fusion 2. Since Fusion only synchronizes data that changes using NetworkTransform is a sufficient replacement in cases where only the position or rotation on an object is updated. However, in cases where both the position and rotation of an object change but only one of the two values should be synchronized a custom component inheriting from [NetworkTRSP](../../manual/sync-components/network-trsp.md) is needed.

### Network Physics

`NetworkRigidBody` and `NetworkPhysicsSimulation` have been removed from the Fusion DLL.
Fusion 2.1 has three approaches to networking physics - [Forecast](../../manual/physics/physics-forecast.md), [Forecast Disabled](../../manual/physics/physics-forecast-disabled.md) and the [Physics Addon](../../addons/physics-addon-2.1.md).
See the [Physics](../../manual/physics/physics-overview.md) page for a comparison and for choosing an approach.

The built-in Forecast and Forecast Disabled modes synchronize physics objects via `NetworkTransform` and are sufficient for most use cases.
The Physics Addon provides full client-side prediction of rigidbodies for use cases that require high precision real-time physics interactions, at a higher CPU cost due to resimulation of the physics steps.

While `NetworkTransform` has removed its InterpolationTarget requirement in Fusion 2, the addon's `NetworkRigidbody` still has an `InterpolationTarget` property.
However, an Interpolation Target is only needed for very specific use cases, and typically can be left as `null` (indicating that the rigidbody transform will be moved for interpolation).

### Change Detection

A new change detection API actually allows not only to detect changes in `Render` but also in `FixedUpdateNetwork` to trigger gameplay logic.
Please check the [Change Detection](../../manual/data-transfer/change-detection.md) page for more information on how to use the new API.

### Tick-Accurate Shared Mode

Shared Mode is now tick-accurate. This brings many improvements;

- Shared Mode interpolation is now much snappier and more accurate.
- `TickTimer` is now valid in Shared Mode.
- Networked `Tick` values are now meaningful in Shared Mode.

### Custom Interpolation

We add a new interpolation API to access data points. It gives you access of the from/to data buffers and the interpolation alpha that Fusion uses to interpolate all Networked Properties.

### Lag Compensation Improvements

Lag compensation has been improved. There is no longer a need to position animated hitboxes ahead of Render to have them in the correct position. The lag compensation will automatically use the correct interpolated animation position from Render which matches what the player saw on their screen. Additionally lag compensation supports 2d uses cases and allows querying against the 2d physics scene now.

# Upgrading to Fusion 2

## Video

There is a video tutorial covering the upgrade process for simple Fusion projects.

[Watch video](https://www.youtube.com/embed/-1gfz-jwZjQ?si=On7BVPsTJ6ZFudHp)

## Upgrade the Unity Version

Fusion 2 supports Unity 2021.x and newer versions of Unity. For projects on older Unity versions first upgrade Unity before attempting to upgrade Fusion.

## Upgrading the SDK

0. Before upgrading your project make sure to back up your project using a version control system software or equivalent method.
1. Backup the `NetworkProjectConfig` by moving it from `Assets/Photon/Fusion/Resources/NetworkProjectConfig` to `Assets/NetworkProjectConfig`.
2. Delete the `/Photon` folder from your project.
3. Download the Fusion 2 SDK and import the Unity package.
4. Move `NetworkProjectConfig` back under ``Assets/Photon/Fusion/Resources/NetworkProjectConfig`.
5. Fusion 2 needs a separate App Id than Fusion 1 projects to work. Create a new AppId [here](https://dashboard.photonengine.com/publiccloud) and select Fusion 2 while creating. Insert the new AppId under `Fusion > Fusion Hub` in Unity.
6. Open `/Packages/manifest.json` and replace the existing addressable package with `"com.unity.addressables": "1.21.12"` (or add new if Addressables are not installed). Save the file.

After you are done importing the package there will be many errors in the console. These need to be manually corrected by upgrading the API.

## API Changes

### Simple API Changes

| Previous API | New API |
| --- | --- |
| (int)PlayerRef | PlayerRef.PlayerId |
| PlayerRef.IsValid | PlayerRef.IsRealPlayer |
| (int)SceneRef | SceneRef.FromIndex |
| NetworkObject.NetworkGuid | NetworkObject.NetworkTypeId |
| INetworkObjectPool | INetworkObjectProvider. |
| NetworkTransform/NetworkTRSP.TeleportToPosition() | NetworkTransform.Teleport() |
| Runner.Config.DefaultPlayers | Runner.Config.Simulation.PlayerCount |
| [Accuracy] | Remove the attribute. No replacment. |
| NetworkRunner.IsVisible | NetworkRunner.GetVisible() and SetVisible() |
| Runner.SimulationConfig.Topology | Runner.Topology |
| NetworkCharacterControllerPrototype | NetworkCharacterController |
| Runner.Simulation.X (Runner.Simulation.Tick) | Runner.X (Runner.Tick) |
| Runner.MultiplePeerUnityScene | Runner.SimulationUnityScene |
| Runner.SetActiveScene | Runner.LoadScene (must only be called on host/master client) |
| RunnerVisibilityNodes | RunnerEnableVisibility |


### NetworkObjectPool

The pooling API has changed significantly to allow for asynchronous loads.

`INetworkObjectPool` has been renamed to `INetworkObjectProvider`.
There are two ways to migrate an existing pool, depending on how much control is needed.

#### Option A: Derive From NetworkObjectProviderDefault

For simple use cases like pooling it is no longer necessary to implement the full interface.
The default implementation `NetworkObjectProviderDefault` provides two new simpler virtual methods, `InstantiatePrefab()` and `DestroyPrefabInstance()`, which can be overridden to take instances from and return instances to a pool:

```csharp
public class PooledNetworkObjectProvider : NetworkObjectProviderDefault
{
    protected override NetworkObject InstantiatePrefab(NetworkRunner runner, NetworkObject prefab)
    {
        // Get object from pool and return it.
    }

    protected override void DestroyPrefabInstance(NetworkRunner runner, NetworkPrefabId prefabId, NetworkObject instance)
    {
        // Return the instance to the pool.
    }
}
```

#### Option B: Implement INetworkObjectProvider Directly

Implementing the interface directly gives full control over how instances are provided.
When migrating a direct implementation, note that the `ReleaseInstance` and `AcquireInstance` functions have been adjusted.

```csharp
public void ReleaseInstance(NetworkRunner runner, NetworkObject no, bool isSceneObject)
{
    ....
}
```

to

```csharp
public void ReleaseInstance(NetworkRunner runner, in NetworkObjectReleaseContext context)
{
    var no = context.Object;
}
```

`AcquireInstance(NetworkRunner runner, NetworkPrefabInfo info)` is now `AcquireInstance(NetworkRunner runner, in NetworkObjectAcquireContext context, out NetworkObject result)`.
The return parameter is no longer the object but the result `(NetworkObjectAcquireResult.Success)`.
The object is passed via the `out` parameter instead.
The method is also called for scene objects, which are provided ready to attach via `context.AttachableInstance`.
In Fusion 2.0 this method was named `AcquirePrefabInstance` and only handled prefabs, it is obsolete since Fusion 2.1.

`IsSceneObject` in the context parameter has been replaced with `context.TypeId.IsSceneObject`.

From:

```csharp
public NetworkObject AcquireInstance(NetworkRunner runner, NetworkPrefabInfo info)
{
    NetworkObject prefab;
    if (NetworkProjectConfig.Global.PrefabTable.TryGetPrefab(info.Prefab, out prefab))
    {
        var newO = ...
        return newO;
    }
    return null;
}
```

To:

```csharp
public NetworkObjectAcquireResult AcquireInstance(NetworkRunner runner, in NetworkObjectAcquireContext context, out NetworkObject result)
{
    if (context.TypeId.IsSceneObject)
    {
        // Scene objects are provided by Fusion, just return the instance (Retry while the scene is still loading).
        result = context.AttachableInstance;
        return result ? NetworkObjectAcquireResult.Success : NetworkObjectAcquireResult.Retry;
    }

    NetworkObject prefab;
    if (NetworkProjectConfig.Global.PrefabTable.TryGetPrefab(context.TypeId.AsPrefabId, out prefab, true) == NetworkPrefabTableGetPrefabResult.Success)
    {
        var newO = ....
        result = newO;
        return NetworkObjectAcquireResult.Success;
    }

    result = null;
    return NetworkObjectAcquireResult.Failed;
}
```

`NetworkProjectConfig.Global.PrefabTable.TryGetPrefab(info.Prefab, out prefab)` now has an additional `bool` IsSynchronous parameter (set to true to keep same behavior) and returns a `NetworkPrefabTableGetPrefabResult` enum instead of a bool.

### Change Detection

`OnChanged` has been removed. Fusion 2 offers a new more extensive API that allows to detect changes both in Render and FixedUpdateNetwork. You can learn more about the new change detection API [here](../../manual/advanced/network-buffers.md).

Here is a simple example of replacing `OnChanged` with the equivalent `Render` based change detection.

From:

```csharp
public class Example : NetworkBehaviour
{
    [Networked(OnChanged = nameof(OnStateChanged))]
    public int State { get; set; }
    
    public static void OnStateChanged(Changed<Example> changed)
    {
        var value = changed.Behaviour.State;

        changed.LoadOld;
        var oldValue = changed.Behaviour.State;
    }
}
```

To:

```csharp
public class Example : NetworkBehaviour
{
    private ChangeDetector _changes;
    
    [Networked]
    public int State { get; set; }

    public override void Spawned()
    {
        _changes = GetChangeDetector(ChangeDetector.Source.SimulationState);
    }

    public override void Render()
    {
        foreach (var change in _changes.DetectChanges(this, out var previousBuffer, out var currentBuffer))
        {
            switch (change)
            {
                case nameof(State):
                    var reader = GetPropertyReader<int>(nameof(State));
                    var (previous,current) = reader.Read(previousBuffer, currentBuffer);
                    OnStateChanged(previous, current);
                    break;
            }
        }
    }

    private void OnStateChanged(int oldValue,int value)
    {
    }
}
```

### On Changed Render

Instead of using a ChangeDetector, a separate attribute, `OnChangedRender` can be used on Networked Properties.  This will trigger the assigned method when a change to the Networked Property has been detected.

Here is an example:

```csharp
public class Example : NetworkBehaviour
{
    [Networked, OnChangedRender(nameof(OnColorChanged))]
    public Color NetworkedColor  { get; set; }
    
    public Material material;

    public void OnColorChanged()
    {
        material.color = NetworkedColor;
    }
}
```

Using the OnChangedRender attribute is a faster alternative to Change Detectors, but it does offer less flexibility and is best reserved for elements that won't affect gameplay too much.  Also, it does not support copying the previous state.  This can cause issues that, when an object is spawned, changes that should occur when a change is detected such as setting an object's color or display name, can be missed if not checked on Spawned.

### Interpolation Target

Interpolation Targets do no longer exist and are not necessary to use with `NetworkTransform`. The object with the `NetworkTransform` itself will be interpolated accordingly in `Render`.

### Predicted Spawning

Predicted spawning has been removed and there is no new APi to replaced it. `NetworkObjectPredictionKey` is no longer needed, remove it from the `Spawn` function.

### Physics

`NetworkRigidBody` and `NetworkPhysicsSimulation` have been removed from the Fusion DLL.
Replace them with one of the built-in [Forecast](../../manual/physics/physics-forecast.md) / [Forecast Disabled](../../manual/physics/physics-forecast-disabled.md) modes or with the [Physics Addon](../../addons/physics-addon-2.1.md), see the [Physics](../../manual/physics/physics-overview.md) page for choosing an approach.
`IBeforePhysicsStep` (and after) have been removed and need to be remapped to `RunnerPhysicsSimulate.OnBeforeSimulate` (and after).

### Shared Mode Improvements

Ticks are now aligned. This means you can use `Runner.Tick` to refer to a specific tick in shared mode and share that information with other clients. This also allows for the use of `TickTimer` in shared mode.

### Simulation Behaviours

`SimulationBehaviours` are no longer supported on `NetworkObjects`. Replace them with `NetworkBehaviour` and remove `IOnSpawned/IOnDespawned` interfaces and use `override Spawned/Despawned` instead.

### FixedUpdateNetwork on Proxies

`FixedUpdateNetwork` no longer executes on proxies by default.

In Server and Host Modes it can be manually enabled by calling `Runner.SetIsSimulated(Object, true);`. It's best to call this in `Spawned` to ensure that `FixedUpdateNetwork` starts running immediately. In Shared Mode, on proxies, it cannot be enabled.

### Scene Management

Scene management has been significantly changed to allow for addressable scenes and additive loading.

### Prototyping Add On

As of Fusion 2, the Prototyping add on is no longer supported. If migrating a project that utilized this add on, be sure to move it out of the Fusion folder before deleting it when following the [SDK upgrade steps](#upgrading-the-sdk). Many of the scripts in this folder can be updated using the previously listed migration tips, but it is recommended to remove these if they are not being used and/or write simpler versions of them where applicable.

### OrderAfter / Before

The `OrderAfter` and `OrderBefore` attributes have been removed. Instead, Unity's execution order is used. You can find the `Script Execution Order` of built-in Fusion types under `Edit > Project Settings > Script Execution Order`. Do **NOT** modify the execution order of built-in Fusion types.

To adjust the execution order of your scripts either manually add them to the list in the project settings or use the [DefaultExecutionOrder(x)] attribute.

E.g. `    [OrderAfter(typeof(HitboxManager))]` becomes `[DefaultExecutionOrder(-1995)]`.

### AOI INetworkRunnerCallbacks

There are two new callbacks that are called whenever an object enters or exits the AOI area of the client. Use these callbacks to hide/show objects accordingly.

In Fusion 1 manual detection of entering / exiting AOI was needed instead.

```csharp
public void OnObjectExitAOI(NetworkRunner runner, NetworkObject obj, PlayerRef player)
{
}

public void OnObjectEnterAOI(NetworkRunner runner, NetworkObject obj, PlayerRef player)
{
}
```

### PlayerRef

`PlayerRef` values are no long reused when a client disconnect, instead each connecting client is given a unique `PlayerRef` value. The Host is no longer given the `PlayerRef` value of `MaxPlayers - 1` instead the Host client receives the first `PlayerRef` which is the value `1`.
