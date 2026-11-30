---
title: Fusion Object Pooling
url: https://doc.photonengine.com/fusion/v2/technical-samples/fusion-object-pooling
product: fusion
version: v2
language: en-us
description: "Fusion 2 Object Pooling sample: implement a custom INetworkObjectProvider with AcquireInstance and ReleaseInstance to reuse NetworkObject prefabs on spawn."
timestamp: 2026-09-04
---

# Fusion Object Pooling

## Overview

![Overview](https://doc.photonengine.com/docs/img/fusion/samples/fusion-object-pooling/fusion-object-pooling-overview.jpg)

*Overview*

The `Fusion Object Pooling` sample aims to showcase how a custom `INetworkObjectProvider` implementation can be used to pool objects and avoid having to instantiate a new prefab for every `NetworkObject` spawned by the `NetworkRunner`.

With a custom implementation it is possible to keep track and re-use objects, making spawning and despawning more efficient.

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.2</td><td>Sep 04, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-object-pooling-2.1.2.zip?pre=sp">Fusion Object Pooling 2.1.2</a></td></tr><tr><td>2.0.5</td><td>Mar 04, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-object-pooling-2.0.5.zip?pre=sp">Fusion Object Pooling 2.0.5</a></td></tr></tbody></table>


## INetworkObjectProvider Interface

Interface which defines the handlers for `NetworkRunner` `Spawn()` and `Despawn()` actions. Passing an instance of this interface to `NetworkRunner.StartGame(Fusion.StartGameArgs)` as the `StartGameArgs.ObjectProvider` argument value will assign that instance as the handler for runner `Spawn()` and `Despawn()` actions.

## Acquire Instance

The `AcquireInstance` method is called whenever the `NetworkRunner` needs a `NetworkObject` instance - both prefabs and scene objects, it has a `NetworkObjectAcquireContext` and expects a `NetworkObject` as output result.
The `context.TypeId` field (a `NetworkObjectTypeId`) describes which kind of object is requested, for prefabs the prefab id is read via `context.TypeId.AsPrefabId`.
For scene objects Fusion provides the instance via `context.AttachableInstance` and the provider only needs to return it, scene objects are never pooled.

Since Fusion 2.1 `AcquireInstance` replaces the now obsolete `AcquirePrefabInstance` method.

The default implementation behaviour is to simply `Instantiate` a new `GameObject`.

## Release Instance

The `ReleaseInstance` method is called when the `NetworkRunner` is despawning a `NetworkObject`, the method provides the runner reference and a `NetworkObjectReleaseContext` that holds some context information like the `NetworkObject`, the `NetworkObjectTypeId`, if it is a nested object and more.

The default implementation behaviour is to simply `Destroy` the `GameObject`.
Only regular prefab instances are pooled, nested prefab objects (`NetworkTypeIdKind.PrefabNested`) are deactivated instead of destroyed because their `GameObject` is part of a pooled root's baked hierarchy, Fusion re-attaches and re-activates them when the pooled root is reused.

## Pooling Implementation

This sample uses a custom implementation that will store previous released `NetworkObject`s and re-use these already instantiated prefabs when
a new spawn occur.

> **Warning: Reset Local State**
> 
> When borrowing an object from the pool or returning it, make sure to reset any local (non-networked) state on the object, e.g. rigidbody velocities, animators, particle and trail effects, timers and other plain C# fields.
> Otherwise, that state bleeds through the lifetimes of the pooled object into its next use.
> Networked state does not need to be reset manually, it is reset by Fusion on its own.

## How to test the sample

Open and run the scene `FusionObjectPooling` and press the `Start` button, a new session will be started using `AutoHostOrClient` as game mode.

After connecting the host should be able to spawn 2 types of objects using the in-game buttons, a cube and a sphere object. Hit `Despawn All` and notice how the objects are disabled instead of destroyed, they are now ready to be used again when a new prefab of their type is spawned.

It is possible to press the `Make Pooled Object Transparent` to change the behaviour of pooled object, they will now be set as kinematic and will stay transparent on the game view. This has no real use besides making it easier to see that these objects are free/released.

It is also possible to set a maximum amount of pooled object per type by changing the `Max Pool Count` input field, use 0 for unlimited pooled object and any positive number to limit the amount of stored object per type. For instance setting it to 10 will make any extra `NetworkObject` released after already having 10 free/pooled/released objects of the same type to be destroyed instead.

## Complete Code Snippet

The following is a complete code snippet from this sample's Network Object Provider, but with some few specific logic removed to make it more generic and ready to be used.

````csharp
public class PoolObjectProvider : Fusion.Behaviour, INetworkObjectProvider
{
    /// <summary>
    /// If enabled, the provider will delay acquiring a prefab instance if the scene manager is busy.
    /// </summary>
    [InlineHelp]
    public bool DelayIfSceneManagerIsBusy = true;

    private Dictionary<NetworkPrefabId, Queue<NetworkObject>> _free = new Dictionary<NetworkPrefabId, Queue<NetworkObject>>();

    /// <summary>
    /// How many objects are going to be kept on the pools, 0 or negative means to pool all released objects.
    /// </summary>
    private int _maxPoolCount = 0;

    /// The base <see cref="NetworkObjectProviderDefault"/> by default simply instantiate a new game object.
    /// Let's create a method to use a custom logic that will pool objects.
    protected NetworkObject InstantiatePrefab(NetworkRunner runner, NetworkObject prefab,
        NetworkPrefabId contextPrefabId)
    {
        var result = default(NetworkObject);

        // Found free queue for prefab AND the queue is not empty. Return free object.
        if (_free.TryGetValue(contextPrefabId, out var freeQ))
        {
            if (freeQ.Count > 0)
            {
                result = freeQ.Dequeue();
                result.gameObject.SetActive(true);
                return result;
            }
        }
        else
        {
            _free.Add(contextPrefabId, new Queue<NetworkObject>());
        }

        // -- At this point a free queue was not yet created or was empty. Create new object.
        result = Instantiate(prefab);

        return result;
    }

    protected void DestroyPrefabInstance(NetworkRunner runner, NetworkPrefabId prefabId, NetworkObject instance)
    {
        // No free queue for this prefab OR the pool already have the max amount of object we defined. Should be destroyed.
        if (_free.TryGetValue(prefabId, out var freeQ) == false || (_maxPoolCount > 0 && freeQ.Count >= _maxPoolCount))
        {
            Destroy(instance.gameObject);
            return;
        }

        // Free queue found. Should cache.
        freeQ.Enqueue(instance);

        // Make objects inactive.
        instance.gameObject.SetActive(false);
    }

    // AcquireInstance is called whenever the NetworkRunner needs ANY NetworkObject instance - prefabs AND scene objects.
    public NetworkObjectAcquireResult AcquireInstance(NetworkRunner runner, in NetworkObjectAcquireContext context,
        out NetworkObject instance)
    {

        instance = null;

        if (DelayIfSceneManagerIsBusy && runner.SceneManager.IsBusy)
        {
            return NetworkObjectAcquireResult.Retry;
        }

        // For scene objects Fusion provides the instance via context.AttachableInstance,
        // the provider just needs to return it. Scene objects are never pooled.
        if (context.TypeId.IsSceneObject)
        {
            if (context.AttachableInstance)
            {
                instance = context.AttachableInstance;
                return NetworkObjectAcquireResult.Success;
            }

            // the scene will be loaded, eventually
            return NetworkObjectAcquireResult.Retry;
        }

        Assert.Check(context.AttachableInstance == null, "AttachableInstance is not supported for prefabs");

        if (!context.TypeId.IsPrefab)
        {
            return NetworkObjectAcquireResult.Failed;
        }

        var prefabId = context.TypeId.AsPrefabId;

        NetworkObject prefab;
        try
        {
            prefab = runner.Prefabs.Load(prefabId, isSynchronous: context.IsSynchronous);
        }
        catch (Exception ex)
        {
            Log.Error($"Failed to load prefab: {ex}");
            return NetworkObjectAcquireResult.Failed;
        }

        if (!prefab)
        {
            // this is ok, as long as Fusion does not require the prefab to be loaded immediately;
            // if an instance for this prefab is still needed, this method will be called again next update
            return NetworkObjectAcquireResult.Retry;
        }

        instance = InstantiatePrefab(runner, prefab, prefabId);
        Assert.Check(instance);

        if (context.DontDestroyOnLoad)
        {
            runner.MakeDontDestroyOnLoad(instance.gameObject);
        }
        else
        {
            runner.MoveToRunnerScene(instance.gameObject);
        }

        runner.Prefabs.AddInstance(prefabId);
        return NetworkObjectAcquireResult.Success;
    }

    public void ReleaseInstance(NetworkRunner runner, in NetworkObjectReleaseContext context)
    {
        var instance = context.Object;

        // Only pool prefabs.
        if (!context.IsBeingDestroyed)
        {
            switch (context.TypeId.Kind)
            {
                case NetworkTypeIdKind.Prefab:
                    DestroyPrefabInstance(runner, context.TypeId.AsPrefabId, instance);
                    break;
                case NetworkTypeIdKind.PrefabNested:
                    // Do NOT destroy nested prefab objects: their GameObject is part of a pooled root's baked
                    // hierarchy. Deactivate instead - Fusion re-attaches and re-activates them when the pooled
                    // root is reused.
                    instance.gameObject.SetActive(false);
                    break;
                default:
                    Destroy(instance.gameObject);
                    break;
            }
        }

        if (context.TypeId.IsPrefab)
        {
            runner.Prefabs.RemoveInstance(context.TypeId.AsPrefabId);
        }
    }

    // Without this, prefabs loaded through the provider are never unloaded when the runner shuts down.
    public void Shutdown(NetworkRunner runner)
    {
        var prefabs = runner.Prefabs;
        if (prefabs?.Options.UnloadUnusedPrefabsOnShutdown == true)
        {
            prefabs.UnloadUnreferenced(includeIncompleteLoads: true);
        }
    }

    public NetworkPrefabId GetPrefabId(NetworkRunner runner, NetworkObjectGuid prefabGuid)
    {
        return runner.Prefabs.GetId(prefabGuid);
    }

    public void SetMaxPoolCount(int count)
    {
        _maxPoolCount = count;
    }
}
````
