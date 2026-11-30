---
title: Create A Photon Fusion AppId
url: https://doc.photonengine.com/fusion/v2/getting-started/appid-instructions
product: fusion
version: v2
language: en-us
description: "Get a Photon Fusion App ID in minutes: sign in to the Photon dashboard, create a new Fusion app, and copy the App ID into your Unity project to connect."
timestamp: 2026-07-21
---

# Create A Photon Fusion AppId

Go to the [Photon Engine Dashboard](https://dashboard.photonengine.com/) and log in or create an account.

On the dashboard select `YOUR > APPS > Development` and press `CREATE A NEW APP`.

![](https://doc.photonengine.com/docs/img/fusion/reference/dashboard.png)

* Select **Fusion** as Photon SDK
* Select **Fusion 2** as SDK Version
* Give the Application a name
* Press `CREATE`

![](https://doc.photonengine.com/docs/img/fusion/reference/dashboard-create-new-appid_v2.png)

Copy the AppId from the newly created Fusion app.

![](https://doc.photonengine.com/docs/img/fusion/reference/dashboard-appid.png)

In the Unity Editor paste the AppId into the Fusion Hub text field or into the `PhotonAppSettings.asset` directly.

A) Paste into the Fusion Hub field

![](https://doc.photonengine.com/docs/img/fusion/reference/hub-appid.png)

B) Select the `PhotonAppSettings` asset and paste as `AppSettings > App Id Fusion`

![](https://doc.photonengine.com/docs/img/fusion/reference/fusion-menu-photonserversettings.png)

![](https://doc.photonengine.com/docs/img/fusion/reference/fusion-photonserversettings.png)
