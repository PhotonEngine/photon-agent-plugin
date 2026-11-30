---
title: Getting Started
url: https://doc.photonengine.com/fusion/v2/game-samples/fusion-animal-coop/getting-started
product: fusion
version: v2
language: en-us
description: To play with multiple clients, you can create a build for PC and run multiple instances on the same machine. Make sure the same Session Name and Regio
timestamp: 2026-04-14
---

# Getting Started

## Requirements

* Unity: 2022.3.34f1
* A [Fusion 2 AppId](https://doc.photonengine.com/fusion/current/getting-started/appid-instructions) created in the [Photon Engine Dashboard](https://dashboard.photonengine.com).

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.5</td><td>Mar 04, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-animal-coop-2.0.5.zip?pre=sp">Fusion Animal Coop 2.0.5</a></td></tr></tbody></table>


## Running in Editor

- Set your AppID to the `Photon App Settings` asset found at `Assets/Photon/Fusion/Resources/`.
  - By default, the `Fixed Region` is set to `eu`. To use the best region, clear this value, or refer to the [Regions](https://doc.photonengine.com/fusion/current/manual/connection-and-matchmaking/regions) documentation to pick a different one.
- Open the 'Preloader' scene found at `Assets/Scenes/Preloader.unity`.
- Click `PLAY` on the initial splash screen.

![](https://doc.photonengine.com/docs/img/fusion/samples/fusion-animal-coop/title-screen.png)

- Define a Session Name and click `CONFIRM`. If left blank, a session name containing the word `Meadow` will be generated.

![](https://doc.photonengine.com/docs/img/fusion/samples/fusion-animal-coop/session-info.png)

- You'll begin with a screen where you can assign a nickname and customize your avatar.

![](https://doc.photonengine.com/docs/img/fusion/samples/fusion-animal-coop/char-info.png)

- Once confirmed, your avatar will be spawned and you can begin interacting with the game world.

![](https://doc.photonengine.com/docs/img/fusion/samples/fusion-animal-coop/island.png)

## Gameplay Controls

- Keyboard
  - Use `WASD` for movement
  - Open your inventory by pressing `Q`
  - Open your equipment by pressing and holding `Tab` and then left-click the equipment to switch
  - Press `E` to interact with characters or use your currently equipped item.
- Controller
  - Use the Left Stick (`L Stick`) for movement
  - Use the `North` button for Inventory
  - Open your equipment by pressing and holding the `L1`', the left bumper
  - Press the `West` button to interact with characters or use your currently equipped item.

![Fusion Animal Coop's Controls](https://doc.photonengine.com/docs/img/fusion/samples/fusion-animal-coop/controls.png)

*Fusion Animal Coop's Controls*

## Making Online With Multiple Clients

To play with multiple clients, you can create a build for PC and run multiple instances on the same machine. Make sure the same `Session Name` and `Region` are used to connect to other clients.
