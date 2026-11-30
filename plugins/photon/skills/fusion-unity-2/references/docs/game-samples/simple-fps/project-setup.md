---
title: Project Setup
url: https://doc.photonengine.com/fusion/v2/game-samples/simple-fps/project-setup
product: fusion
version: v2
language: en-us
description: "Set up the Fusion 2 Simple FPS sample in Unity: import the Asset Store package step by step, resolve Input System restarts, and assign your Fusion 2 AppId."
timestamp: 2026-08-11
---

# Project Setup

## Package Import

Please follow this step-by-step guide to resolve common problems during Unity Asset Store package import process.

1. Create a new Unity 3D project. We recommend using **Unity 6000.3.18f1**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-01.jpg)

2. Open **Package Manager** and import Simple FPS package.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-02.jpg)

3. In project settings overwrite warning, select **Import**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-03.jpg)

4. In package dependencies warning, select **Install/Upgrade**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-04.jpg)

5. The sample uses the new Input System package which requires Unity Editor to restart, select **Yes**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-05.jpg)

6. The Unity Editor automatically restarts. Unfortunately the import process doesn't continue, please **repeat steps 2, 3, 4**. This time you'll not need to restart the Unity Editor again.
7. On Import Unity Package (Step 1), select **Next**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-06.jpg)

8. On Import Unity Package (Step 2), select **Import**.

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-07.jpg)

9. The package will be imported into the project.
10. If the Photon Fusion Hub pops up, fill in the **Fusion 2 AppId** - more info in [Project Setup](#project-setup)

![](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/import-12.jpg)

11. Open **Scenes/Startup** or **Scenes/Deathmatch** scene and enter **Play** mode.

## Project Setup

To run the sample, the Fusion 2 AppId needs to be assigned in the `PhotonAppSettings` asset.

First, create a Fusion 2 AppId in the [Photon Engine Dashboard](https://dashboard.photonengine.com) and paste it into the `App Id Fusion` field in the `PhotonAppSettings` (reachable from the `Tools/Fusion/Realtime Settings` menu or directly modifying file `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset`).

![PhotonAppSettings](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/photon-app-settings.png)

*PhotonAppSettings*

To run the game, follow instructions in [Starting The Game](starting-the-game.md) section.
