---
title: "SDK & Download"
url: https://doc.photonengine.com/fusion/v2/getting-started/sdk-download
product: fusion
version: v2
language: en-us
description: Get the latest Photon Fusion 2 SDK (.unitypackage) - version requirements, Unity compatibility, changelog, and how to update an existing project.
timestamp: 2026-09-22
---

# SDK & Download

## Getting the Fusion SDK

- [**Download**](https://downloads.photonengine.com/download/latest/photon-fusion-sdk-2-1): Download the latest released stable package of Fusion SDK 2.1.
- [**Changelog**](release-notes/release-notes-2-1.md): Open the changelog section of the latest released stable package of Fusion SDK 2.1.


Projects should be upgraded to the **latest `2.0.x` SDK** before being upgraded to `2.1.x`.

## Fusion 2.1 SDK Downloads

<table><thead><th>Version</th><th>Release Date</th><th colspan="2">Download</th></thead><tbody><tr><td>2.1.4 Stable</td><td>Oct 26, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.1.4-stable-2500.unitypackage?pre=sp">Fusion SDK 2.1.4 Stable Build 2500</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-1#build-2500-oct-26-2026">Release Notes</a></td></tr><tr><td>2.1.3 Stable</td><td>Sep 17, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.1.3-stable-2390.unitypackage?pre=sp">Fusion SDK 2.1.3 Stable Build 2390</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-1#build-2390-sep-17-2026">Release Notes</a></td></tr><tr><td>2.1.2 Stable</td><td>Aug 13, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.1.2-stable-2279.unitypackage?pre=sp">Fusion SDK 2.1.2 Stable Build 2279</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-1#build-2279-aug-13-2026">Release Notes</a></td></tr></tbody></table>


### Voice for Fusion 2.1

Fusion 2.1 requires Realtime 5. (not compatible with Fusion 2.0)

<table><thead><th>Version</th><th>Download</th></thead><tbody><tr><td>2.65</td><td><a href="https://downloads.photonengine.com/download/voice/photon-voice-sdk_realtime5_v2.65.unitypackage?pre=sp">Unity Voice SDK Realtime5 2.65</a></td></tr></tbody></table>


### Release Notes

- [Fusion SDK 2.1 Release Notes](release-notes/release-notes-2-1.md)

## Fusion 2.0 SDK Downloads

<table><thead><th>Version</th><th>Release Date</th><th colspan="2">Download</th></thead><tbody><tr><td>2.0.13 Stable</td><td>Sep 16, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.0.13-stable-2379.unitypackage?pre=sp">Fusion SDK 2.0.13 Stable Build 2379</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-0#build-2379-sep-16-2026">Release Notes</a></td></tr><tr><td>2.0.12 Stable</td><td>Mar 19, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.0.12-stable-1861.unitypackage?pre=sp">Fusion SDK 2.0.12 Stable Build 1861</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-0#build-1861-mar-19-2026">Release Notes</a></td></tr><tr><td>2.0.11 Stable</td><td>Feb 09, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/photon-fusion-2.0.11-stable-1743.unitypackage?pre=sp">Fusion SDK 2.0.11 Stable Build 1743</a></td><td><a href="/fusion/v2/getting-started/release-notes/release-notes-2-0#build-1743-feb-09-2026">Release Notes</a></td></tr></tbody></table>


### Matching Downloads

Voice for Fusion 2.0 (not compatible with Fusion 2.1)

<table><thead><th>Version</th><th>Download</th></thead><tbody><tr><td>2.65</td><td><a href="https://downloads.photonengine.com/download/voice/photon-voice-sdk_v2.65.unitypackage?pre=sp">Unity Voice SDK 2.65</a></td></tr></tbody></table>


### Release Notes

- [Fusion SDK 2.0 Release Notes](release-notes/release-notes-2-0.md)

## Updating the SDK

1. Make sure the complete project is backed up (preferably through any Source Control System).
2. Delete the `*\Photon` folder.
3. Import the new SDK package.
4. Revert the changes to the following files:
   1. `*\Photon\Fusion\Resources\NetworkProjectConfig.fusion`;
   2. `*\Photon\Fusion\Resources\PhotonAppSettings.asset`.

## Requirements

- Fusion 2 AppId ([Photon Dashboard](https://dashboard.photonengine.com/publiccloud))
- Unity **2021.3.45**, **2022.3.45**, **6.0.x**, **6.3.x**
- Asset Serialization **MUST** be set to text (`Project Settings > Editor > Asset Serialization`, `Mode = Force Text`)

## Supported Platforms

- Microsoft Windows 10, Windows 11
- MacOS X, iOS, VisionOS
- PS4, PS5
- Xbox ONE, Xbox Series X & S
- Nintendo Switch, Nintendo Switch 2
- Android
- WebGL
