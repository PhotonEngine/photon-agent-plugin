# Common tasks: Fusion 3 for Godot

Written for 3.0.0 preview build 684, from the manual pages in `docs/` as fetched 2026-12-02. The snippets are taken from those pages. Paths are relative to the tree of the project's mode, `docs/v3-shared-authority/` or `docs/v3-client-server/`. Read `networking-rules.md` first.

## Task table

| Task | How | Page |
|---|---|---|
| Connect | `Fusion.connect_to_photon(user_id, region)`, all arguments optional. Deferred when called from `_ready()` | `manual/connection.md` |
| Join or create a room | In the `connected_to_photon` handler: `Fusion.join_or_create_room(name, options)`, `create_room`, `join_room`. An empty name joins a random room | `manual/connection.md` |
| Room options | `FusionRoomOptions.new()`: `max_players`, `is_visible`, `is_open`, `player_ttl_ms`, `empty_room_ttl_ms`, `lobby_properties`, `plugins`, `custom_properties` | `manual/connection.md` |
| Know the state | `Fusion.get_connection_status()` with the `STATUS_*` constants, `is_connected_to_photon()`, `is_in_room()`, `is_master_client()`, `get_local_player_id()` | `manual/connection.md` |
| Players joining and leaving | Signals `player_joined(player_id, user_id)` and `player_left(player_id, is_inactive)` | `manual/connection.md` |
| Leave | `Fusion.disconnect_from_photon()`, then await `disconnected_from_photon` before connecting again | `manual/connection.md` |
| Offline play | `Fusion.create_singleplayer_room()` while disconnected. Leave with `Fusion.leave_room()` | `manual/connection.md` |
| Spawn and despawn | `FusionSpawner`: `add_spawnable_scene(scene)`, `spawn(scene)`, `despawn(node)`, `spawn_path` | `manual/spawning.md` |
| Replicate transform | Replicator: `root_replication_mode` Auto. Raise the Snap Distance for 2D | `manual/replication/syncing-properties.md` |
| Replicate a value | Add the property in the replicator's bottom panel. Paths: `:health`, `Sprite2D:modulate`, `child/grandchild:prop` | `manual/replication/syncing-properties.md` |
| Smooth a value | The Interpolate column of the property, or `Fusion.interpolate_exponential()` on a local copy | `manual/replication/syncing-properties.md` |
| Take or hand over an object, Shared-Authority | `want_authority(true)` and `want_authority(false)`, owner mode on the replicator | `manual/replication/ownership-modes.md` |
| Player input, Client-Server | `queue_input`, `process_input_queue`, `on_process_input` | `manual/replication/prediction-and-input.md` |
| One-shot event | `Fusion.rpc(method, args)`, `Fusion.rpc_to(target, method, args)`, `Fusion.rpc_to_player(player_id, method, args)` | `manual/rpcs/basics.md`, `manual/rpcs/example-uses.md` |
| Pre-placed networked nodes, level loading | Scene objects, `Fusion.load_scene()` on the master client | `manual/large-scenes.md` |
| Limit what a client receives | `interest_mode` on the replicator and a `FusionInterestArea` node | `manual/interest-area.md` |
| Rigid bodies | `RigidBody2D` or `RigidBody3D` root with Auto replication and Forecast smoothing | `manual/physics-replication.md` |
| C# | Bindings in `addons/fusion/cs/`, namespace `FusionGodot` | `manual/csharp-bindings.md` |

## Connect and join

```gdscript
extends Node

func _ready():
    Fusion.room_joined.connect(_on_room_joined)
    Fusion.connection_failed.connect(func(e): print("Failed: ", e))

    Fusion.connect_to_photon.call_deferred("player_%d" % randi())

    Fusion.connected_to_photon.connect(func():
        var options := FusionRoomOptions.new()
        options.max_players = 8
        options.is_visible = true
        options.lobby_properties = ["map"]
        options.custom_properties = {"map": "arena"}
        Fusion.join_or_create_room("lobby", options)
    )

func _on_room_joined():
    print("In room as player ", Fusion.get_local_player_id())
```

The SDK has no bundled menu scene. The Racing Starter Kit sample contains a reusable connect widget, `FusionConnectUI`, described on its manual page.

## Spawn a player, Shared-Authority

Each client spawns its own player after `room_joined` and owns it.

```gdscript
const PlayerScene = preload("res://player.tscn")
@onready var spawner: FusionSpawner = $FusionSpawner

func _ready():
    spawner.add_spawnable_scene(PlayerScene)
    Fusion.room_joined.connect(_on_room_joined)

func _on_room_joined():
    var player = spawner.spawn()
    player.position = Vector2(randf_range(100, 700), randf_range(100, 500))
```

The player scene has a `FusionSharedReplicator` child with `root_replication_mode` Auto and, for an avatar, the owner mode Player Attached.

## Spawn a player, Client-Server

Only the master client spawns. Other clients request it.

```gdscript
func _ready():
    Fusion.room_joined.connect(_on_room_joined)
    Fusion.register_broadcast_receiver(self)
    spawner.add_spawnable_scene(CharacterScene)

func _exit_tree():
    if Fusion:
        Fusion.unregister_broadcast_receiver(self)

func _on_room_joined():
    if Fusion.is_master_client():
        _spawn_character(Fusion.get_local_player_id())
    else:
        Fusion.rpc(request_spawn)

@rpc("any_peer", "call_local")
func request_spawn():
    if not Fusion.is_master_client():
        return
    _spawn_character(Fusion.get_rpc_sender())

func _spawn_character(player_id: int):
    var character = spawner.spawn()
    character.get_node("FusionServerReplicator").set_input_authority(player_id)
```

The character scene has a `FusionServerReplicator` child with `owner_mode` `PLAYER_PREDICTED` and `root_replication_mode` Auto. Input and movement follow the Client-Server section of `networking-rules.md` and the quick start guide of that tree, which has the complete scripts.

## Replicated property with a reaction

```gdscript
var player_name: String = "":
    set(value):
        player_name = value
        $Label.text = value
```

Register `:player_name` in the replicator's bottom panel. Set the value only on the authority.

## Change another player's object, Shared-Authority

```gdscript
# On the shooter:
Fusion.rpc_to(Fusion.TARGET_OWNER, target.take_damage, 25)

# On the target's script. health is a replicated property:
@rpc("any_peer", "call_local")
func take_damage(amount: int):
    health -= amount
```

## Hand over an object, Shared-Authority

```gdscript
func _on_interact(player):
    $FusionSharedReplicator.want_authority(true)   # claim

func _on_exit(player):
    $FusionSharedReplicator.want_authority(false)  # release
```

With the owner modes Transaction and Player Attached the current owner can decide in an `authority_requested(requester_id)` handler that returns a `bool`, and the requester gets `authority_response(accepted)`.

## C#

Read `manual/csharp-bindings.md` before writing C#. The main differences:

- Names are PascalCase, `Fusion.ConnectToPhoton(...)`, and signals are C# events, `Fusion.RoomJoined += ...`.
- `GetNode<T>()` does not work for Fusion nodes. Use `AsFusion<T>()`, `AsFusionOrNull<T>()`, `this.GetFusion<T>(path)` or `GetFusionOrNull<T>()`.
- RPC receivers use `[Rpc(MultiplayerApi.RpcMode.AnyPeer, CallLocal = true)]` and are sent with `Fusion.Rpc(...)`.
- Enums are in `addons/fusion/cs/Core/FusionEnums.cs`.

## Verification

1. The project opens without errors about the extension, and scripts have no parse errors.
2. Project Settings has an App ID, and the mode is the intended one.
3. One instance: it reaches `room_joined`, and `connection_failed` does not fire. Log both.
4. Two instances, through Debug > Customize Run Instances: both join the same room, each sees the other's spawned scene, and movement and replicated values arrive.
5. Authority: only the intended peer changes each object. Colour objects by `has_authority()`, and in Client-Server mode by `has_input_authority()`, while testing.
6. Late join: start the second instance after the first has changed state. The state must be there. Anything missing was sent by RPC instead of a replicated property.
7. One instance leaves: the remaining one cleans up as intended.

Say which of these steps you ran and which the user has to run.
