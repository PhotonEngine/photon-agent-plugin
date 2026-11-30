---
title: Fusion Forecast Physics 2D
url: https://doc.photonengine.com/fusion/v2/technical-samples/fusion-forecast-physics-2d
product: fusion
version: v2
language: en-us
description: Fusion Forecast Physics 2D is a Fusion 2.1 Shared Mode sample with three mini games, Dropshot, Trajectory and Connect N, showcasing Forecast Physics in Unity.
timestamp: 2026-05-14
---

# Fusion Forecast Physics 2D

![Fusion Forecast Physics 2D](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/Banner.jpg)

## Overview

**Fusion Forecast Physics 2D** is an introductory sample, showcasing the use of Fusion 2.1's Forecast Physics system in a collection of three different games.

![Main Menu Scene](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/ConnectNConnecting.png)

This project consists of three small examples:

- [Dropshot](#dropshot): a Peggle-like game in which players can drop a projectile, earning points for whomever touches a block first.
- [Trajectory](#trajectory): an Angry-Birds-like game in which players launch a projectile at a tower; whoever touches the block last before knocking it off screen will earn points.
- [Connect N](#connect-n): A match-three game in which players try to connect matching blocks that are all controlled by 2D physics.

*Fusion Forecast Physics 2D* uses Shared Mode topology, so it can be directly tested in your browser:

[Fusion Forecast Physics 2D](https://itch.io/embed-upload/15444892?color=333333)

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.1</td><td>Jul 06, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-forecast-physics-2d-2.1.1.zip?pre=sp">Fusion Forecast Physics 2D 2.1.1</a></td></tr></tbody></table>


## Preparation Guide

It is recommended to have a basic understanding of Fusion and to have completed the [Intro Tutorial](../tutorials/shared-mode-basics/overview.md) as well as the information regarding [Fusion 2.1's Forecast Physics](https://doc.photonengine.com/fusion/v2/manual/physics#forecast) diving into this sample.

**Requirements:**

- Unity 6.3
- Fusion 2.1
- Fusion AppId: To run the sample, first create a Fusion AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/) and paste it into the `App Id Fusion` field in Realtime Settings (reachable from *Tools/Fusion/Realtime Settings* menu). Continue with instructions in [Starting The Game](#starting-the-game) section.

## Project Organization

Project is structured as a set of three small independent examples.

<table class="table">
    <tr>
        <td>/00_MainMenu</td>
        <td>Main menu scene</td>
    </tr>
    <tr>
        <td>/01_Dropshot</td>
        <td>Peggle-like example</td>
    </tr>
    <tr>
        <td>/02_Trajectory</td>
        <td>Angry-Birds-like example</td>
    </tr>
    <tr>
        <td>/03_ConnectN</td>
        <td>Connect three example</td>
    </tr>
    <tr>
        <td>/3rdParty</td>
        <td>Location of assets provided by third parties such as Kenney and Happy Soul Music</td>
    </tr>
    <tr>
        <td>/Common</td>
        <td>Prefabs, scripts and graphical assets shared between examples</td>
    </tr>
</table>


## Starting The Game

Each example within **Fusion Forecast Physics 2D** is accessible via its own scene file, which can be opened and played directly. Alternatively, all examples can be launched from the **MainMenu** scene located at `/00_MainMenu/00_MainMenu`.

![Main Menu Scene](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/MainMenu.png)

Upon starting the game, a simple menu will appear where players can enter a nickname or a session name, also known as a room name. A panel explaining how to play will also be visible. Clicking the *Start Game* button will initiate a new game session, or connect the player to an already existing game. All games involve clicking-and-dragging.

![Game Menu](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/TrajectoryMenu.png)

## 1 - Dropshot

![Dropshot](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/Dropshot.png)

In **Dropshot** players drop projectiles by clicking and dragging within the designated launch zone. When the projectile collides with one of the blocks, said block will change color and despawn after a few seconds. When all of the blocks have despawned, a new level will be spawned. There are three levels total that cycle.

### Where to go next

Try making your own level by setting up a set of `DropshotBlock` prefabs as children of a new `NetworkObject` with a `LevelBehaviour` component. Then, within `01_DropshotScene`, add the prefab to the `Levels` array of the `LevelManager` Component on the `PlayerManager` GameObject. Try experimenting with different physics component such as `HingeJoints` or rotating objects such as the one in `DropshotLevel (1)`.

## 2 - Trajectory

![Trajectory](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/Trajectory.png)

In **`Trajectory`** players launch projectiles at a stack of blocks, trying to knock them all off screen. The last player to collide with a block will earn a point once it is knocked off screen. Once all the blocks are knocked off screen, the next level will spawn. Like Dropshot, there are three levels total.

### Where to go next

Similar to Dropshot, try creating a new level. Make sure that any `TrajectoryBlock` prefabs are not kinematic so they can be knocked off the stage properly. Try different shapes and even masses too. You can also try adjusting the camera and having a larger playing field to create bigger, more complex levels.

Both Dropshot and Trajectory also utilize the `LaunchingPlayer` `NetworkBehaviour` that handles the spawning and launching of a player's projectiles. Try adjusting `Min Launch Velocity` and `Max Launch Velocity` range launch projectiles farther when creating larger, more complex levels.

## 3 - Connect N

![Connect N](https://doc.photonengine.com/docs/img/fusion/v2/samples/forecast-2d/ConnectN.png)

The **Connect N** sample is different from the previous two examples; this example is a match-three puzzle game where blocks descend from above. Players then click-and-drag, trying to connect pieces that are nearby one another. Once a connection of three or more is made, the player can release and the connected pieces will despawn. The game goes on endlessly until the screen is almost filled, in which the borders will turn red and a 10 second countdown will begin. After this timer finishes, all of the blocks will fall off screen, despawn, and a new game will begin.

### Where to go next

Try experimenting with different shaped items in the game to see how the game works. You can also adjust `Square Connection Tolerance` on the `ConnectionPlayer` prefab; a greater value will allow connects of a greater distance. For performance reasons, the distance is squared, so 2 in-games units would have a value of 4.

## 3rd Party Assets

The *Fusion Forecast Physics 2D* sample is built around several third party assets:

- [Shape Characters](https://kenney.nl/assets/shape-characters) & [Space Shooter Redux](https://kenney.nl/assets/space-shooter-redux) by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Retro Game Weapons SFX](https://happysoulmusic.com/retro-game-weapons-sound-effects/) by [Happy Soul Music](https://happysoulmusic.com/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
