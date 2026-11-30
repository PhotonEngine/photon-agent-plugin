---
title: "What's New in 2.1"
url: https://doc.photonengine.com/fusion/v2/getting-started/release-notes/whats-new-2-1
product: fusion
version: v2
language: en-us
description: "Fusion 2.1 highlights: Forecast Physics, Object Send Priority, Shared Mode AOI, large data RPCs, custom Shared Mode plugins, tick rate and input delay settings."
timestamp: 2026-10-13
---

# What's New in 2.1

Fusion 2.1 contains many new features and improvements. The most important changes are explained in detail in this page. For a list of changes between Fusion 2 and 1 see [what's new 2.0](whats-new-2-0.md).

## Forecast Physics

Forecast Physics offers an alternative to fully simulating physics predictions, enabling the development of physics-based games with real-time physical interactions at a significantly lower CPU cost.

![Advanced Forecast Vehicle Physics Screenshot](https://doc.photonengine.com/docs/img/fusion/v2/samples/advanced-forecast-vehicle-physics/advanced-forecast-vehicle-physics.webp)

*Advanced Forecast Vehicle Physics Screenshot*

Forecast Physics is available in **Host, Server and Shared Mode**.

It uses extrapolation to place physics objects in the local time of all players. That way they are smoothly interactable from all clients.

For more information check out the [documentation page](https://doc.photonengine.com/fusion/v2/manual/physics).

## Object Send Priority

Object Send Priority gives control over the update rate of objects. In Fusion 2.0 and earlier every object synchronized Networked properties each send tick if possible. In Fusion 2.1 it is possible to reduce the send rate using object send priority.

- An object with send priority of `1` means the object is updated each send tick.
- `2` means the object is updated every other send tick resulting in a send rate of SendRate/2
- `3` means the object is updated every third send tick resulting in a send rate of SendRate/3 etc..

This allows for bandwidth to be saved on objects that don't require it. For example, objects that are far away from the target player.

### Per Player Priority

The API for adjusting `Priority` levels is the same for **Host, Server and Shared Mode** topologies, though there are different nuances to each.

To set the priority for a specific player call:

```cs
NetworkObject.SetPriority(PlayerRef player, int priority)
```

- In **Host / Server Mode** the host / server is in control of priority and has to set it for every player-object pair.
- In **Shared Mode** each client is in control of the send rate of objects it receives. So it is only **valid** to call `SetPriority` with the local `PlayerRef (NetworkRunner.LocalPlayer)`

To clear the priority

```cs
NetworkObject.ClearPriority(PlayerRef player)
```

This is equivalent to calling `SetPriority(player, 1)` and will set the object back to send on every send tick.

**Note**: If your application supports `Host Migration`, priorities must be re-applied on the new Host after a migration occurs. Use the `IAfterHostMigration` callback to do this.

### Using Lower Send Rates / Higher Priorities

Reducing the send rate, by increasing the send priority can cause object updates to be so infrequent that the object's render timeline may end before a new update arrives.

This can result in **uneven motion**. To mitigate this, you may need to adjust time settings using the `NetworkProjectConfig.TimeSynchronizationOverride`.

For more information check out the [documentation page](../../manual/advanced/send-priority.md).

## Shared Mode Configurable AOI

In Shared Mode the size of the Area of Interest cells and the size of the grid can be adjusted in the `NetworkProjectConfig`. In Fusion 2.0 and earlier it was fixed to 32 units.

![AOI Config](https://doc.photonengine.com/docs/img/fusion/v2/getting-started/whats-new-2-1/aoi-config.png)

*AOI Config*

## Large Data RPCs

Fusion 2.1 no longer has a limit of 512 bytes for RPC size, use `RpcChannel.ReliableLargeData`, documented in [Reliable Large Data RPCs](../../manual/data-transfer/rpcs.md#reliable-large-data).

- Large RPCs are not tick accurate.
- Order of Large RPCs is not preserved.

## Improved Master Client Switching

Clients can manually request a master client reassignment in case the master client becomes unresponsive but does not fully disconnect. This allows for much faster switching of the master client.

To enable this feature enable `AllowMasterClientReassignRequest` in the `NetworkProjectConfig`. By default, there is a 2-second reassignment threshold. This is the time in seconds in which the current master client has not been responsive (No messages received by the Photon Cloud). This threshold is adjustable in the `NetworkProjectConfig` via the `MasterClientReassignRequestThreshold` value.

> **Warning**
> 
> Setting `MasterClientReassignRequestThreshold` to `0` allows any client at any time to take over as the master client even if the current master is still responsive. This can be abused by malicious clients (hackers) to take over an existing session.

Master clients switching does not happen automatically when the master client becomes unresponsive (only on a full disconnect). A manual request from another client is needed. A request can be sent by any client using:

```cs
NetworkRunner.RequestMasterClientReassign();
```

To detect the master being inactive clients can check whether networked properties are being updated by the master client. If there are no existing properties that are being updated each tick a custom tracker can be added. A minimal setup can be:

1. A `int` property that is increment on the master client in FixedUpdateNetwork
2. A second property with the index of the "vice master client" who is responsible for checking whether updates from the master are received and calls `RequestMasterClientReassign` if the master has not recommended the first property for X seconds.

## Shared Mode Custom Plugins

Custom Plugins allow for code execution on the Photon Server in Shared Mode. This allows to add an additional layer of security to shared mode applications.

Custom Plugins are available for **Enterprise Cloud** Only.

Example code for moving the code from a loot chest from client authority to a custom plugin:

```cs
// Client Code
public class Chest : NetworkBehaviour
{
    [Networked]
    private TickTimer _openCooldown { get; set;}

    [Rpc(RpcSources.All, RpcTargets.StateAuthority, InvokeLocalMode = RpcInvokeLocalMode.ForwardToPlugin)]
    private void RPC_Open(RpcInfo info = default)
    {
        ///......
    }
}

// Plugin Extension
partial class Chest
{
    public bool IsOpen => _openCooldown.IsRunning;

    partial void RPC_Open(ref RpcInfo info)
    {
        // The RPC is intercepted and cancelled by the plugin instead of fowarded to the StateAuthority
        info.Cancel(); 

        if (IsOpen)
            return;

        // Networked properties are available and can be manipulated on the custom plugin
        _openCooldown = TickTimer.CreateFromSeconds(Runner, _closeAfterTime);

        for (int i = 0; i < _rollTables.Length; i++)
        {
            NetworkObject rollItem = _rollTables[i].Roll();

            Vector2 randomOffset = Random.RandomInsideUnitCircle() * 0.25f;
            randomOffset.x += i % 2 == 0 ? i * 0.5f : -i * 0.5f;

            Vector3 position = BakedPluginData.Position + BakedPluginData.Rotation * Vector3.forward * 1.5f + new Vector3(randomOffset.x, 0.0f, randomOffset.y);

            // The Plugin can perform actions such as Spawning NetworkObjects. (In this case spawning loot)
            NetworkObject rollInstance = Runner.Spawn(rollItem, position, BakedPluginData.Rotation);
        }
    }
}
```

For questions about Enterprise Cloud and to get early access for custom plugins, [contact us](https://www.photonengine.com/contact).

## Tick Rate

In Fusion 2, the tick rate was restricted to a limited set of options. Fusion 2.1 greatly expands this to allow any tick rate between 8hz and 256hz, and any send rate down to 1/8 the tick rate as long as it divides evenly.

In Shared Mode specifically, Fusion 2 locked the tick rate to 32hz and the send rate to 16hz. In Fusion 2.1 both rates remain subject to a cap of 32hz, but can be adjusted freely below this limit.

There are multiple ways to control Shared Mode tick rate:

1. TickRate and SendRate can be adjusted in the NetworkProjectConfig up to 32.
2. Or overridden for all sessions via the [dashboard](../../manual/advanced/dashboard-config.md)
3. Or overridden via [Webhooks](../../manual/advanced/webhooks.md#sharedtickconfig)

## Input Delay

In 2.1, Fusion now supports input delay in Server and Host Mode. Clients perform more resimulations when there is higher latency leading to more CPU usage. Input delay can help reduce the amount of resimulations clients have to perform.

Input delay is disabled by default. It can be enabled in NetworkProjectConfig via the `Input Delay Settings` field in the `Time` section or via code.

![Input Delay Config](https://doc.photonengine.com/docs/img/fusion/v2/getting-started/whats-new-2-1/input-delay1.png)

*Input Delay Config*

![Input Delay Config](https://doc.photonengine.com/docs/img/fusion/v2/getting-started/whats-new-2-1/input-delay2.png)

*Input Delay Config*

A fixed amount of minimum input delay can be added giving players a predictable gameplay experience or `ClientsCanAddInputDelayToLimitResims` can be enabled to allow the client to dynamically adjust the added delay to limit the amount of resimulation frames to a specific number.

## Shared Mode Docs

We have created a new and simplified version of our docs specifically for Fusion Shared Mode.

You can check out the new documentation by switching the documentation version to `Fusion 2 Shared` instead of `Fusion 2` in the version drop down. (Or [here](https://doc.photonengine.com/fusion/2-shared/fusion-shared-intro.md).)

We're looking for feedback of this new version of the docs and hope it helps new Fusion users which are only interested in Shared Mode to have a much smoother onboarding experience.

## New Fusion Hub

2.1 comes with a newly designed Fusion Hub. There is a separate hub for Shared Mode only projects displaying only relevant content and there is a new onboarding workflow simplifying the process of getting started.

![Fusion Hub](https://doc.photonengine.com/docs/img/fusion/v2/getting-started/whats-new-2-1/hub.png)

*Fusion Hub*

![Hub Select Mode](https://doc.photonengine.com/docs/img/fusion/v2/getting-started/whats-new-2-1/hub-choose.png)

*Hub Select Mode*

More Fusion Hub features are coming later with 2.1

## Photon Realtime

For advanced users, it is possible to use the full Photon Realtime API for room creation and bootstrap a Fusion session later on. This gives access to Realtime features such as SQL Lobbies, Matchmaking Slot Reservation, Friends and more.

If you are interested in accessing this feature please [contact us](https://www.photonengine.com/contact).

## Player Unique Id

Starting with Fusion 2.1, you can pass an ID via the `StartGameArgs.PlayerUniqueId` (long) when connecting to a session (supports both Shared and Client-Server Modes). This allows players to connect to the session using a consistent PlayerRef.

The `PlayerUniqueId` is not used as the `PlayerRef`. If it is the first time the player connects to the session, a new `PlayerRef` will be created. If the player has already connected to the session before using the same `PlayerUniqueId`, the same `PlayerRef` will be used.

## Debug Breakpoint Support

In Host / Server Mode debugging using breakpoints is possible without triggering a timeout. Fusion's Multi-Peer mode and Unity's Multiplayer Play Mode (MPPM) are both supported.

For more information check out the [documentation page](../../manual/testing-and-tooling/breakpoint-support.md).

## Cloud Connection Lost Robustness Improvements

The Fusion SDK version 2.1 enhances connection stability by extending the existing automatic connection lost handling (introduced in 2.0.5). For **Servers** that lose connection to the Photon Cloud, the default behavior is now **`CloudConnectionLostMode.MoveSessionToNewRoom`**. If the initial **Quick Re-join** attempt fails, the Server will automatically generate a new Session ID, create a new room, and notify all **directly connected** clients to transition to this new room within 10 seconds, ensuring the **Game Session** continues uninterrupted. Developers can now also control this process via the new **`NetworkRunner.CloudConnectionLostCurrentMode`** field to enable the new room transfer, keep the original Quick Re-join behavior, or disable the feature entirely.

More information can be found at the [documentation page](../../manual/connection-and-matchmaking/lost-connection-handling.md).
