---
title: Overview
url: https://doc.photonengine.com/fusion/v2/technical-samples/fusion-essentials-sample/overview
product: fusion
version: v2
language: en-us
description: "Fusion Essentials technical sample: self-contained shared mode examples of core Fusion 2 features, the base project for video tutorials, download and setup."
timestamp: 2026-07-20
---

# Overview

The **Fusion Essentials** technical sample showcases many of the entry-level capabilities of Fusion.
It is split into multiple folders, each containing a self-contained example of a specific feature or set of features that are core to Fusion. The projects can be explored individually and have no dependencies on one another.

The main purposes of this sample are to:

- Help developers understand the fundamentals described in the Manual.
- Serve as a reference project for video tutorials that use this sample as their foundation.

> **Info: Preview**
> 
> This is an ongoing sample in which more objects will be added alongside with new video tutorials for Fusion.

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.1</td><td>Jul 02, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-essentials-2.1.1.zip?pre=sp">Fusion Essentials 2.1.1</a></td></tr></tbody></table>


## Requirements

- Unity 6000.3 or higher.
- Fusion 2 AppId created in the [Photon Engine Dashboard](https://dashboard.photonengine.com).

## Supported Platforms

The <b>Fusion Essentials Sample</b> is built for PC.

## Project Setup

### Creating a Photon Fusion AppId

1. Go to the [Photon Engine Dashboard](https://dashboard.photonengine.com/) and log in or create an account.
2. On the dashboard open `Applications > Public Cloud` and select a Fusion 2 app or create a new app selecting Fusion 2 as Photon SDK.

![Fusion Hub](https://doc.photonengine.com/docs/img/fusion/reference/fusion2-dashboard-menu.png)

*Fusion Hub*

3. Copy and paste the Fusion 2 AppId into the `App Id Fusion` field of the `PhotonAppSettings` asset in the Unity project:
   - A) Use the Fusion Hub

![Fusion Hub](https://doc.photonengine.com/docs/img/fusion/reference/fusion2-hub-appid.png)

*Fusion Hub*

    - B) Or find the asset directly using `Tools > Fusion > Realtime Settings`

![Fusion App Settings Menu](https://doc.photonengine.com/docs/img/fusion/reference/fusion2-realtime-settings-menu.png)

*Fusion App Settings Menu*

![FusionAppSettings Asset](https://doc.photonengine.com/docs/img/fusion/reference/fusion2-appsettings-asset.png)

*FusionAppSettings Asset*


## Video Tutorials

[Photon Fusion 2 Tutorial – Sync Idle, Run & Attack Animations](https://www.youtube.com/embed/dWRQ4Fp7VtU)

[Photon Fusion 2 RPCs Explained: Send Events Between Players](https://www.youtube.com/embed/vH-5eXI-zM8)
