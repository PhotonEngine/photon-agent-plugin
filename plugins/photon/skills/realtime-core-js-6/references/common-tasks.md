# Common tasks: Realtime Core for JavaScript and TypeScript

Written for `@photonengine/realtime-core` 6.0.3, from the manual pages in `docs/` as fetched 2026-12-02. The snippets follow the JavaScript samples of those pages and were type-checked against the package. Paths are relative to `docs/`. Read `client-rules.md` first.

The snippets are ES modules, valid as JavaScript and as TypeScript. `client` is a `RealtimeClient`. `APP_ID` and `APP_VERSION` come from the project's config module, see "The App ID: works out of the box" in `project-layout.md`.

## Task table

| Task | How | Page |
|---|---|---|
| Create the client | `await createRealtimeClient({ appId, appVersion })` | `bindings/javascript-typescript-api.md` |
| Connect | `await client.connect({ auth: { userId }, username })`, all optional | `manual/connection-and-regions.md` |
| Let the player choose a region | `regionSelection: 'select'`, `availableRegions()`, `selectRegion(code)` | `manual/connection-and-regions.md` |
| Play now | `joinRandomOrCreateRoom(createOptions, matchmakingOptions)` | `manual/lobbies-and-matchmaking.md` |
| Private room by name | `joinOrCreateRoom(name, createOptions)`, or `createRoom` and `joinRoom` | `manual/rooms-and-players.md` |
| Show a room list | The `roomListUpdated` event and `client.cachedRoomList`, while in a lobby | `manual/lobbies-and-matchmaking.md` |
| Match by skill or range | An SQL lobby with `C0` to `C9` and `sqlFilter` | `manual/sql-lobby-matchmaking.md` |
| Know who is in the room | `room.players`, the events `playerJoined` and `playerLeft` | `manual/rooms-and-players.md` |
| Send a message or an action | `client.sendEvent(code, data, options)` and `client.onEvent(code, handler)` | `manual/events/custom-events.md` |
| Share state of the room | `room.setProperties()` and the `roomPropertiesChanged` event | `manual/custom-properties.md` |
| Share state of a player | `client.setPlayerProperties()` and `playerPropertiesChanged` | `manual/custom-properties.md` |
| Claim something safely | `room.setProperties(values, expected)` and `propertiesChangeFailed` | `manual/custom-properties.md` |
| Give late joiners an event | `caching: 'addToRoomCache'` or `'addToRoomCacheGlobal'` | `manual/events/event-caching.md` |
| Limit who receives events | `client.changeGroups(remove, add)` and the option `interestGroup` | `manual/events/custom-events.md` |
| Close or hide a running match | `room.setOpen(false)`, `room.setVisible(false)` | `manual/rooms-and-players.md` |
| Come back after a drop | `client.reconnect()`, then `joinRoom(name, { rejoin: true })` | `manual/errors-and-disconnects.md` |
| Log in with a provider | `connect({ auth: { type, parameters, data } })` | `manual/authentication.md` |
| Find friends | `client.findFriends(userIds)` | `manual/friends.md` |
| Measure the connection | `client.stats.roundTripTimeMs` | `manual/statistics.md` |
| Leave | `await client.leaveRoom()`, `await client.disconnect()`, `client.dispose()` | `manual/rooms-and-players.md` |

## Connect, join and clean up

```ts
import { createRealtimeClient, isRealtimeError } from '@photonengine/realtime-core';
import { APP_ID, APP_VERSION } from './photon-config.js';

const client = await createRealtimeClient({ appId: APP_ID, appVersion: APP_VERSION });

client.on('disconnected', ({ cause }) => console.log('disconnected:', cause));
client.on('playerJoined', ({ player }) => console.log(`#${player.number} joined`));
client.on('playerLeft', ({ playerNumber }) => console.log(`#${playerNumber} left`));

try {
    await client.connect({ auth: { userId: 'player-1234' }, username: 'Ada' });
    const room = await client.joinRandomOrCreateRoom({ maxPlayers: 4 });
    console.log(`in ${room.name} with ${room.playerCount} player(s)`);
} catch (error) {
    if (!isRealtimeError(error)) {
        throw error; // a bug in the calling code
    }
    console.error(`${error.code}: ${error.message}`);
    client.dispose();
}
```

When the session ends: `await client.leaveRoom()`, `await client.disconnect()`, then `client.dispose()`. `disconnect()` leaves the room by itself, and `dispose()` alone is enough when the result does not matter.

## Choose a region

Both calls are started before either is awaited. Each one needs the other to finish.

```ts
const client = await createRealtimeClient({
    appId: APP_ID,
    appVersion: APP_VERSION,
    regionSelection: 'select',
});

const regionsPromise = client.availableRegions();
const connected = client.connect();

const regions = await regionsPromise; // [{ code: 'eu', server: '...' }, ...]
await client.selectRegion(regions[0]!.code);
await connected;
```

Region codes are on `reference/regions.md`.

## Matchmaking with a filter

The filter matches only properties whose keys are in `lobbyProperties`.

```ts
const room = await client.joinRandomOrCreateRoom(
    { maxPlayers: 8, customProperties: { mode: 'deathmatch' }, lobbyProperties: ['mode'] },
    { filter: { mode: 'deathmatch' }, maxPlayers: 8 },
);
```

## Matchmaking by range, with an SQL lobby

```ts
const elo = 1450;
let room;
try {
    room = await client.joinRandomRoom({
        lobby: 'sqlLobby',
        lobbyName: 'ranked',
        sqlFilter: `C1 BETWEEN ${elo - 200} AND ${elo + 200}`,
    });
} catch (error) {
    if (!isRealtimeError(error) || error.code !== 'noMatchFound') {
        throw error;
    }
    room = await client.createRoom('', {
        lobby: 'sqlLobby',
        lobbyName: 'ranked',
        lobbyProperties: ['C1'],
        customProperties: { C1: elo },
    });
}
```

Two clients can both find no room and both create one. The manual describes no atomic form for a filtered search.

## Events

```ts
const MOVE = 1;
const CHAT = 2;

client.onEvent(MOVE, ({ senderNumber, data }) => {
    console.log(`player #${senderNumber} moved to`, data);
});
client.onEvent(CHAT, ({ senderNumber, data }) => {
    if (typeof data === 'string') {
        console.log(`#${senderNumber}: ${data}`);
    }
});

client.sendEvent(CHAT, 'hello'); // reliable, to the other players
client.sendEvent(MOVE, { x: 10, y: 20 }, { reliable: false }); // may be lost, the next one replaces it
client.sendEvent(CHAT, 'only you', { targetPlayers: [2] });
client.sendEvent(CHAT, 'to everyone, me included', { receivers: 'all' });
```

Raw bytes, with the game's own format:

```ts
const STATE = 10;

client.onEvent(STATE, ({ data }) => {
    const view = new DataView(data.buffer, data.byteOffset, data.byteLength);
    console.log(view.getFloat32(0, true));
}, { asBytes: true });

const bytes = new Uint8Array(4);
new DataView(bytes.buffer).setFloat32(0, 1.5, true);
client.sendEvent(STATE, bytes, { reliable: false });
```

## Properties

```ts
client.on('roomPropertiesChanged', ({ changed }) => {
    if ('map' in changed) {
        console.log('load the new map:', changed['map']);
    }
});
client.on('playerPropertiesChanged', ({ playerNumber, changed }) => {
    console.log(`#${playerNumber} changed`, changed);
});

client.room?.setProperties({ map: 'harbor', round: 1 });
client.setPlayerProperties({ ready: true });
```

Compare-and-swap, for a value that several clients may change:

```ts
client.on('propertiesChangeFailed', () => {
    // Another client was first. Read the current value and decide again.
});

const room = client.room;
if (room) {
    const turn = room.customProperties['turn'];
    if (typeof turn === 'number') {
        room.setProperties({ turn: turn + 1 }, { turn });
    }
}
```

## Reconnect and rejoin

The room needs a player TTL, set when it is created: `createRoom(name, { playerTtlMs: 60000 })`.

```ts
let lastRoom = '';
client.on('roomJoined', () => {
    lastRoom = client.room?.name ?? '';
});

client.on('disconnected', ({ cause }) => {
    if (cause === 'timeoutDisconnect' || cause === 'exception') {
        recoverSession().catch((error) => console.warn('back to matchmaking:', error));
    }
});

async function recoverSession() {
    try {
        await client.reconnect(); // also rejoins the last room while the slot is kept
    } catch {
        await client.connect();
        await client.joinRoom(lastRoom, { rejoin: true });
    }
}
```

Leaving on purpose with the wish to return: `await client.leaveRoom(true)`.

## Authentication

```ts
// Custom authentication. The provider's address is set in the Photon Dashboard.
await client.connect({
    auth: { userId: 'player-1234', type: 'custom', parameters: 'token=abc123' },
});
```

The `type` names and what each provider expects in `parameters` are on `manual/authentication.md`. A refused login disconnects with the cause `'customAuthenticationFailed'`. A provider that needs several steps raises the `customAuthStep` event, answered with `client.sendCustomAuthData()`.

## Driving the client from the game loop

```ts
const client = await createRealtimeClient({ appId: APP_ID, appVersion: APP_VERSION, autoPump: false });

function frame() {
    client.service();
    // update and render the game
    requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

`requestAnimationFrame` stops in a background tab, and the server then drops the connection. Keep the automatic pump unless the game needs this.

## Verification

1. The project builds or starts without errors. In a TypeScript project, `npx tsc --noEmit` passes.
2. The App ID is set in the config module and is not a placeholder.
3. One client: `connect()` resolves and the client enters a room. Log the `disconnected` event and every caught `RealtimeError` with its `code`.
4. Two clients, see "Testing with several clients" in `project-layout.md`: both enter the same room, and each gets `playerJoined` for the other.
5. Events: one client sends, the other receives the expected `data`.
6. Properties: one client sets a value, and both get the change event with it.
7. Late join: start the second client after the first has set state. The state must be there. Anything missing was sent as an event without caching.
8. One client leaves or is closed: the other gets `playerLeft`, and `masterClientChanged` when the master client left.
9. The program ends cleanly: under Node.js the process exits after `dispose()`.

Say which of these steps you ran and which the user has to run. Steps 3 to 8 need a valid App ID and a network connection.
