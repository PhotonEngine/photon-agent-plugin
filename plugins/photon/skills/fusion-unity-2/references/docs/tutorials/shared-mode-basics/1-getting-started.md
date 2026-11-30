---
title: 1 - Getting Started
url: https://doc.photonengine.com/fusion/v2/tutorials/shared-mode-basics/1-getting-started
product: fusion
version: v2
language: en-us
description: "Start the Fusion 2 Shared Mode tutorial: create a Unity project, import the Fusion SDK, create an AppId and finish the setup for your first multiplayer scene."
timestamp: 2026-06-11
---

# 1 - Getting Started

> **Warning: Shared Only Documentation**
> 
> This is the full Version of the documentation. For a simplified Shared Mode only version of the documentation [go here](https://doc.photonengine.com/fusion/2-shared/fusion-shared-intro.md).

This tutorial is for **Shared Mode**. For Host and Server Mode follow the [Fusion Host Mode Basics](../host-mode-basics/overview.md) tutorial instead.

## SDK Download and Account

The latest SDK releases can be found on our [Fusion SDK & Download page](../../getting-started/sdk-download.md) in these docs. Check the "Requirements" section for the package and when you update later on, this is where you find the change list.

You must be logged in to a Photon Account to download the SDKs, so sign in when prompted or [register a new account here](https://id.photonengine.com/account/signup).

## Create Project and Import

Create a new, empty project as usual for Unity. In the Unity Hub, select a [suitable Editor version](../../getting-started/sdk-download.md#requirements) and a 3D template for this tutorial - any render pipeline will do.

__N.B.:__ Fusion is a networking library and agnostic to the Rendering Pipeline chosen; it works with all of them.

![Create an Empty Project.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-create-project.png)

*Create an Empty Project.*

Once the Editor loaded, the project is ready to import the .unitypackage file you downloaded (see above). You can drag and drop it into the "Project" panel or import it via the menu: `Assets > Import Package > Custom Package`.

![Import the Fusion SDK.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-import-sdk.png)

*Import the Fusion SDK.*

The import should be quick and error free.

## Create an AppId

Once the import is finished, the Fusion Hub panel opens and the `Welcome` page asks you to enter an AppId.

AppIds look like this `cab92e97-f9c5-4373-9199-c8ece033bb63` (invalid example) and are used to identify your project as "App". The AppId binds your builds with a fitting server side setup and splits your players from others.

For this tutorial, create a new App and AppId. [Open the Photon Dashboard](https://dashboard.photonengine.com/publiccloud) and click on `Create a New App`.

Pick `Fusion` in the `Select Photon SDK` drop-down. Pick `Fusion 2` in the `Select SDK Version` dropdown that became visible for the Fusion selection.

![Select Fusion 2.](https://doc.photonengine.com/docs/img/fusion/v2/fusion-100/fusion-101-plugin-type.png)

*Select Fusion 2.*

Fill out the rest of the form and create the app.

## Final Project Setup

To finish the setup for this tutorial, copy and paste your Fusion 2 AppId into the project.

![Copy the new AppId from the web Dashboard.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-app.png)

*Copy the new AppId from the web Dashboard.*

Switch to the Unity Editor and paste the AppId into the `Fusion App Id` field in the Fusion Hub Welcome tab.

![Paste the AppId into the Fusion Hub.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-app-id.png)

*Paste the AppId into the Fusion Hub.*

Congratulations! *The project is now ready for development.*

**Next: [Shared Mode Basics 2 - Scene and Player](2-scene-and-player.md)**
