---
title: Getting Started
url: https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/getting-started
product: fusion-godot
version: v3-shared-authority
language: en-us
description: "Get the Fusion Starter sample running in Godot 4 in minutes: set your App Id, launch three networked mini-games, and test multiplayer with editor run instances."
timestamp: 2026-07-21
---

# Getting Started

## Requirements

* Godot 4.6 or later
* Fusion 3 AppId, which can be created in the [Photon Engine Dashboard](https://dashboard.photonengine.com/).

Before diving into this sample, we recommend having a basic understanding of Fusion in Godot.
See the [Quick Start Guide](https://doc.photonengine.com/fusion-godot/v3-shared-authority/getting-started/quick-start-guide) for an introduction.

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>3.0.0</td><td>Jul 22, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion-godot/photon-fusion-godot-starter_3.0.0.zip?pre=sp">Fusion Godot Starter</a></td></tr></tbody></table>


## Running in Godot

To run the sample, first set your Fusion *App Id* in *Project > Project Settings > Fusion > Connection > App Id*.

> **Info**
> 
> External GDExtension settings such as the Fusion section will only show up if you use the search field or enable "Advanced Settings" in the Project Settings window.

Each example within **Fusion Starter** is accessible via its own scene file, which can be opened and played directly (shortcut `F6`). Alternatively, all examples can be launched from the **menu.tscn** scene located in the project root.

![Main Menu Scene](https://doc.photonengine.com/docs/img/fusion-godot/v3/game-samples/fusion-starter/MainMenu.jpg)

Upon starting the game, a connection menu appears where players can enter a nickname and a room name. Clicking the *Connect* button will initiate a new game session, or connect the player to an already existing game in that room.

![Connection Menu](https://doc.photonengine.com/docs/img/fusion-godot/v3/game-samples/fusion-starter/ThirdPersonCharacterMenu.jpg)

Press the `Esc` key during gameplay to reopen the connection menu. Use the *Back to Menu* button to return to the main menu scene.

## Gameplay Controls

- Use the `W`, `S`, `A`, `D` keys for movement.
- Use the `Space` key for jump.
- Use the mouse for looking around.
- Use `Left mouse button` for weapon fire *(only in the Shooter example)*
- Press the `Esc` key to toggle the connection menu during play.

<!-- The sample also supports gamepad input. -->


## Making a Build and Testing

The sample can be built for all supported platforms: Windows, Mac, Linux, iOS, Android and web.

For quick multiplayer testing without creating a build, use Godot's [Multiple Run Instances](https://docs.godotengine.org/en/latest/tutorials/scripting/debug/overview_of_debugging_tools.html#customize-run-instances) feature to launch several game instances directly from the editor.
