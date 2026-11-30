---
title: Projectiles
url: https://doc.photonengine.com/fusion/v2/technical-samples/projectiles-advanced/projectiles
product: fusion
version: v2
language: en-us
description: "Main projectile scripts (HitscanProjectile and KinematicProjectile) have two usages: 💡Note: Projectile is not a NetworkBehaviour and is not associate"
timestamp: 2026-06-11
---

# Projectiles

Main projectile scripts (`HitscanProjectile` and `KinematicProjectile`) have two usages:

1) Implement `GetFireData` and `OnFixedUpdate` methods which are used to **generate and manipulate projectile data** (`HitscanData` or `KinematicData`). These methods are called from `FixedUpdateNetwork` on both the State Authority and the Input Authority, and are **called directly on prefabs** not on prefab instances.

```csharp
public virtual KinematicData GetFireData(Vector3 firePosition, Vector3 fireDirection) {}
public virtual void OnFixedUpdate(ref KinematicData data) {}
```

💡*Note:* Projectile is not a `NetworkBehaviour` and is not associated with a `NetworkObject`. So all network data used in `GetFiredData` or `OnFixedUpdate` must be included in the projectile data struct.

1) Projectile instances are also used as a visual representation of the projectile. This allows for shared `FUN`(simulation) and `Render` functionality such as movement code. Methods that are executed for projectile instances are `Activate`, `Deactivate` and `Render` and are purely visual.

```csharp
public virtual void Activate(ref KinematicData data) {}
public virtual void Deactivate() {}

public virtual void Render(ref KinematicData data, ref KinematicData fromData, float alpha)
```

Every projectile can spawn visual effects on impact as well as a new `NetworkObject` (e.g. explosion).

## Projectile Types

Fusion Projectiles include several projectile types which may be used in many common scenarios.

### Hitscan Projectile

> **Info**
> 
> Also known as *Raycast* or *Instant* projectiles

Raycast with specified max distance which fires immediately on fire input, and hits are immediately evaluated.

**`InstantHitscanProjectile`**
Hitscan projectile with an instant hit effect. A visual trail can be displayed extending from the weapon barrel to the target position. The trail fades over time.
Example weapon: *Sniper* (disappearing trail), *Shotgun* (instant visuals)

![Hitscan projectile with trail from barrel to impact](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-sniper.png)

*Hitscan projectile with trail from barrel to impact*

**`FlyingHitscanProjectile`**
Hit is processed immediately but there is a dummy flying projectile that travels with specified speed to the target position.
Example weapon: *Rifle*

![Hitscan projectile with flying dummy bullets](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-rifle.png)

*Hitscan projectile with flying dummy bullets*

### Kinematic Projectile

> **Info**
> 
> Also known as just *Projectile*

Projectile that travels over time, executing short raycasts between the previous position and new position every simulation tick.

**`SimpleKinematicProjectile`**
Kinematic projectile flying in a straight line.
Example weapon: *Pulse Gun*

![Kinematic projectile](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-pulsegun.png)

*Kinematic projectile*

**`AdvancedKinematicProjectile`**
Kinematic projectile that can be influenced by gravity and bounce off walls and other objects. Multiple projectile behaviors can be managed by this projectile type:

- Falling projectile with explosion on touch
  Example weapon: *Pulse Gun* (alternative fire - *Grenade*)

- Falling and bouncing projectile with explosion after some time
  Example weapon: *Rifle* (alternative fire - *Grenade*)

- Straight bounce projectile
  Example weapon: *Ricochet Gun*

![Ricocheting projectile of the Ricochet Gun](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-ricochetgun.png)

*Ricocheting projectile of the Ricochet Gun*

**`HomingKinematicProjectile`**
Projectile that actively turns to hit the target. It can predict target position to hit moving targets. Possibility to specify what body part should be targeted, properties of the turn and target seek behavior.
Example weapon: *Homing Gun* (primary fire for fast homing projectile, secondary fire - *Rocket* - for slower retargeting projectile)

![Homing projectiles of the Homing Gun](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-hominggun.png)

*Homing projectiles of the Homing Gun*

**`SprayProjectile`**
A projectile with very specific behavior that mimics a spray. To achieve this effect, the projectile can slow down, rise up or down, or change its diameter over time. When fired with higher dispersion, this projectile can represent the spray-like behavior of various weapons such as flamethrowers, acid guns, healing sprays, icing guns, and similar devices.
Example weapon: *Flamethrower*

![Spray projectiles of the Flamethrower](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/flamethrower.jpg)

*Spray projectiles of the Flamethrower*

### Ray

> **Info**
> 
> Also known as *Beam* or *Laser*

Constant ray which does damage over time. Ray is implemented using the weapon component `WeaponBeam` (more in [Weapon Components](architecture.md#weapon-components) section), it isn’t really a projectile in this project.
Example weapon: *Laser Gun*

![Laser ray](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-lasergun.png)

*Laser ray*

### Standalone Projectile

Projectile that can be spawned as a standalone network object. Should be used only for some special circumstances. See the [Choosing The Right Approach](../projectiles-essentials.md#choosing-the-right-approach) section in Projectile Essentials documentation.

**`StandaloneProjectile`**
Wrapper for standard projectile functionality. Creates and updates `KinematicData` in a similar fashion as `KinematicProjectileBuffer`, just does it only for one projectile. Can be spawned in advance using `NetworkObjectBuffer` to mitigate any spawn delay when network conditions are not ideal.
Example weapon: *Ricochet Gun* (alternative fire - *Bouncing Drop*)

## Projectiles Interpolation

When firing projectiles in first person games one can choose to do the projectile calculations directly from the weapon barrel (realistic approach) or from center of the camera (standard approach).

💡*Note:* Realistic approach is used in a few (hard core) games. It makes firing feel more realistic, but also less stable (fire position is dependent on player animations) and prone to unwanted hits (corner issue) because the weapon is offset from the camera.

Fusion Projectiles uses the more standard approach of firing from the camera center. This method however creates a discrepancy between the simulated path (originating at the camera), and the rendered path (originating from the weapon barrel). This is solved by interpolating projectile position over time from the weapon barrel to the real projectile path. Interpolation values (interpolation time, interpolation ease) can be configured for all kinematic projectiles.

![Projectile interpolation from the top-down view](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-projectile-interpolation.jpg)

*Projectile interpolation from the top-down view*

![Kinematic projectile setup](https://doc.photonengine.com/docs/img/fusion/v2/samples/projectiles/fusion-projectiles-interapolation.png)

*Kinematic projectile setup*

💡*Note:* Projectile interpolation is needed only for kinematic projectiles. For hitscan projectiles no interpolation is needed  because we already know where the projectile will impact so the dummy flying visuals can be moving directly to that point.
