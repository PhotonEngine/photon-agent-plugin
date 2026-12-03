# Networking rules: Fusion 3 for Godot

Written for 3.0.0 preview build 684, from the manual pages in `docs/` as fetched 2026-12-02. The SDK ships no agent guide. Each rule names its manual page. Read the page from the tree of the project's mode.

## Rules for both modes

**Connection** (`manual/connection.md`)

- Connect with `Fusion.connect_to_photon()`, wait for the `connected_to_photon` signal, then call `create_room`, `join_room` or `join_or_create_room`. Wait for `room_joined` before spawning or sending RPCs.
- From `_ready()` or `_enter_tree()`, defer the call: `Fusion.connect_to_photon.call_deferred(...)`. The call adds a node to the scene tree.
- Connect each signal once, in `_ready()`. Do not connect a signal inside a handler that can run more than once, such as a button handler.
- `connect_to_photon` fails while a disconnect is in progress. Await `disconnected_from_photon` before connecting again.
- `Fusion.create_singleplayer_room()` works only while disconnected from the Photon Cloud.

**Spawning** (`manual/spawning.md`)

- Create networked scenes with `FusionSpawner.spawn()` and remove them with `despawn()`. `instantiate()` with `add_child()` creates a local node that no other client sees.
- Every client must register the same spawnable scenes in the same order.
- Each spawnable scene needs a replicator as a child of its root node: `FusionSharedReplicator` or `FusionServerReplicator`, matching the project's mode. Do not add `FusionReplicator`. It is the abstract base class.
- A sub-object needs its own replicator, and its spawner needs **Spawn As Sub Object** or `bind_root_replicator()`. Its authority always follows the root.

**Replicated state** (`manual/replication/syncing-properties.md`)

- State that must reach late joiners belongs in a replicated property, never in an RPC.
- Only the authority writes replicated state. A write on a client without authority is not sent and is overwritten.
- Position, rotation and velocity of the root are replicated by `root_replication_mode` Auto. Do not add them as custom properties as well.
- Supported property types: `bool`, `int`, `float`, `String`, `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color`, `Node` references, `Array[T]`, `PackedByteArray`, `PackedFloat32Array`, `PackedInt32Array`, `PackedVector2Array`, and `class_name` classes extending `RefCounted` or `Resource` with primitive fields.
- Not supported: `Dictionary`, untyped `Array`, inner classes. Inside an element class, `String`, `Node`, array and dictionary fields are skipped without an error.
- An array needs a `max_capacity`, set before spawning. Elements beyond it are dropped without an error.
- A replicated class instance must be created at its declaration, for example `@export var player: PlayerData = PlayerData.new()`. Creating it in `_ready()` is too late and crashes on remote clients.
- A `Node` reference can only point at a networked root, the parent of a replicator. It can be `null` on a remote client. Check it before use.
- React to a changed value in the property's setter. The setter runs on the authority and on remote clients.

**RPCs** (`manual/rpcs/basics.md`)

- Send through the singleton: `Fusion.rpc()`, `Fusion.rpc_to()` or `Fusion.rpc_to_player()`. Mark the receiving function with Godot's `@rpc` annotation. Do not use Godot's own `rpc()` and `rpc_id()` on the node.
- A function on a node with a replicator child is an object-targeted RPC. Any other function is a broadcast RPC and reaches only nodes registered with `Fusion.register_broadcast_receiver(self)`.
- Unregister every broadcast receiver in `_exit_tree()` with `Fusion.unregister_broadcast_receiver(self)`. A freed receiver that is still registered crashes the game on the next broadcast.
- `Fusion.TARGET_OWNER` works only for object-targeted RPCs.
- With `@rpc("authority")` Fusion drops the call without an error when the sender is not the authority.
- RPCs are not stored. A player who joins later does not receive them.
- A `Node` argument can arrive as `null`. Check it.

**Scene objects** (`manual/large-scenes.md`)

- A replicator in a scene that no spawner created is a scene object. Its id comes from its node name, so node names must be unique within the scene.
- Only the master client calls `Fusion.load_scene()`.

**Project**

- Do not edit files under `addons/fusion/`.
- Keep the App ID in Project Settings. See `project-layout.md`.
- Do not mix Fusion with Godot's `MultiplayerSpawner`, `MultiplayerSynchronizer` or `multiplayer` peer API for the same objects.

## Shared-Authority mode

Pages: `manual/replication/ownership-modes.md`, `manual/rpcs/example-uses.md` in `docs/v3-shared-authority/`.

- Guard every piece of gameplay code that writes state with `has_authority()` on the object's `FusionSharedReplicator`.

```gdscript
@onready var sync: FusionSharedReplicator = $FusionSharedReplicator

func _process(delta):
    if sync.has_authority():
        var dir = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
        position += dir * SPEED * delta
```

- To change an object another client owns, send an RPC to its owner with `Fusion.rpc_to(Fusion.TARGET_OWNER, ...)`. The owner changes the replicated property.
- Set the owner mode on the replicator to fit the object: Player Attached for avatars and what belongs to a player, Transaction for pickups and vehicles, Dynamic for fast physics hand-over, Master Client for scoreboards, timers and managers.
- Take and release authority with `want_authority(true)` and `want_authority(false)`. Confirm the result with `authority_changed`. In Master Client mode the call is ignored.
- A Player Attached object is despawned when its owner disconnects. Objects in the other modes stay.
- Room-wide logic that must run once, such as spawning NPCs, runs behind `Fusion.is_master_client()`.

## Client-Server mode

Pages: `getting-started/quick-start-guide.md`, `manual/replication/prediction-and-input.md` in `docs/v3-client-server/`.

- Set `fusion/simulation/mode` to Client Server and use `FusionServerReplicator`.
- The master client is the simulation server and has state authority over everything. Clients never write replicated state directly.
- Only the master client spawns. A client asks with a broadcast RPC. The master spawns and calls `set_input_authority(player_id)` on the replicator.
- Player-controlled objects use the owner mode `PLAYER_PREDICTED`.
- The client with input authority packs input into a `PackedByteArray` and calls `queue_input(delta, buffer)`. Every peer calls `process_input_queue(delta)` each frame or physics frame.
- Movement and gameplay go in the `on_process_input(tick, delta_time, payload, is_new)` handler. It runs on the predicting client and on the server, and again during resimulation.

```gdscript
func _physics_process(delta):
    if replicator.has_input_authority():
        replicator.queue_input(delta, _create_input())
    replicator.process_input_queue(delta)
```

- Run one-shot effects such as sounds and particles only when `is_new` is true.
- Only replicated properties are corrected after a wrong prediction. Reset local variables that depend on them in the `state_reset` handler when `info.reason == FusionStateResetInfo.REASON_PREDICTION_RESET`.
- On a host, `has_authority()` is true for every object and `has_input_authority()` is true for the host's own character. Code that branches on these must handle both being true.
- The master client despawns a player's objects in `Fusion.player_left`. Keep them while `is_inactive` is true, because the player may return.
