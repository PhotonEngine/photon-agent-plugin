# Realtime Core 6: packaged manual index

Copy of https://doc.photonengine.com/llms-realtime-core.md from 2026-12-02, with the links pointing at the files in this folder. Each page is the unchanged markdown of the online page; its front matter has the online `url` and the page's `timestamp`. Links inside the pages are absolute and open the online documentation.

This copy holds the 30 pages that apply to JavaScript and TypeScript. The 15 pages about the C++ and C bindings, Voice, consoles and the community are not packaged. They are listed at the end with their online addresses. Most packaged pages show each sample in several languages. Read the **JavaScript** sample and skip the C++ and C ones.

## Realtime Core (/realtime-core/v6/)

- [Realtime Core Intro](realtime-core-intro.md)
- **Getting Started**
  - [SDK & Download](getting-started/sdk-download.md)
  - [Quick Start Guide](getting-started/quick-start-guide.md)
  - [Release Notes](getting-started/release-notes.md)
  - [Get Help](getting-started/get-help.md)
- **Bindings**
  - [JavaScript/TypeScript API](bindings/javascript-typescript-api.md)
- **Manual**
  - [Client And Service Loop](manual/client-and-service-loop.md)
  - [Strings](manual/strings.md)
  - [Asynchronous Operations](manual/asynchronous-operations.md)
  - [Callbacks And Subscriptions](manual/callbacks-and-subscriptions.md)
  - [Connection And Regions](manual/connection-and-regions.md)
  - [Rooms And Players](manual/rooms-and-players.md)
  - [Authentication](manual/authentication.md)
  - [Lobbies And Matchmaking](manual/lobbies-and-matchmaking.md)
  - [Sql Lobby Matchmaking](manual/sql-lobby-matchmaking.md)
  - [Custom Properties](manual/custom-properties.md)
  - **Events**
    - [Custom Events](manual/events/custom-events.md)
    - [Structured Payloads](manual/events/structured-payloads.md)
    - [Event Caching](manual/events/event-caching.md)
  - [Direct Messaging](manual/direct-messaging.md)
  - [Errors And Disconnects](manual/errors-and-disconnects.md)
  - [Configuration](manual/configuration.md)
  - [Friends](manual/friends.md)
  - [Statistics](manual/statistics.md)
  - [Logging](manual/logging.md)
- **Reference**
  - [Client Callbacks](reference/client-callbacks.md)
  - [Enums](reference/enums.md)
  - [Data Types](reference/data-types.md)
  - [Glossary](reference/glossary.md)
  - [Regions](reference/regions.md)

## Not packaged

These pages do not apply to the JavaScript package. Append `.md` to an address to get markdown.

- **Bindings**
  - C++ API: https://doc.photonengine.com/realtime-core/v6/bindings/cpp-api
  - C API: https://doc.photonengine.com/realtime-core/v6/bindings/c-api
  - Legacy C/C++ Headers: https://doc.photonengine.com/realtime-core/v6/bindings/legacy-header
- **Voice Chat**, C++ only, under https://doc.photonengine.com/realtime-core/v6/voice/: `voice-intro`, `voice-setup`, `voice-quick-start`, `voice-client`, `local-voices`, `remote-voices`, `audio-integration`, `voice-targeting`, `voice-legacy-api`, `voice-troubleshooting`
- **Consoles**
  - Overview: https://doc.photonengine.com/realtime-core/v6/consoles/overview
- **Gaming Circle**
  - Samples Overview: https://www.photonengine.com/samples
  - Photon Circle Discord: https://doc.photonengine.com/realtime-core/v6/gaming-circle/circle-discord
