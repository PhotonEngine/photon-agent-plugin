---
title: Architecture - Shared Authority
url: https://doc.photonengine.com/fusion/v2/game-samples/asteroids/architecture-shared-authority
product: fusion
version: v2
language: en-us
description: "Architecture of the Asteroids Shared Authority project for Fusion 2: folders, scenes, master client objects, RPC hit requests and local hit prediction."
timestamp: 2026-10-14
---

# Architecture - Shared Authority

## Unity Project

All game scripts are located in the `Scripts` folder under the `Asteroids.SharedSimple` namespace.

| Folder | Content |
| --- | --- |
| `/Scripts` | `GameManager` and `PlayerColorPalette` |
| `/Scripts/Asteroid` | `AsteroidBehaviour` and `AsteroidSpawner` |
| `/Scripts/Player` | `SpaceshipController`, `PlayerWeapon`, `LocalInputPoller`, `SpaceshipSpawner`, `SpaceshipVisuals` and `SpaceshipSounds` |
| `/Scripts/UI` | `StartMenu`, `GameUI` and `PlayerUI` |
| `/Scripts/Utilities` | `NetworkObjectPool`, `ScreenBoundary`, `ScreenUtils` and `SelfDestructingVFX` |
| `/Prefabs` | `NetworkRunner` prefab, `Asteroids` with `BigAsteroid` and `SmallAsteroid`, `Player` with `Spaceship` and `Bullet`, `UI` with `GameUI` and `VFX` |
| `/Scenes` | `Menu` and `Game` scenes |
| `/TextMesh Pro` | TextMesh Pro resources with the Exo 2 font, see [Overview](overview.md#third-party-assets) |
| `/Photon` | Fusion SDK |


The project has two scenes:

- `Menu`: The start menu with the `StartMenu` script, the first scene of a build.
- `Game`: The play area with the `Spawner` object holding the `AsteroidSpawner` and the `SpaceshipSpawner`, the `GameStateController` object holding the `GameManager`, the `GameUI` and four spawn points.

The master client loads the `Game` scene with `NetworkRunner.LoadScene` once the session runs, see [Scene Loading](../../manual/scene-loading.md).

## High Level Breakdown

The game boots in the `Menu` scene, `StartMenu` instantiates the `NetworkRunner` prefab and starts the session with `GameMode.Shared`, see [Session and Menu](#session-and-menu).

In the Shared Authority topology every client has state authority over the objects it spawns, so each client spawns and controls its own spaceship and no input travels over the network, see [Network Topologies](../../manual/network-topologies.md#shared-authority).
The scene objects and the asteroids belong to the [Shared Mode Master Client](../../manual/shared-mode-master-client.md).
A client that wants to change an object it does not control asks the state authority with an RPC.

The same game exists as a Client Host project, see [Architecture - Client Host](architecture-client-host.md).


[Game Manager](#game-manager) runs the game state and the round timer on the master client and hands out spawn points.

[Spaceship](#spaceship) reads the local input, moves the ship, wraps it around the screen and detects asteroid collisions.

[Weapon](#weapon) fires projectiles stored as networked data and requests asteroid hits from the master client.

[Asteroids](#asteroids) spawns big asteroids, confirms hits, breaks big asteroids into small ones and pools them.

## Session and Menu

`StartMenu.StartGameAsync` instantiates the `NetworkRunner` prefab and starts the session:

```csharp
var startGameArgs = new StartGameArgs()
{
    GameMode = mode,
    SessionName = roomName,
    ObjectProvider = _runnerInstance.GetComponent<NetworkObjectPool>(),
};
```

`START` passes `GameMode.Shared`, the room name becomes the session name, see [Network Runner](../../manual/network-runner.md).
The session uses the `PlayerCount` of 4 from the `NetworkProjectConfig`, `GameManager.MaxPlayers` sizes the spawn points to match.
When the local client is the master client (`IsSharedModeMasterClient`), `StartMenu` loads the `Game` scene.
The nickname of the local player is kept in the static `StartMenu.ChosenLocalPlayerNickname`.

## Game Manager

`GameManager` sits on the `GameStateController` scene object, the master client has state authority over it.
The game state and the round timer are networked properties, the timer is a [TickTimer](../../manual/fusion-types/ticktimer.md):

```csharp
[Networked] private TickTimer _timer { get; set; }
[Networked] private EGameState _gameState { get; set; }
```

`StartGame` closes the session and starts the timer with the `_gameSessionLength` of 180 seconds.
It sets the ships alive with `RPC_SetShipAlive` because each ship belongs to its own player.
`CheckEndGame` switches the state to `Ending` when the timer expired or no ship has lives left.
`CheckGameStateUpdated` runs in `Render`, so every peer reacts to a state change.
It raises `GameStateChanged` for the `GameUI`, shuts the runner down `_endDelay` seconds after the round ended and, on the master client, starts or stops the asteroid spawner.
`NetworkEvents.OnShutdown` then loads the `Menu` scene.

`IPlayerJoined` and `IPlayerLeft` are only called on the object state authority in Shared Authority, so `GameManager` compares `Runner.ActivePlayers` in `Render` on every peer and raises `OnPlayerJoined` and `OnPlayerLeft` for the player panels of the `GameUI`.
`GameUI` implements `IStateAuthorityChanged` and enables the `Start game` button on the new master client when the master client changes.

`SpaceshipSpawner` hands out the spawn points.
The master client spawns its own ship, every other client sends `RPC_RequestSpawnPoint` to the master client, which answers with the targeted `RPC_SpawnAt`, see [RPCs](../../manual/data-transfer/rpcs.md).
The client then spawns its own ship with `Runner.Spawn`, so it has state authority over it, see [Spawning](../../manual/spawning.md).
The spawn point owners are a networked `NetworkArray<PlayerRef>`, so a new master client keeps handing them out, see [Network Collections](../../manual/fusion-types/network-collections.md).
A client repeats its request after `_spawnRequestRetryDelay` seconds when the master client left before answering.

## Spaceship

`SpaceshipController` adds a `LocalInputPoller` to the ship of the local player, the state authority of the ship.
`LocalInputPoller` reads the `Move` and `Fire` actions of the `InputSystem_Actions` asset in `Update`, the ship takes the input with `LocalInputPoller.GetInput` in `FixedUpdateNetwork` and the input is not sent over the network, see [Shared Mode Player Input](../../manual/input/shared-mode-input.md).
A fire press stays set until the next tick takes it, so a press between two ticks is not lost.
The ship also sets its `Nickname` and `Lives` directly in `Spawned`.

The x axis rotates the ship and the y axis accelerates it, the velocity is the networked `_velocity` and a drag slows the ship down without input.
`ScreenBoundary` on the camera sets the play area from the orthographic size and a fixed 16:9 aspect.
A ship that leaves the play area moves to the opposite edge with `NetworkTransform.Teleport`, see [Network Transform](../../manual/network-transform.md#teleport).

Once the spawn shield `ShieldTimer` expired, `HasHitAsteroid` runs an `OverlapSphere` of the physics scene against the asteroid layer.
On a hit the ship calls `AsteroidBehaviour.TryRequestHit` and takes the damage locally without waiting for the master client to confirm the asteroid hit.
A hit sets `IsAlive` to false, removes a life and starts the respawn timer, the respawned ship gets a new shield.

## Weapon

`PlayerWeapon` stores up to 16 projectiles as `ProjectileData` structs in a networked array, the bullets are local visuals, see [Projectiles Essentials](../../technical-samples/projectiles-essentials.md#example-5-projectile-data-buffer-kinematic):

```csharp
[Networked, Capacity(16)] private NetworkArray<ProjectileData> _projectileData { get; }
```

A fire press detected with `WasPressed` against the networked previous buttons writes a new entry with the fire tick, position and velocity.
The networked `_shootCooldown` limits the fire rate to one shot per 0.2 seconds.

In `FixedUpdateNetwork` every active projectile casts a ray of the physics scene from its previous to its current position.
A hit on an asteroid calls `AsteroidBehaviour.TryRequestHit` with the shooting player.
The master client validates the hit and sends `RPC_AddScore` to the ship, which adds the asteroid `Points` to its networked `Score`.

`Render` instantiates the bullet visuals for new shots by comparing the networked `FireCount` with a local counter and moves them along the calculated path.

## Asteroids

The asteroids are master client objects, the master client spawns them and has state authority over them, see [Is Master Client Object](../../manual/shared-mode-master-client.md#is-master-client-object).
`AsteroidSpawner` spawns a `BigAsteroid` at a random screen edge every 5 to 10 seconds while the round runs and pushes it towards the center with a force on its `Rigidbody`, a `NetworkTransform` replicates its position.
Asteroids that leave the play area are despawned.
The spawn timer and the list of asteroids are networked, the list is a `NetworkLinkedList<NetworkId>` with a capacity of 64, so a new master client carries on spawning when the previous one leaves.

`TryRequestHit` sends `RPC_RequestHit` to the master client, which applies the hit and rewards the shooter:

```csharp
// Hits are detected by the ship owner, but only the master can change the asteroid.
[Rpc(RpcSources.All, RpcTargets.StateAuthority)]
private void RPC_RequestHit(PlayerRef shooter)
{
    if (TryHitAsteroid(shooter) == false)
        return;

    if (shooter != PlayerRef.None &&
        Runner.TryGetPlayerObject(shooter, out var playerObject) &&
        playerObject.TryGetComponent<SpaceshipController>(out var ship))
    {
        ship.RPC_AddScore(Points);
    }
}
```

Until the confirmation arrives, a client that is not the master client predicts the hit.
It disables the asteroid collider and plays the destruction effect, when the master client does not confirm the hit within `_hitConfirmTimeoutInSeconds` the asteroid grows back.
The master client sets the networked `_wasHit` and starts a despawn timer, so the destruction effect plays before the asteroid is despawned.
A big asteroid calls `AsteroidSpawner.BreakUpBigAsteroid`, which spawns three to five `SmallAsteroid` objects around it, limited by the free capacity of the asteroid list.

`AsteroidBehaviour` stores the `Rigidbody` velocities and the `AsteroidSpawner` reference in networked properties.
When the master client changes, `IStateAuthorityChanged.StateAuthorityChanged` restores the velocities on the new master client so the asteroids keep moving.

The `NetworkObjectPool` on the `NetworkRunner` prefab derives from `NetworkObjectProviderDefault` and recycles the asteroid objects instead of instantiating and destroying them, see [NetworkObjectProvider](../../manual/advanced/network-object-provider.md#pooling).
`AsteroidBehaviour.Spawned` resets the local state of a reused asteroid, such as the collider, the hit prediction and the scale of its model.
