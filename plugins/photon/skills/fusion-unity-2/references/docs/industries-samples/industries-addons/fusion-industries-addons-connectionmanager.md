---
title: Connection Manager
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-connectionmanager
product: fusion
version: v2
language: en-us
description: "Connection Manager addon handles Fusion connection launch and user spawning: shared or host topology, room name or session properties matchmaking in Unity."
timestamp: 2026-11-16
---

# Connection Manager

## ConnectionManager

The `ConnectionManager` addon is in charge to manage the connection launch and spawn the user representation.
It should be added on the same game object of the `Runner`. It no runner is found, it will be added on runtime.

The first setting to select is the topology used in the application: it can be Shared mode or Server/Host mode.

You can also select the room selection criterias :

- it can be a simple room name,
- or a list of session properties. Each session property is composed of a `Property Name` and `Value` pair.

The number of players allowed to connect when running in Server/Host mode can be limited thanks to the `Player Count` value.

Thanks to the `INetworkRunnerCallbacks`, the player's prefab is spawned when the user joined the session :

- by the local player in Shared mode,
- by the server in Server/Host mode.

In Server/Host mode, on disconnection, the server has to despawn the player's network object.

## Demo

To illustrate the usage, two demo scene can be found in `Assets\Photon\FusionAddons\ConnectionManager\Demo\Scenes\` folder :

- `RoomNameConnection` to show how to establish a connection with a room name,
- `SessionPropertiesConnection` to show how to establish a connection with session properties.

Simply look at the`ConnectionManager` component on the `Runner` game object.

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode
- host mode

## Changelog

- Version 2.1.4: NetworkPreferences refactoring
- Version 2.1.3: Add verifications in UpdateConnectionStatus demo script
- Version 2.1.2: Compatibility with Fusion 2.1
- Version 2.1.1: Add NetworkPreferences class to load network preferences from settings
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.4: Make sure the default scene mode is single, not additive
- Version 2.0.3: Fix for additive scenes
- Version 2.0.2:
  - Fix connectionManager callback subscription
  - Add automation capabilities
- Version 2.0.1: Register to Runner.AddCallbacks in Awake() (in case the component is disable)
- Version 2.0.0: Fusion 2.0 support
- Version 1.0.2: Namespace modification
- Version 1.0.1: Add namespace
- Version 1.0.0: First release
