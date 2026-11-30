---
title: Dedicated Server Sample
url: https://doc.photonengine.com/fusion/v2/technical-samples/dedicated-server/fusion-dedicated-server
product: fusion
version: v2
language: en-us
description: "Fusion 2 dedicated server sample: run a headless Unity build in Server Mode, pass session, region, lobby and port arguments, and join from a client menu."
timestamp: 2026-06-25
---

# Dedicated Server Sample

## Overview

The **Fusion Dedicated Server Sample** shows how a Fusion project can be built around the concept of a `Dedicated Game Server`, so it is possible to build a headless instance of game that will act as the Game Server.

A `Dedicated Server` is nothing more than a Fusion peer started in `Server Mode`, meaning there is *not* a local `Player` and it will act as the `State Authortity` over the complete `Game State`.
The sample shows to detect if the instance is running in headless mode, so it can be started in `Server Mode` automatically, along with a simple Menu to either start as Client and join a random `Game Session` or join a `Lobby` and select a particular `Session` to join.

For details related to the API itself read the [Fusion Matchmaking API](../../manual/connection-and-matchmaking/matchmaking.md#setup-dedicated-server-game-mode).

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/dedicated-server/001_client_menu.png)

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/dedicated-server/002_client_lobby_list.png)

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/dedicated-server/003_game_play.png)

## Before You Start

To run the sample, first create a Fusion AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/) and paste it into the `App Id Fusion` field in the Real Time Settings (reachable from the Fusion menu).

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.6</td><td>Jul 10, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-dedicatedserver-2.0.6.zip?pre=sp">Fusion Dedicated Server 2.0.6</a></td></tr></tbody></table>


## Prefabs

* `Server_NetworkRunner.prefab`: `NetworkRunner` prefab used by the Server. It contains scripts to manage the complete game, the main one being `GameManager` described below.
* `Server_Manager.prefab`: it will check if the current instance of the game is running in *Headless Mode* and spawn the `Server_NetworkRunner.prefab`, also capturing the necessary arguments to customize the Fusion Server.
* `Client_NetworkRunner.prefab`: `NetworkRunner` prefab used by the Client. It is also responsible for capturing Input from the player.
* `Client_Manager.prefab`: create a simple GUI to let a Client join a specific or a random Session, or to join a Lobby and check the available Sessions. Make use of the `Client_NetworkRunner.prefab`.
* `Player.prefab`: a simple Player that will be spawned by the Server when a Client joins the game.

## Scenes

* `0.Launch`: the launch scene holds a `Server_Manager.prefab` instance and will either be used as the starting point for the Server to load the `Game` Scene when running in *Headless Mode* or will just load the `Menu` Scene in a normal scenario.
* `1.Menu`: this scene is used only by Client instances and it shows the simple menu build by the `Client_Manager.prefab`.
* `2.Game`: a basic game scene where players will be spawned and can move around.

## Scripts

* `SceneDefs`: holds the scene list by index, as it makes it easier to reference.
* `CommandLineUtils`: set of methods to check if the instance is running in *Headless Mode* (command line contains `-batchmode -nographics`) and to get the values from arguments passed by via the command line.
* `ServerManager`: make use of `CommandLineUtils` to choose between starting the `Game Server` or load the `Menu` scene. If starting a Server, will try to load the following arguments:
  * `-session`: custom Session Name to be used by the Server.
  * `-region`: custom Region to where the Server must connect to. List of [Supported Regions](../../manual/connection-and-matchmaking/regions.md).
  * `-lobby`: custom Lobby where the Session will be created.
  * `-port`: custom Port which the Server will try to bind to when starting.
  * `-P`: set of custom properties.
* `GameManager`: runs only on the Server and will basically spawn/despawn Players when joining/leaving.
* `ServerEventsInfo`: it will log the most common events from Fusion on the Server side.
* `ClientManager`: controls the Client Menu and make use of the `Client_NetworkRunner.prefab` to connect to the Game Server.
* `PlayerController`: simple controller that will read the Inputs from the Client and move the `Player NetworkObject`.
* `InGameMenu`: it will display the *Shutdown* button when running as a Client in the `Game` scene.

## How to Run

In order to run the Sample, make sure all three Scenes are in the right order in the `Scene in Build` (Launch, Menu, Game).
This will make sure the application can check of the command line arguments and start either the server or client.
How to start each mode is described below.

### Dedicated Server Mode

In this mode, a `Game Server` will be started using the default settings or any custom arguments passed when starting. Considering that the server is meant to be executed without any displays or visuals, there are a few mandatory arguments and some optional ones.

The `Game Server` can be build using two main build targets:

- `Standalone Build`: this is usual build target used to build executables for the main platforms (Windows, Linux, macOS). There are few downsides in this case: (i) the build will contain all game assets and (ii) once executed, it will run in the background (forcing it to close require killing the process);
- `Dedicated Server Build`: this build target can be found only in Unity 2021.2+ and was designed specifically for this purpose, removing unnecessary files and has a better integration with the terminal. More info about this build target can be found [here](https://forum.unity.com/threads/unity-2021-2-dedicated-server-target-and-stripping-optimizations-now-live-please-share-feedback.1143734/).

> **Info**
> 
> If you change the *Build Target Platform* (from Standalone to Dedicated Server, for example), make sure the *FUSION_WEAVER* symbols is defined in the *Scripting Define Symbols* for that specific target. Otherwise, Fusion will not be able to *weave* your project.

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/dedicated-server/004_standalone_build.png)

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/dedicated-server/005_dedicated_server_build.png)

Starting from the folder where the build is located, opening a terminal console and typing the following:

```
.\FusionDedicatedServerSample.exe -batchmode -nographics -logFile output.log
```

That is enough to run the `Game Server`, creating a new `Game Session` and publishing in the *Best Region* based on the location of the hosting machine using all default settings.
Let's break down the arguments:

- `-batchmode -nographics` (**mandatory**): this will execute the Unity instance in *Headless Mode*. That is what triggers the start of the `Game Server`.
- `-logFile output.log` (optional): this will create a file named `output.log` in the same folder with all logs from the server.

The arguments above are all Unity related and more info about them can be found [here](https://docs.unity3d.com/Manual/PlayerCommandLineArguments.html).
As described earlier, the `Game Server` can parse extra arguments, described below with some example values:

```
.\FusionDedicatedServerSample.exe -batchmode -nographics -logFile output.log -session my-custom-session -region us -lobby my-custom-lobby -port 30001 -Pmap city -Ptype free-for-all
```

With the call above, the `Game Server` will:

- `-session <custom session name>` (optional): start a `Game Session` with name *my-custom-session*. Default is a random *GUID*;
- `-region <region ID>` (optional): connect to Region *US*. Default is *Best Region*;
- `-lobby <custom lobby name>` (optional): publish the `Game Session` on the `Lobby` named *my-custom-lobby*. Default is *ClientServer* Lobby;
- `-port <custom port number>` (optional): bind to port *30001*. Default is `27015`;
- `-P<property name> <value>` (optional): and setup the custom properties *map = city* and *type = free-for-all*. Default is an empty list.

None of the above arguments are mandatory and can be used alone or mixing any particular sub-set of them.
Once started, the `Game Server` will wait for clients to join, and will automatically shutdown and close when all clients disconnect from the session.

See the [Matchmaking API](../../manual/connection-and-matchmaking/matchmaking.md) documentation for more details on configuring the Dedicated Server EndPoints.

### Client Mode

Just starting the application normally, the usual double-click, will open the game window with some options for the Client side of the game.
From there, it is possible to:

1. Join a specific game by filling the `Session Name` field or keeping it empty and joining a random game.
2. Join the default `ClientServer` Lobby or a custom one specified via the `Custom Lobby` field.
   * If joined a Lobby, the list of available `Game Sessions` from that particular lobby will be presented, with the option to join a game by clicking at `Join` button.
   * It is also possible to shutdown the `NetworkRunner` from the Lobby via the `Shutdown` button and start again.

Once connected to the `Game Server`, each client will receive one player that can be controlled using the usual *WASD* to move around the level.
A client can disconnect itself from the Server by clicking at the `Shutdown` button, will also load the `Menu` scene again.
