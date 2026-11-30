---
title: Getting Started
url: https://doc.photonengine.com/fusion/v2/game-samples/fusion-starter/getting-started
product: fusion
version: v2
language: en-us
description: Set up the Fusion Starter sample for Fusion 2, enter the AppId, run the Third Person Character, Platformer and Shooter scenes in Unity and test multiplayer.
---

# Getting Started

## Project Setup

Each download is a complete Unity project.

1. Unzip the downloaded package and open the project folder with Unity `6000.3.18f1`.
2. Create a Fusion 2 AppId following [Creating a Fusion 2 AppId](../../getting-started/appid-instructions.md).
3. Open `Tools > Fusion > Realtime Settings` and paste the AppId into the `App Id Fusion` field of the selected `PhotonAppSettings` asset.

> **Info**
> 
> The Shared Authority project ships the [Simple KCC](../../addons/simple-kcc.md) addon in `Assets/Photon/FusionAddons/SimpleKCC`.
> The Client Host project installs the addon as a Unity package from the Photon UPM Git repository, see `Packages/manifest.json`.
> The Unity Package Manager needs a Git client on the machine to download the package when the project opens for the first time.


## Running in Editor

All examples start from the main menu scene, each example scene also runs on its own.

1. Open the scene `Assets/00_MainMenu/00_MainMenu.unity` and enter Play Mode.
2. Select `THIRD PERSON CHARACTER`, `PLATFORMER` or `SHOOTER`.
3. The game menu opens with a generated nickname and an empty `Room Name` field, change the nickname and enter a room name to play with others.
4. Press `Start Game`, the menu closes when the session runs.
5. Press `Esc` or `Enter` during play to open the game menu again, it offers `Disconnect` and `Back to Menu`.

To open an example directly, open `Assets/01_ThirdPersonCharacter/01_ThirdPersonCharacter.unity`, `Assets/02_Platformer/02_Platformer.unity` or `Assets/03_Shooter/03_Shooter.unity` and enter Play Mode, the game menu appears right away.
An empty room name joins a random session of the same example or creates a new one.
For a quick offline test in the editor enable `Force Single Player` on the `UIGameMenu` object of the scene, the game then starts without a connection.

![Main menu](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/main-menu.jpg)

*Main menu*

![Game menu](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/game-menu.jpg)

*Game menu*

## Controls

**Keyboard and Mouse**

- `W`, `A`, `S`, `D` or the arrow keys - Move
- `Mouse` - Look around
- `Space` - Jump
- `Left Shift` - Sprint, Third Person Character and Platformer only
- `Left Mouse Button` - Fire, Shooter only
- `Esc` or `Enter` - Open or close the game menu

**Gamepad**

- `Left Stick` - Move
- `Right Stick` - Look around
- `South Button` - Jump
- `Left Stick Press` - Sprint, Third Person Character and Platformer only
- `West Button` - Fire, Shooter only

**Touch**

The on-screen controls appear on mobile platforms while the game menu is closed.

- `Left half of the screen` - Drag the stick to move
- `Right half of the screen` - Drag to look around
- `Jump` button - Jump
- `Double tap` on the right half of the screen - Jump
- `Fire` button - Fire, Shooter only
- `Menu` button in the top left corner - Open or close the game menu

![On-screen controls](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/touch-controls.jpg)

*On-screen controls*

## Building and Testing Multiplayer

The build settings of the project list the four scenes in this order: `00_MainMenu`, `01_ThirdPersonCharacter`, `02_Platformer` and `03_Shooter`.
Keep the order, `UIMainMenu` loads the examples by build index and `UIGameMenu` hands the active scene to the `NetworkRunner` by build index.

To test multiplayer, run a build next to the Unity Editor, start several builds on one machine or install the build on several devices.
Enter the same room name on every client and press `Start Game`.
Clients are only matched together when they use the same AppId, AppVersion and region and when they start the same example.

In the Shared Authority project `UIGameMenu` starts the `NetworkRunner` with `GameMode.Shared`, every client joins the session and controls its own player.

In the Client Host project `UIGameMenu` starts the `NetworkRunner` with `GameMode.AutoHostOrClient`, the first client of a session becomes the host and later clients connect to it.


### Multiplayer Play Mode

Each project includes the [Multiplayer Play Mode](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@2.0/manual/index.html) package, it runs up to three Virtual Players next to the main Editor without a build.

1. Open `Window > Multiplayer > Multiplayer Play Mode` and activate one or more Virtual Players, each one opens in its own window.
2. Enter Play Mode in the main Editor, the Virtual Players enter Play Mode with it.
3. Pick an example and press `Start Game` in the main Editor, the Virtual Players join the same session as clients.

After the main Editor connects, `UIGameMenu` sends the session name and the build index of the example scene to the Virtual Players with a Fusion Multiplayer Play Mode command (`MppmJoinCommand`).
Virtual Players that are still in the main menu or in another example load the example scene first.
Virtual Players that are already connected stay in their session.
The room name can stay empty, the command carries the name of the session the main Editor joined or created.

> **Info**
> 
> If a Virtual Player cannot connect, try to close the Unity Editor, delete the `Library/VP` folder in the project and try again.
