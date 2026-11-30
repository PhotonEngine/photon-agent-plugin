---
title: "Photon Connection Lost & Quick Reconnect"
url: https://doc.photonengine.com/fusion/v2/manual/connection-and-matchmaking/lost-connection-handling
product: fusion
version: v2
language: en-us
description: "Handle Photon Cloud disconnects in Fusion Client/Server modes: quick re-join, the NetworkRunner.CloudConnectionLost callback and the CloudConnectionLostMode."
timestamp: 2026-11-04
---

# Photon Connection Lost & Quick Reconnect

## Feature Overview

Starting with Fusion 2.0.5, a new feature has been introduced to handle Connection Lost cases with the Photon Cloud more gracefully, automatically re-joining sessions. This feature enables better handling of network disconnections, giving developers more control over how their applications respond to connection issues related to the Photon Cloud. By default, the peer will attempt to reconnect to the Photon Cloud up to five times. If all five attempts fail, the peer will either disconnect or move to another session, depending on the configuration (see below for more information).

As an extension of this behavior, starting with Fusion 2.1, servers will also be able to move the session and clients into another room if a quick re-join isn't possible. This enhances the overall robustness of the Fusion Server, ensuring it remains operational even in severe cases.

This feature applies only to Client/Server Modes — Host, Server, and Client. Shared Mode is not supported.

## API

### Overview

Along with the internal behavior of the automatic reconnection, a new callback, `NetworkRunner.CloudConnectionLost`, was also introduced. This callback is invoked every time the peer attempts to automatically reconnect to the same `Game Session` and notify the developer, along with providing an opportunity to implement custom behavior based on the connection status.

```csharp
NetworkRunner.CloudConnectionLost += (NetworkRunner runner, ShutdownReason reason, bool reconnecting) => { ... };
```

- `runner`: Reference to the NetworkRunner instance.
- `reason`: The `ShutdownReason`, indicating why the connection was lost.
- `reconnecting`: A boolean flag indicating if the peer is trying to re-join a session. It is `false` once the peer has stopped trying (see [When Re-joining Is Not Possible](#when-re-joining-is-not-possible)).

Available on Fusion 2.1 onwards, it is also possible to set which behavior will be active via the `NetworkRunner.CloudConnectionLostCurrentMode` field, which can be set to:

- `CloudConnectionLostMode.Disabled`: to completely disable the feature.
- `CloudConnectionLostMode.QuickRejoin`: which enables just the quick re-join stage.
- `CloudConnectionLostMode.MoveSessionToNewRoom`: which, along with the quick re-join, also enables the Server to move into another Room.

Available on Fusion 2.1.4 onwards, `NetworkRunner.HasGivenUpReconnecting` signals if the peer has stopped trying to re-join the Photon Cloud.

Available on Fusion 2.1.4 onwards, `StartGameArgs.DisableServerOffCloudShutdown` keeps a dedicated Server running once it has stopped trying and no players are left, instead of shutting it down (see [When Re-joining Is Not Possible](#when-re-joining-is-not-possible)).

> **Warning**
> 
> `NetworkRunner.CloudConnectionLost` and `CloudConnectionLostMode` need to be set on the `NetworkRunner` **before** `StartGame() is called.

### Triggering Conditions

The feature will fire in two main scenarios:

1. **Photon Cloud Timeout**: When a disconnect occurs due to a Photon Cloud Timeout, the callback will receive a `ShutdownReason.PhotonCloudTimeout`.
2. **Session Not Found**: If the session was closed/terminated before a re-join attempt could succeed, the callback will receive a `ShutdownReason.GameNotFound`.

## Client Behavior

When the feature is enabled, the peer will not shut down automatically upon losing connection to the Photon Cloud and will attempt to automatically re-join the session.

The callback can be implemented and used to notify the player that a reconnection process is in place and the game will continue shortly, for example.

## Server Behavior

### Only Quick Re-join is Enabled

> This is the only available option for Fusion 2.0.5+.

If the server loses connection to the Photon Cloud and cannot rejoin after the reconnection attempts (same behavior as the Client described above):

- The Fusion Plugin will automatically set the Session as *Invisible* and *Closed*.
- No new clients will be able to join the session.
- Existing **directly connected** clients will stay connected and continue playing normally.

This guarantees that the Server keeps running and the `Game Session` stays active for already connected players, even if it loses connection to the Photon Cloud. Once no directly connected clients are left, a dedicated Server shuts down (see [When Re-joining Is Not Possible](#when-re-joining-is-not-possible)).

### Move Session to a new Room

> Available only on Fusion 2.1.0+ and enabled by default.

If the server loses connection to the Photon Cloud it attempts Quick Re-join, as above.

If that also fails then it will move the session to a new room:

- It will generate a new Session ID (based on the current Session ID or by invoking the `StartGameArgs.SessionNameGenerator`) and append `[bkp-<6 random hexadecimal characters>]` to prevent clashes with other Sessions. Keep in mind, the entire Session ID will be a maximum of 200 characters and will be automatically trimmed if it exceeds this limit.
- Create a new Session with the generated ID and set it as *Invisible*.
- Notify all **directly connected** clients to connect to another Session.
- Wait up to 10 seconds for clients to reconnect.
- Make the Session *Visible* again so other clients can find and join it.

The `Game Session` continues normally during the transfer and the room can be matchmade against after the transfer.

### Notes

- If the Server is the only peer in the Session, the Session is removed as soon as the Photon Cloud drops the Server, so the quick re-join cannot find it. The Server then moves the Session to a new Room, or stops trying when only the quick re-join is enabled. A dedicated Server that stops trying shuts down right away, as no players are left.
- If the Photon Cloud drops the Server before its quick re-join completes, the Session stays invisible and closed after the re-join, and only the Clients already connected keep playing. Do not set `SessionInfo.IsOpen` or `SessionInfo.IsVisible` back to `true` in this case: Clients that join afterwards cannot connect to the Server.
- If the Server's main thread stalls for longer than `KeepAliveInBackground` (60 seconds by default), the Photon client disconnects cleanly instead of timing out. The Fusion Plugin treats this as the Server leaving: it closes the Session and disconnects all Clients.

## When Re-joining Is Not Possible

If every re-join attempt fails, and moving the Session is disabled or also fails:

- `NetworkRunner.CloudConnectionLost` is invoked one last time with `reconnecting` set to `false`, along with the `ShutdownReason` of the last failure.
- The `NetworkRunner` keeps running without a connection to the Photon Cloud. Directly connected peers keep playing, but there is no matchmaking, no new players can join and Host Migration is not available.
- This is final for that `NetworkRunner`: it does not try to reconnect again, and there is no API to reconnect a running `NetworkRunner`. A Client is the exception: if its Server later moves the Session, the Client follows it and reconnects.
- `NetworkRunner.HasGivenUpReconnecting` returns `true` while in this state.

The game decides what happens next, for example finishing the match over the direct connections, or calling `NetworkRunner.Shutdown()`.

A dedicated Server (`GameMode.Server`) shuts itself down with `ShutdownReason.UnableToMatchmake` once no players are left, or right away when none are connected as it stops trying. To keep it running instead, set `StartGameArgs.DisableServerOffCloudShutdown` to `true`.

## Example

Here's a basic implementation of the Cloud Connection Lost feature:

```csharp
public class NetworkRunnerCloudConnectionLost : MonoBehaviour
{
    private void Start()
    {
        // Valid only for 2.1.0+
        // Set Cloud Connection Lost Mode.
        // CloudConnectionLostMode.MoveSessionToNewRoom is already the default
        NetworkRunner.CloudConnectionLostCurrentMode = NetworkRunner.CloudConnectionLostMode.MoveSessionToNewRoom;

        // Valid for 2.0.5+ and 2.1.0+
        NetworkRunner.CloudConnectionLost += OnCloudConnectionLost;
    }

    private void OnCloudConnectionLost(NetworkRunner runner, ShutdownReason reason, bool reconnecting)
    {
        if (reconnecting)
        {
            // e.g. notify player the game is reconnecting
            Debug.Log($"Cloud Connection Lost: {reason}, reconnecting...");
            // then, wait for automatic reconnection to complete
            StartCoroutine(WaitForReconnection(runner));
        }
        else
        {
            Debug.Log($"Cloud Connection Lost: {reason}.");
            // Reconnection is not possible, the NetworkRunner keeps running over direct connections
            // e.g. notify the user, or shut down the NetworkRunner once the match is over
            // A dedicated Server shuts down by itself once no players are left, unless StartGameArgs.DisableServerOffCloudShutdown is set
        }
    }

    private IEnumerator WaitForReconnection(NetworkRunner runner)
    {
        // e.g. notify player the game has reconnected
        yield return new WaitUntil(() => runner.IsInSession);
        Debug.Log("Reconnected to the Cloud!");
    }
}
```

This example demonstrates how to register the callback, handle different scenarios, and wait for a successful reconnection.
