---
title: Metaverse Hub
url: https://doc.photonengine.com/fusion/v2/industries-samples/metaverse/fusion-metaverse-hub
product: fusion
version: v2
language: en-us
description: "Multiplayer landing space of the Fusion Metaverse sample: portals teleport players to the Art Gallery, PicaZoo and Music spaces, with proximity voice chat."
timestamp: 2026-07-21
---

# Metaverse Hub

### Overview

The **Hub** scene is the multiplayer landing space.
The main purpose is to provide access to the others spaces (Art Gallery, PicaZoo, Music).
To do so, the scene contains portals that allow players to teleport to other spaces.
In the same was, the other scenes has a portal to come back to this hub.

Also, players can talk to each other if they are close to each other.

![Fusion Metaverse Hub](https://doc.photonengine.com/docs/img/fusion/samples/industries/metaverse/hub.jpg)

*Fusion Metaverse Hub*

### Portals

![Fusion Metaverse Portal](https://doc.photonengine.com/docs/img/fusion/samples/industries/metaverse/portal.jpg)

*Fusion Metaverse Portal*

#### SpaceLoader activation

A `SpaceLoader` component is located on each portal.
During the `Awake()`, it updates the portal text fields using the `SpaceDescription` scriptable object parameter.
When a player enter on the portal platform, it start the "Exit" process to load the new scene.

```csharp
private void OnTriggerEnter(Collider other)
{
    if (other.GetComponentInParent<HardwareHand>())
    {
        exitingTriggerCollider = other;
        StartExiting();
    }
}
```

The `StartExiting()` method includes a protection agains unexpected scene loading.
Then it calls the actual scene switching with `SwitchScene()`.
