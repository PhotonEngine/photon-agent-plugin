---
title: Release Notes
url: https://doc.photonengine.com/realtime-core/v6/getting-started/release-notes
product: realtime-core
version: v6
language: en-us
description: "Release notes and changelog for the Photon Realtime Core C++ SDK: new features, fixes and breaking changes for every released version of the client library."
timestamp: 2026-09-24
---

# Release Notes

## 6.0.3

### Stable

#### Build 763 (Dec 01, 2026)

**What's New**

- `realtime_create_with_protocol()` was added to the C api

**Changes**

- RealtimeClient.Connect() now clears RegionsCache and RegionsReceived before it starts the connection
- You can now change RegionSelectionMode and ConnectionProtocol for the next connect (while disconnected)
- Opus encoder enables in-band FEC with 10% expected packet loss
- Opus decoder treats a malformed packet as lost

**Bug Fixes**

- Fixed: Custom authentication no longer stops when the auth provider returns Data together with a successful result
- Fixed: RealtimeClient::Connect() now passes the authentication values to the server also when no client UserId is set
- Fixed: Protocol 1.8 deserializer reading multi-dimensional Dictionary values as one-dimensional
- Fixed: Protocol 1.8 deserializer unable to parse Dictionaries at an array-of-Dictionary value type
- Fixed: Dictionary under-sizing and not filling its nested type info for values that are arrays of Dictionary
- Fixed: Protocol 1.8 serializer under-sizing its write buffer for Dictionary and multi-dimensional array values
- Fixed: The Opus decoder now rejects a remote voice whose frame duration is clearly incorrect (dropping affected frames)
- Fixed: Transport 1 now reads it's flags from the designated "flags element"
- Fixed: Event and FEC handling. Both are hardened against corrupt data
- Fixed: Connect could randomly fail with 1040 (TIMEOUT_DISCONNECT) over UDP when a disconnect ACK got lost during a server switch
- Fixed: Possible crash on Windows when a WebSocket connection was stopped while its worker threads were still running
- Fixed: Callbacks of a stopped WebSocket connection on Windows could still reach the listener

## 6.0.2

### Stable

#### Build 635 (Nov 10, 2026)

**What's New**

- Added support for Nintendo SDK 21.4

## 6.0.1

### Stable

#### Build 545 (Oct 28, 2026)

**What's New**

- JavaScript/TypeScript bindings for Realtime Core

**Bug Fixes**

- Fixed: ConnectionProtocol::Default is now WS on web builds that don't define PHOTON_PLATFORM_WASM. ConnectionProtocol.h now also checks the Emscripten compiler define __EMSCRIPTEN__

## 6.0.0

### Stable

#### Build 504 (Oct 23, 2026)

**Breaking Changes**

- OnWarning now returns a WarningCode and warning reason instead of only a warning code
- DispatchIncomingCommands was renamed to DispatchIncomingCommand to reflect that the method only dispatched a single command
- Renamed MutableRoomView to Room
- Renamed PlayerView to Player

**What's New**

- RealtimeCore Voice facade over PhotonVoice-cpp
- Nintendo libraries are now shipped for Nintendo SDK 22 & 23

**Changes**

- Methods return now a narrowed error code instead of the generic ErrorCode
- AuthenticationValues.Data is now a RealtimeDictionary instead of RealtimeMap
- OnCustomAuthStep is now taking in a RealtimeMap as argument instead of std::unordered_map
- ClientConstructOptions set default values instead of using an empty optional as default

**Removed**

- Custom Operations were removed
- Cache Slicing operations was removed
- PingMs was removed

**Bug Fixes**

- Fixed: PlayStation compatibility

### Preview

#### Build 464 (Oct 21, 2026)

**Bug Fixes**

- Fixed: Android and Nintendo Switch 1 & 2 libraries are now shipping with RTTI enabled

#### Build 414 (Oct 15, 2026)

**Changes**

- Set MacOS min target version to 10.13
- Set tvOS min target version to 12.0
- Set iOS min target version to 12.0

#### Build 347 (Sep 23, 2026)

**What's New**

- Legacy Realtime headers now ship as a separate package
- Realtime Chat & Voice binaries are now included in the Realtime Core download
- WASM build variants with SIDE_MODULE support
- WASM build variants with LONG_JUMP=wasm/emscripten flags
- DisconnectCause::GET_REGIONS_FAILED
- DisconnectCause::NO_AVAILABLE_REGIONS
- PeerStates::GotRegions
- PeerStates::AuthenticatingOnNameServer

**Changes**

- MacOS and iOS libraries ship now with stripped symbols, reducing their file size a lot
- Client::opJoinLobby(), when called while the client already is inside a lobby, now succeeds and implicitly leavs the old lobby, rather than requiring a prior call to Client::opLeaveLobby()
- Client::selectRegion() now returns an error when it is called in an invalid state
- Android and Linux libraries ship now with stripped symbols, reducing their file size a lot
- Android libraries are now compiled with NDK 25 instead of 27

**Bug Fixes**

- Fixed: The removal of custom room properties did not result in a call to RealtimeClient::OnRoomPropertiesChanged() on remote clients
- Fixed: The removal of custom player properties did not result in a call to RealtimeClient::OnPlayerPropertiesChanged() on remote clients
- Fixed: Removal of custom properties was not working
- Fixed: Removing custom properties was not doing anything
- Fixed: Include <utility> where RealtimeCore Common uses std::exchange
- Fixed: A memory leak that happened when using WS, WSS or datagram encryption on the Nintendo Switch and Nintendo Switch 2
- Fixed: The (unused) payloadBytes for the throttle interval and for the throttle acceleration and deceleration were swapped
- Fixed: When the client fails to retrieve a list of available server regions, then it now disconnects, rather than get stuck in an undefined state
- Fixed: When the list of available server regions is empty, then the client now disconnects, rather than crash or get stuck in an undefined state
- Fixed: A typo in the list of symbols to be prefixed in boringssl
- Fixed: The copy constructors of class SmartPointerInterface did not NULL-initialize 'mpDeleter'
- Fixed: The compatibility to Nintendo SDK 22.2 for Switch x64 builds
- Fixed: SocketConnect::sendInBackgroundThread() now shuts itself down, when SocketConnect::recvBuffer() returns an error that will result in a disconnect, rather than wait for SocketConnect::service() to change the state to something else than 'NC_Connected'
- Fixed: Compile error on NDK 25
- Fixed: Compile error on Linux when using GCC 11 or lower

## 1.0.0

### Preview

#### Build 162 (Aug 21, 2026)

**What's New**

- Realtime Core C API to consume Realtime Core from any C compatible language

**Removed**

- Realtime C++ headers do not ship with Realtime Core anymore

**Bug Fixes**

- Fixed: Playstation binaries for the C API ship now correctly as static libs instead of dynamic libs

#### Build 148 (Aug 19, 2026)

**Breaking Changes**

- Header files moved into namespace subdirectories
- PropertyValue was replaced by RealtimeValue
- PropertyMap was replaced by RealtimeMap
- To subscribe to events switch from using `client.OnEvent.Subscribe()` to `client.SubscribeEvent()`
- Removed SerializationProtocol
- Remove AsyncRandomLobby
- Renamed LogLogLevels to PrintLogLevels
- Changed PhotonCommon namespace to RealtimeCore::Common
- Changed PhotonMatchmaking namespace to RealtimeCore::Matchmaking

**What's New**

- `RealtimeValue` type as a variant type that wraps different types, including custom types, to send them over the network
- `RealtimeDictionary` type as a key/value store that can be sent over the network
- `RealtimeMap` type as a key/value store that can be sent over the network, but in contrast to RealtimeDictionary it does not require all keys and all values to be of identical types
- `RealtimeClient::SubscribeEvent` to subscribe to a specific event based on the event code or based on type deduction
- `RealtimeClient::SendEvent` overloads for `const std::vector<uint8_t>&` and `const RealtimeValue&`
- New Error Codes `EventDecodeFailed`/`EventEncodeFailed` and `EventPayloadTypeMismatch` that can be broadcast through `OnError`
- SubscribeEvent<T>(eventCode, callback) was added to subscribe to an event code with an expected payload type
- PhotonConnect::getRefCount()

**Changes**

- The Android implementation of WebSocketConnect::stopConnection() now also log the line "Stopping the connection" at INFO level when it is called in a connected state like the other implementations, rather than "Stopping connection"
- (cherry picked from commit 3c3b832461f6a5cf600ea4dfe228184e46c3b94d)
- All implementations of WebSocketConnect::stopConnection() now log the line "Stopping the connection" at INFO level when they are called in connected state
- NOTE: before, behavior way varying - some implementations did not log at all, some had a slightly different log message, others logged that line even when the function was called in a disconnected state - now it's consistent across implementations
- NOTE: the GameCore implementation already behaved in the correct way, so no changes were required there
- (cherry picked from commit 1f08c7b1711240904d2d2fcd44d90f55385e74a5)
- SocketConnect::stopConnection() now returns ErrorCode::NET_ENOTCONN in case that it is called in a disconnected state, to match the behavior of the various implementations of WebSocketConnect::stopConnection()
- (cherry picked from commit fa21008716872c15038c389c3157e2f98d2e8d94)
- The destructor of class PhotonPeer now calls PeerBase::stopConnection() before releasing it's reference on the PeerBase
- NOTE: the recently added call to PeerBase::disconnect() does not lead to an immediate stop of the connection, but only informs the server about the disconnect and only calls stopConnection() once the server responds or a timeout kicks in
- NOTE: we can't really do a busy-waiting service()-loop in the destructor to await the server response or the timeout, as that would block the destructor for up to multiple seconds, hence we need the call to PeerBase::stopConnection()
- NOTE: it still makes sense to inform the server about the fact that the client is about to disconnect anyway before stopping the connection, even when we don't wait for the response, hence the code still calls PeerBase::disconnect() as well
- The access level for PeerBase::stopConnection() from protected to public, to make the aforementioned change possible
- PeerBase::stopConnection() now propagates the return value of PhotonConnect::stopConnection()
- (cherry picked from commit 1a806131ce2b3672eeda9524f5292d4baff7e135)

**Removed**

- `RealtimeClient::OnEvent` broadcaster was removed in favor of the new `SubscribeEvent` subscription methods

**Bug Fixes**

- Fixed: Versioning for legacy build system"
- Fixed: This reverts commit b3d239eee1cfa9d29f46c6ee2e68f7e99797aa10
- Fixed: Versioning for legacy build system
- Fixed: In the Apple implementation of class WebSocketConnect, mpSocketImpl wasn't const correct
- Fixed: The Apple implementation of WebSocketConnect::stopConnection() did not safe-guard against being called on an already stopped connection
- Fixed: The Apple implementation of class WebSocketConnect does no longer retain itself and it's listener for the duration of the connection, as unlike for the other WebSocketConnect implementations, it's underlying WebSocket does not actually require it to do this, and there were rare edge cases in which the WebSocket would not properly call it's onDisconnect() callback, causing a memory leak
- Fixed: NOTE: removing the (apparently after fixes in previous revisions of WebSocketApple.mm no longer needed) return on error.code==1 in onDisconnect() made the leak even more rare than it already was before, but still did not prevent it entirely from happening
- Fixed: The destructor of class PhotonPeer now calls PeerBase::disconnect() to ensure that any background connection threads release any references that they might hold on the PeerBase immediately rather than only after a timeout, even when the user code did not call disconnect() before destructing the Peer
- Fixed: NOTE: this is only relevant for the background send/receive thread on the Switch and for the various WebSocketConnect implementations, as otherwise there is no background thread that holds a reference on the PeerBase and keeps it from getting deallocated while it is still connected
- Fixed: The reference to file DisconnectMessage.h in the Xcode project was broken
- Fixed: Outdated function naming in the comments in PeerState.h
- Fixed: In the Apple implementation of class WebSocketConnect the constructor parameter of type Logger was missing a parameter name
- Fixed: Moved the location of the declarations of retain() and release() within class PhotonConnect
