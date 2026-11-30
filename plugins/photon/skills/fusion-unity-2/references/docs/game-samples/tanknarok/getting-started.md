---
title: Getting Started
url: https://doc.photonengine.com/fusion/v2/game-samples/tanknarok/getting-started
product: fusion
version: v2
language: en-us
description: Keyboard and Mouse Touch Controls (Mobile) Players join a session and spawn as tanks in the lobby area where they can move around freely while waiting
timestamp: 2026-08-04
---

# Getting Started

## Requirements

* Unity: 6000.3 or later
* A [Fusion 2 AppId](https://doc.photonengine.com/fusion/current/getting-started/appid-instructions) created in the [Photon Engine Dashboard](https://dashboard.photonengine.com).

## Downloads

### Host Mode

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.1</td><td>Jul 01, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-tanknarok-client-host-2.1.1.zip?pre=sp">Tanknarok - Host 2.1.1</a></td></tr></tbody></table>


### Shared Mode

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.1</td><td>Jul 01, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-tanknarok-shared-authority-2.1.1.zip?pre=sp">Tanknarok - Shared 2.1.1</a></td></tr></tbody></table>


## Running in Editor

1. Unzip the downloaded package and open it in Unity 6000.3 or later.
2. Fill in the Fusion 2 AppId via `Tools > Fusion > Realtime Settings` and paste the AppId into the `App Id Fusion` field. Make sure to create a **Fusion 2** AppId, not a Realtime Id.
3. Open the `MainScene` scene found at `Assets/Scenes/MainScene`.
4. Enter Play Mode. The game will start on the main menu.

5. Join a game using the buttons on the Main Menu.
   a. In **Host Mode**, choose **Host a Game** to create a new session, or **Join a Game** to connect to an existing one.
   b. In **Shared Mode**, choose **Join a Game**. If no session was found, a new one will be automatically created.


6. Choose a region (or select **Best** for lowest ping) and enter a room name (optional).

![Main menu with game mode selection.](https://doc.photonengine.com/docs/img/fusion/samples/fusion-tanknarok-new/tanknarok-intro.png)

*Main menu with game mode selection.*

![Region selection screen.](https://doc.photonengine.com/docs/img/fusion/samples/fusion-tanknarok-new/tanknarok-region.png)

*Region selection screen.*

## Gameplay Controls

**Keyboard and Mouse**

- `WASD` - Tank movement
- **Mouse** - Aim turret
- `Left Mouse Button` - Fire primary weapon
- `Right Mouse Button` - Fire secondary weapon
- `R` - Toggle ready (in lobby)
- `Esc` - Disconnect prompt

**Touch Controls (Mobile)**

- **Left side of screen** - Drag to move
- **Right side of screen** - Drag to aim
- **Release right touch** - Fire primary weapon
- **Tap left side without dragging** - Fire secondary weapon

## Gameplay

Players join a session and spawn as tanks in the lobby area where they can move around freely while waiting for others.

![Waiting for players to get ready.](https://doc.photonengine.com/docs/img/fusion/samples/tanknarok/tanknarok-readyup.jpg)

*Waiting for players to get ready.*

Once all connected players toggle **Ready**, the game transitions to a randomly selected level with a countdown before combat begins. During rounds, players can collect powerups that grant new weapons or restore health. Levels contain environmental hazards such as rotating turrets with laser beams and destructible objects.

Each player has 3 lives per round, and the last tank standing scores a point. The first player to reach 3 points wins the match and the game returns to the lobby.
