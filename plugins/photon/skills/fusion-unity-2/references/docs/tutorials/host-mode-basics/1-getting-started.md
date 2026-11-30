---
title: 1 - Getting Started
url: https://doc.photonengine.com/fusion/v2/tutorials/host-mode-basics/1-getting-started
product: fusion
version: v2
language: en-us
description: "Start the Fusion 2 Host Mode tutorial: set up a Unity project, install the SDK, and build your first host-topology multiplayer game step by step."
timestamp: 2026-07-21
---

# 1 - Getting Started

## Overview

Fusion Host Mode Basics explains the initial steps required to start a Fusion project. A general understanding of Unity and C# is expected.

Fusion supports multiple network topologies.

- Server Mode: Dedicated server with public IP.
- Host Mode: One player is the host, all other players connect to them.
- Shared Mode: Cloud Room has `StateAuthority`.

[Read More about Topologies here](../../manual/network-topologies.md)

Which mode to choose is an important decision that you need to make early in development. The mode you choose will change the way you use Fusion and write multiplayer code on a fundamental level.

To decide which mode to use we recommend that you start with the [Quadrant](https://www.photonengine.com/slides/fusion#page-7) and pick the solution that best matches your game's genre.

This tutorial is for **Server and Host Mode**. For Shared Mode follow the [Fusion Shared Mode Basics](../shared-mode-basics/overview.md) tutorial instead.

## Step 0 - Create an Account

Before starting anything else, create an account with PhotonEngine [HERE](https://id.photonengine.com/account/signup).

## Step 1 - Download SDK

The latest SDK can be downloaded on the `Getting Started > SDK & Release Notes` page.
[Click here to navigate to the page](../../getting-started/sdk-download.md)

## Step 2 - Check Unity Requirements

Make sure your Unity version meets the minimum requirements for running Fusion. The up-to-date requirements can be found on the [SDK & Release Notes](../../getting-started/sdk-download.md#requirements) page.

At the time of writing, the minimum requirement is Unity **2021.3.18** or later, **2022.3.x**, or **2023.x**. If your version is older, please install a compatible Unity version from the Unity Hub.

![Install a compatible Unity Editor.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-install-unity-editor.png)

*Install a compatible Unity Editor.*

## Step 3 - Create an Empty Project

Create an empty project.

__N.B.:__ Fusion is a networking library and thus is agnostic to the Rendering Pipeline chosen; it works with all of them.

![Create an Empty Project.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-create-project.png)

*Create an Empty Project.*

## Step 4 - Importing the Fusion SDK

With steps 1 through 5 done, the project is now ready to import the Fusion SDK. The SDK is provided as a .unitypackage file and can be imported with the `Assets > Import Package > Custom Package` tool. Simply navigate to the location where the SDK was downloaded and trigger the import.

![Import the Fusion SDK.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-import-sdk.png)

*Import the Fusion SDK.*

## Step 5 - Create an App ID

Once the import is finished, the Fusion Hub wizard will pop up. The `Welcome` screen will ask for an App ID. Before filling it out, a fresh App ID needs to be created.

An App ID is the application identifier used to:

- Identify an application;
- Associate the application with the correct type of server plugin - in this case Fusion; and,
- connect players using the application.

To create a new App ID, login and navigate to the PhotonEngine dashboard or [Click Here](https://dashboard.photonengine.com/publiccloud).

__N.B.:__ a (free) registered account is necessary for this procedure.

First, click on `Create a New App`.

![Create an App ID.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-create-app-id.png)

*Create an App ID.*

Select `Fusion` in the `Select Photon SDK` drop-down.

![Select Fusion.](https://doc.photonengine.com/docs/img/fusion/v2/fusion-100/fusion-101-plugin-type.png)

*Select Fusion.*

Then select `Fusion 2` on the `Select SDK Version` dropdown that appeared, fill out the rest of the form and click on `Create`.

## Step 6 - Add an AppID

Copy the App Id shown on the dashboard.

![Copy the App Id.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-app.png)

*Copy the App Id.*

Insert in the `Fusion App ID` field found in the Fusion Hub Welcome tab.

![Copy the App Id.](https://doc.photonengine.com/docs/img/fusion/fusion-100/fusion-101-app-id.png)

*Copy the App Id.*

Congratulations! *The project is now ready for development.*

**Next [Host Mode Basics 2 - Setting up a scene](2-setting-up-a-scene.md)**
