---
title: Webhooks
url: https://doc.photonengine.com/fusion/v2/manual/advanced/webhooks
product: fusion
version: v2
language: en-us
description: Set up Fusion 2 webhooks to receive CreateGame, JoinGame, LeaveGame and CloseGame calls from the Photon Cloud, override room properties and set the tick rate.
timestamp: 2026-06-11
---

# Webhooks

## Overview

Webhooks are primarily used to have a trusted source of game configurations and room compositions and can greatly contribute to the safety of an online application.

The default cloud plugin has support for different hooks defined via the AppID Dashboard.
Once configured and enabled, the Photon Cloud will send WebRequests (`HTTP POST`) to a **custom backend** and will use the response data (Json) for various configurations on the Photon rooms and game sessions.


## Setup

Webhooks are enabled per AppId on the Photon Dashboard.

1. Navigate to the [Photon Dashboard](https://dashboard.photonengine.com/publiccloud) and log in.
2. Find the AppId and click `Manage`.
3. Scroll down to Plugins and click `Edit`.
4. Click `Add New Pair` and add `keys` and `values` (the maximum length allowed for each setting value is 1024 chars).
5. Press `Save` and wait up to one minute for changes to take effect.

![Photon Dashboard Properties](https://doc.photonengine.com/docs/img/_shared/sdk/dashboard-properties.png)

*Photon Dashboard Properties*

### Dashboard Configurations

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| WebHookBaseUrl | `string` | `https://localhost:3581` | The base url of the custom backend. Webhook paths will be appended resulting in this format of paths: `{WebHookBaseUrl}/game/create`<br><br>**Must always be set.** |
| WebHookIntegration | `string` | `Default` | The selected webhook integration (default is `Default`).<br><br>`Default`, `PlayFab` |
| WebHookSecret | `string` | `**********` | This will be send with each web request and can be used to authenticate the request. Will set the header named `X-SecretKey`. |
| WebHookCustomHttpHeaders | `Dictionary <string, string>` | `{"A": "Foo", "B": "100" }` | A `JSON` dictionary. All entries will be added to the custom web request headers. Make sure the use double quotes. |
| WebHookEnableOnCreate | `bool` | `true` | If set to `true`, the [CreateGame](#creategame) webhook will be fired when a client is creating a game session. |
| WebHookEnableOnClose | `bool` | `false` | If set to `true`, the [CloseGame](#closegame) webhook will be fired when the game session was closed. |
| WebHookEnableOnJoin | `bool` | `true` | If set to `true`, the [JoinGame](#joingame) webhook will be fired when any client tries to join a game session. |
| WebHookEnableOnLeave | `bool` | `false` | If set to `true`, the [LeaveGame](#leavegame) webhook will be fired when any client leaves a Game Session |
| WebHookUrl{KEY} | `string` | `https://foo.net/path` | This pattern is optional and can be used to overwrite the default paths based on `WebHookBaseUrl` for individual webhooks. Valid replacements for `{KEY}` are `OnCreate`, `OnJoin`, `OnLeave`, etc. |
| WebHookBaseUrlAllowList | `Dictionary<string, string>` | `{ "one": "https://foo-one", "two": "https://foo-two" }` | The base url allow list that client can chose the key by adding the key as room property "QuantumWebHookBaseUrl". <br><br> `MatchmakingArguments.CustomProperties = new PhotonHashtable() { { RoomProperties.WebHookBaseUrl, "two" } }` <br><br> If the key send by a client matches an entry from the allow list it will replace the `WebHookBaseUrl` for all webhooks in the session. If the key is not found a warning is logged and the `WebHookBaseUrl` is used. |
| WebHookDefaultTimeout | `int` | `60` | Overwrite the default timeout in seconds that Photon Server applies for webhooks (30 sec). |


## Webhook API

Webhooks send Json content and only accept Json content as a response. `UTF-8` charset for Json is mandatory.

Webhooks expect HTTP response codes `200` or `400`:

* `200`: successful request.
* `400`: error or operation has been denied (e.g. a client cannot create a room/game session).

The Photon server retries webhooks after transportation errors three times as well as after receiving StatusCode `503` (Service Unavailable) with delay of 400ms, 1600ms and 6400ms. The timeout before the request fails and is not retried is 10 seconds.

Fill out the <a href="#webhookerror">WebhookError</a> definition to return information of the nature of an error back to the Photon plugin. It can be used for:

* Logging;
* Returning information to the client;
* A custom plugin to add further custom error handling;

### Http Request Retries

The Photon Server reacts to retry-able error responses from a backend by resending the request three additional times.

Subsequent request have different headers to identify them.

`EGRepeatId` - the repeated number for example `0`, `1`, `2` or `3` (int)
`EGInvokeId` - request id (int)


### Common Request Headers

These common request headers are added to **every** web request.

| Name | Type | Content | Description |
| --- | --- | --- | --- |
| Accept | `string` | `application/json` | Webhooks only accept `JSON` as a response body |
| Accept-Charset | `string` | `utf-8` | Webhooks only accept utf-8 as response body charset |
| Content-Type | `string` | `application/json` | Webhooks all send `JSON` body data |
| X-SecretKey | `string` | `**********` | This key should only be know to the custom backend and should be used to authenticate the incoming web request. This is set on the Photon Dashboard as `WebHookSecret`. |
| X-Origin | `string` | `Photon` | Will always be set to "Photon" |


### CreateGame

This webhook is called before the room/game session is created on the Photon Server. The creation is blocked until the webhook receives a response, which will affect the time clients require to create a connection.

A `CreateGame` webhook is always a `JoinGame` request for the user that initiates the room/game session creation. <u>There will be no subsequent `JoinGame` webhook for this user</u>. This webhook shares the data from the `JoinGame` webhook.

Requires `WebHookBaseUrl` and `WebHookEnableCreateGame` to be set on the Photon dashboard.

```javascript
POST https://{WebHookBaseUrl}/game/create
```

**CreateGame Request**

| Name | Type | Example | Description |
| --- | --- | --- | --- |
| AppId | `string` | `d1f67eec-51fb-45c1` | The Photon AppId. |
| AppVersion | `string` | `1.0-live` | The AppVersion used when creating the room/game session. |
| Region | `string` | `eu` | The Region code of the Game Server that the room/game session was created in. |
| Cloud | `string` | `1` | The `Cloud Id` of that the Game Server is running on. |
| UserId | `string` | `db757806-8570-45aa` | The `UserId` of the client that creates the room/game session. |
| AuthCookie | `Dictionary<string, object>` | `db757806-8570-45aa` | The Photon custom authentication cookie set by the backend.</code> |
| RoomName | `string` | `e472a861-a1e2-49f7` | The room/game session Name. |
| GameId | `string` | `0:eu:e472a861-a1e2-49f7` | A unique `GameId` which is composed of `{Cloud:}{Region:}RoomName`. Can be overwritten in the response. |
| EnterRoomParams | <code>[EnterRoomParams](#enterroomparams)</code> | JSON: See `EnterRoomParam` section | The Photon room/game session Options sent by the client. |


Json Example:

```json
{
  "AppId": "d1f67eec-51fb-45c1",
  "AppVersion": "1.0-live",
  "Region": "eu",
  "Cloud": "1",
  "UserId": "db757806-8570-45aa",
  "AuthCookie": {
    "Secret": "**********"
  }
  "RoomName": "e472a861-a1e2-49f7",
  "GameId": "0:eu:e472a861-a1e2-49f7",
  "EnterRoomParams": {
    "RoomOptions": {
      "IsVisible": true,
      "IsOpen": true
    }
  }
}
```

**HTTP Response Codes**

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | <code>[CreateGame Response](#creategame_response)</code> | room/game session creation can commence, config data from the response will overwrite data sent by the client. |
| 400 Bad Request | <code>[WebhookError](#webhookerror)</code> | room/game session creation is not allowed and will be canceled. The client will receive an error. |


**CreateGame Response**

<p id="creategame_response"></p>


| Name | Type | Description |
| --- | --- | --- |
| GameId | `string` | Overwrites the `GameId` used in subsequent web requests. Can be `null` or omitted. |
| EnterRoomParams | <code>[EnterRoomParams](#enterroomparams)</code> | Enforce selected Room Options during its creation. The `JSON` object does not have to include all members, only the ones that should be overwritten.<br><br>Only the initial options are protected by sending `EnterRoomParams`. Most of them can be changed by clients sending Photon Room properties. To block this enable the Photon dashboard property `BlockRoomProperties`. Can be `null` or omitted. |


Starting in Fusion 2.1, the following properties can also be set:


| Name | Type | Description |
| --- | --- | --- |
| `TickConfig` | <code>[SharedTickConfig](#sharedtickconfig)</code> | Defines the tick rate the plugin should use in Shared Mode. |


Json Example:

```json
{
  "GameId": "0:eu:db757806-8570-45aa",
  "EnterRoomParams": {
    "RoomOptions": {
      "CustomRoomProperties": {
        "GameType": "CUSTOM_GAME_TYPE",
        "CustomData": 101
      }
    }
  },
  "TickConfig": {
    "TickRate": 32,
    "SendInterval": 2
  }
}
```

### JoinGame

The `JoinGame` webhook is send before a client joins an existing room/game session. Return `200` to allow or `400` to cancel the joining.

Requires `WebHookBaseUrl` and `WebHookEnableOnJoin` to be set on the Photon AppId Dashboard.

```javascript
POST https://{WebHookBaseUrl}/game/join
```

**JoinGame Request**

| Name | Type | Example | Description |
| --- | --- | --- | --- |
| AppId | `string` | `d1f67eec-51fb-45c1` | The Photon AppId |
| GameId | `string` | `0:eu:db757806-8570-45aa` | Unique `GameId` |
| UserId | `string` | `db757806-8570-45aa` | Photon `UserId` |
| AuthCookie | `Dictionary<string, object>` | `db757806-8570-45aa` | The Photon custom authentication cookie set by the backend.</code> |


Json Example:

```json
{
  "AppId": "*******************",
  "GameId": "0:eu:db757806-8570-45aa",
  "UserId": "db757806-8570-45aa",
  "AuthCookie": {
    "Secret": "**********"
  }
}
```

**HTTP Response Codes**

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | <code>[JoinGame Response](#joingame_response)</code> | The client will join the room. |
| 400 Bad Request | <code>[WebhookError](#webhookerror)</code> | Joining the room will fail. |


**JoinGame Response**

<p id="joingame_response"></p>


Json Example:

```json
{
  // empty
}
```

### LeaveGame

The `LeaveGame` webhook is send after the client leaves an existing room/game session.

Requires `WebHookBaseUrl` and `WebHookEnableOnLeave` to be set on the Photon AppId Dashboard.

```javascript
POST https://{WebHookBaseUrl}/game/leave
```

**LeaveGame Request**

| Name | Type | Example | Description |
| --- | --- | --- | --- |
| AppId | `string` | `d1f67eec-51fb-45c1` | The Photon AppId |
| GameId | `string` | `0:eu:db757806-8570-45aa` | Unique `GameId` |
| UserId | `string` | `db757806-8570-45aa` | Photon `UserId` |
| ActorNr | `int` | `db757806-8570-45aa` | The Photon actor number, a incrementing runtime id for clients. |
| AuthCookie | `Dictionary<string, object>` | `db757806-8570-45aa` | Photon `UserId` |
| IsInactive | `bool` | `false` | Is `true` when the player that left the room is still marked inactive, e.g. when `PlayerTTL` was set. Additional LeaveGame requests can follow in this case. |
| FailedOnCreate | `bool` | `false` | This flag indicates that this leave game webhook was invoked for a client that failed to create a room. |


Json Example:

```json
{
  "AppId": "*******************",
  "GameId": "0:eu:db757806-8570-45aa",
  "UserId": "db757806-8570-45aa",
  "ActorNr": 1,
  "AuthCookie": {
    "Secret": "**********"
  },
  "IsInactive": false,
  "FailedOnCreate": false
}
```

**HTTP Response Codes**

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | <code>[LeaveGame Response](#leavegame_response)</code> | Just a confirmation of receipt. |
| 400 Bad Request | <code>[WebhookError](#webhookerror)</code> | Error is ignored, it will just be logged on the Photon Cloud. |


**LeaveGame Response**

<p id="leavegame_response"></p>


Json Example:

```json
{ 
}
```


### CloseGame

The `CloseGame` webhook is sent when the room/game session is closed after all clients have left.

Requires `WebHookBaseUrl` and `WebHookEnableOnClose` to be set on the Photon dashboard.

```javascript
POST https://{WebHookBaseUrl}/game/close
```

**CloseGame Request**

| Name | Type | Example | Description |
| --- | --- | --- | --- |
| AppId | `string` | `d1f67eec-51fb-45c1` | The Photon AppId |
| GameId | `string` | `0:eu:db757806-8570-45aa` | Unique game id |
| CloseReason | <code>int ([CloseReason](#closereason)</code>) | `0` | The reason why this room/session has been closed. |


Json Example:

```json
{
  "GameId": "0:eu:db757806-8570-45aa",
  "CloseReason": 0
}
```

**HTTP Response Codes**

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Confirmation of receipt. |


#### CloseReason

| Name | Value | Description |
| --- | --- | --- |
| Ok | `0` | Session was closed without errors. |
| FailedOnCreate | `1` | Session was closed because it failed to Create. |


| Name | Value | Description |
| --- | --- | --- |
| `ExceptionOnHostMigration` | `102` | Any exception while performing the Host Migration on the Plugin side. |
| `ServerHasDisconnected` | `103` | Fusion Server has disconnected from the Session, all clients must be disconnected. |
| `FailedToSetupServer` | `104` | Any exception while performing the Plugin Server Setup, causing the Session to be closed. |
| `FailedToParseNetworkProjectConfig` | `105` | Failed to parse the Fusion's `NetworkProjectConfig`. |


### SharedTickConfig

Defines the tick rate the plugin should use in Shared Mode.

| Name | Type | Description |
| --- | --- | --- |
| `TickRate` | `int` | The number of ticks per second at which to run the shared mode simulation. Only values between `8` and `32` are valid. Overrides values set in the dashboard or sent by clients. Set to `-1` to allow values requested by clients or set via the dashboard to be used. |
| `SendInterval` | `int` | The tick interval used to calculate the send rate from the tick rate. `1` means send every tick, `2` means send every second tick, etc.<br><br>Valid interval values are restricted to the 1-8 range, and *must* divide evenly into the chosen tick rate. If an invalid value is provided, the next biggest valid interval will be used instead! |


### EnterRoomParams

This definitions is designed to be similar to the `EnterRoomParams` class in Photon Realtime. It includes all options that can be set by the `CreateGame` webhook. When composing the Json Response every member is optional and can be null or not set.

| Name | Type | Description |
| --- | --- | --- |
| RoomOptions | <code>[RoomOptions](#roomoptions)</code> | RoomOptions object |
| ExpectedUsers | `string[]` | A list of `UserIds` that are permitted to enter the room/session (additionally to the user creating the room). If `MaxPlayers` is greater than the number `ExpectedUsers` listed, any player may join and fill the unreserved slots.<br><br>Works only for `RoomJoin()` not `JoinRandom()`. |


Json example:

```json
{
  "RoomOptions": {
    "IsVisible": true,
    "IsOpen": true,
    "MaxPlayers": 8,
    "PlayerTtl": null,
    "EmptyRoomTtl": 10000,
    "CustomRoomProperties": {
      "Foo": "bar",
      "PlayerClass": 1
    },
    "CustomRoomPropertiesForLobby": [
      "Foo"
    ],
    "SuppressRoomEvents": null,
    "SuppressPlayerInfo": null,
    "PublishUserId": null,
    "DeleteNullProperties": null,
    "BroadcastPropsChangeToAll": null,
    "CleanupCacheOnLeave": null,
    "CheckUserOnJoin": null
  },
  "ExpectedUsers": [
    "A",
    "B",
    "C"
  ]
}
```


*Hint*

Fusion only supports overriding the `RoomOptions.CustomRoomProperties` of a Game Session. All other fields are ignored if returned to the Photon Cloud.

### RoomOptions

All values are nullable types and can be set to `null` or be omitted when sending back to the Quantum server, in which case this response will not alter the nulled or omitted room property and will remain the default or the value send by the client when creating the room.

| Name | Type | Description |
| --- | --- | --- |
| IsVisible | `bool` | Defines if this room is listed in the Photon matchmaking. |
| IsOpen | `bool` | Defines if this room can be joined by other clients. |
| MaxPlayers | `byte` | Max number of players that can be in the room at any time. 0 means "no limit". |
| PlayerTtl | `int` | Time To Live (TTL) for an 'actor' in a room. If a client disconnects, this actor is inactive first and removed after this timeout. In milliseconds. |
| EmptyRoomTtl | `int` | Time To Live (TTL) for a room when the last player leaves. Keeps room in memory for case a player re-joins soon. In milliseconds. |
| CustomRoomProperties | <code><code>Dictionary &lt;string, object&gt;</code></code> | The room's custom properties to set during creation. |
| CustomRoomPropertiesForLobby | `string[]` | Defines which of the custom room properties get listed in the lobby.<br><br>Value type of the properties has to be `bool`, `byte`, `short`, `int`, `long`or `string`.<br><br>Max number of properties is **3**.<br><br>The max length for string value is **64**.<br><br>Key restrictions can also be enforced by the Photon dashboard property: `AllowedLobbyProperties`. |
| SuppressRoomEvents | `bool` | Tells the server to skip room events for joining and leaving players.<br><br>Default is `false`. |
| SuppressPlayerInfo | `bool` | Disables events join and leave from the server as well as property broadcasts in a room (to minimize traffic).<br><br>Default is `false`. |
| PublishUserId | `bool` | Defines if the UserIds of players get "published" in the room. Useful for FindFriends, if players want to play another game together.<br><br>Default is `false`. |
| DeleteNullProperties | `bool` | Optionally, properties get deleted, when null gets assigned as value.<br><br>Default is `false`. |


| Name | Type | Description |
| --- | --- | --- |
| `CleanupCacheOnLeave` | `bool` | Removes a user's events and properties from the room when a user leaves.<br><br>Should always be `true`. |
| `CheckUserOnJoin` | `bool` | By default, property changes are sent back to the client that's setting them to avoid de-sync when properties are set concurrently.<br><br>Should always be `true`. |


### WebhookError

| Name | Type | Description |
| --- | --- | --- |
| Status | `int` | HTTP status code |
| Error | `string` | Error name |
| Message | `string` | Error message |


Json example:

```json
{
  "Status": 400,
  "Error": "PlayerNotAllowed",
  "Message": "LoremIpsum"
}
```


## PlayFab

To enable the PlayFab integration add the `WebHookIntegration` dashboard variable and set it to `PlayFab`.

* All slashes from all paths will be substituted with an underscore: `game/create` => `game_create`
* All webhook requests will automatically add the `AppId` property (if missing) controlled by `WebHooksConfig.AppId`
* All webhook requests will automatically add the `UserId` property (if missing) `"0"`
* Webhook responses will handle the following Json result body and cause the webhooks to fail on `ResultCode != 0`. The `Message` is copied on errors to `WebHookError.Message`.

```json
{
    "ResultCode": 0,
    "Message": "success"
}
```


## Photon Cloud Web Request Limitations

By default Photon Server manages HTTP request **serially** and a new request are not started until the current request completes. New requests are queued. This limitation is per room.

This could lead to unexpected wait times for clients when using OnJoin or AddPlayer webhooks, while having a high player influx and a high roundtrip time from the Photon cloud to a custom backend.

Parallel request can be enabled for enterprise clouds. And we working on a solution to have them opt-in for public could apps as well.

Other limitations are:

* `HttpRequestTimeout`: 30000
* `LimitHttpResponseMaxSize`: 200000
* `MaxQueuedRequests`: 5000
