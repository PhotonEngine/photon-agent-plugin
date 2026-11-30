---
title: Extended Rig Selection
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-extended-rig-selection
product: fusion
version: v2
language: en-us
description: "Extended Rig Selection addon selects the local rig at runtime in Unity XR apps: VR or desktop rigs chosen by UI, user preference or forced value."
timestamp: 2026-11-16
---

# Extended Rig Selection

## Extended Rig Selection

This module allows to specify and select the local rig that is enabled at runtime.
When the rig selection is done, the connexion handler is enabled : if it contains a `ConnectionManager`, and the selected rig as a custom rig, the `ConnectionManager.userPrefab` will be replaced by the specific NetworkRig.

### Rig Description

According to your use case and supported hardwars, you may need to use several kind of rigs in you application.
This module allows you to add these rigs to a list of `RigKindDescription`.

A rig has several parameters described into the `RigKindDescription` structure :
- a name,
- a list of game object that will be enabled if the rig is selected,
- a bool to set if a specific prefab must be used (only relevant if a connexion manager is present on the connexion handler)
- an optionnal specific network rig prefab,

### How rig is selected

There are several options regarding the rig selection :

- the user selects the rig at startup using UI buttons,
- the rig is automatically selected using the user's preference file,
- the rig is forced to a specific value between the `RigKindDescription`,

![Fusion Meeting Extended Rig Selection](https://doc.photonengine.com/docs/img/fusion/samples/industries/industries-addons/extendedrigselection-1.jpg)

*Fusion Meeting Extended Rig Selection*

Editor buttons let quickly define the selection mode and associated parameters. For example, it will write the user's preference file if a `Use Rig with preference Selection` button is pressed or set the `Forced Kind Name` field if the selection mode is set to `Forced Value`

Please note that if the `forceVROnAndroid` bool is set to true (default), the VR rig will be always used on Android, no matter the settings.

## Dependencies

- ConnexionManager addon

## Demo

A demo scene can be found in `Assets\Photon\FusionAddons\ExtendedRigSelection\Demo\Scenes\` folder.

Three differentes Rig can be selected using the `ExtendedRigSelection` editor's button :

- VR Rig associated with a cube,
- Desktop Rig associated with a sphere,
- no Rig with no associated object.

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode
- host mode

## Changelog

- Version 2.1.2:
  - Improve platform specific detection
  - Fix issue when deleted current preference
- Version 2.1.1: Fix demo scene
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.6:
  - Prefab root transform fix to comply to asset store requirements
- Version 2.0.5:
  - Update ExtendedRigSelection to set the user prefab when connection is managed by a IUserSpawner
- Version 2.0.4:
  - Allow to specify a different connection manager for each rig
  - Allow to spawn object for a specific rig
- Version 2.0.3:
  - Add the option to auto install a rig on some platforms (unless force selection is choosen)
  - Add PlatformSpecificMaterial
- Version 2.0.2: Fix to register objects with INetworkRunnerCallbacks interface on the runner (if the runner is disabled)
- Version 2.0.1: Add hardwareRig detection
- Version 2.0.0: Fusion 2.0 support
- Version 1.0.2: Namespace modification
- Version 1.0.1: Add demo scene + add namespace
- Version 1.0.0: First release
