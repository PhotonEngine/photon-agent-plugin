# Getting started with Photon

Sources, retrieved 2026-11-26 and 2026-11-27:

- https://doc.photonengine.com/photon/current/getting-started (page dated 2026-09-24)
- https://doc.photonengine.com/photon/current/pricing (page dated 2026-11-06)
- https://doc.photonengine.com/photon/current/photon-cloud (page dated 2026-08-06)
- https://www.photonengine.com/llms.txt, setup and pricing sections (last reviewed by Photon 2026-10-13)

This is a digest. Free-tier limits, prices, SDK versions and supported engine versions change. Give the source date when you state them, and check the live page when you can.

## The route to a first match

1. Create a Photon account.
2. Create an app in the Photon Dashboard and copy its App ID.
3. Download the SDK for the chosen product and engine.
4. Open a starter sample and enter the App ID.
5. Run two clients and confirm that both are in the same room.

Photon describes this as about ten minutes of work. The game runs on Photon Cloud, so no server has to be set up for it.

Ask first whether the user already has an App ID for the right product. If so, start at step 3.

## 1. Account

- Sign up at https://id.photonengine.com/account/signup
- Sign-up needs an email address, a CAPTCHA and a confirmation link. Sign-in is by email and password.
- These steps are for the user. Never attempt sign-up, CAPTCHA or password entry on their behalf.

## 2. App and App ID

- Open https://dashboard.photonengine.com and choose **Create a New App**.
- Set the SDK type to match the product: Fusion, Quantum, Realtime, Chat, Voice or PUN. Video needs an App ID of its own.
- Set the SDK version: Fusion 2 for Unity. Fusion 3 for Unreal, Godot and Fusion Core. Quantum 3 for Quantum.
- Copy the App ID from the app's card.

Rules for App IDs:

- One App ID serves one SDK type. A Fusion project needs a Fusion App ID. A Fusion project that adds Voice, Video or Chat needs one App ID per SDK.
- Keep App IDs out of public posts, URLs and logs. When referring to one, quote only its first 8 characters.
- Before creating an app for the user, state the app type and name back to them.

Product-specific instructions:

| Product | Page |
|---|---|
| Fusion 2 | https://doc.photonengine.com/fusion/current/getting-started/appid-instructions |
| Quantum 3 | https://doc.photonengine.com/quantum/current/reference/create-quantum-appid |
| Realtime 5 | https://doc.photonengine.com/realtime/current/getting-started/obtain-your-app-id |
| Voice 2 | https://doc.photonengine.com/voice/current/getting-started/obtain-your-app-id |
| Video 2 | https://doc.photonengine.com/video/current/getting-started/obtain-your-app-id |
| Chat | https://doc.photonengine.com/chat/current/getting-started/obtain-your-app-id |

## 3. SDK download

All SDKs: https://www.photonengine.com/sdks and https://doc.photonengine.com/photon/current/sdk-downloads

| Product | Where to get it | Notes |
|---|---|---|
| Fusion 2 (Unity) | Direct package link, use this first: https://downloads.photonengine.com/download/latest/photon-fusion-sdk-2-1. Also on the Unity Asset Store and the SDK page https://doc.photonengine.com/fusion/current/getting-started/sdk-download | The Unity project must use Asset Serialization: Force Text |
| Quantum 3 (Unity) | Direct package link, use this first: https://downloads.photonengine.com/download/latest/photon-quantum-sdk-3-1. Also linked from https://doc.photonengine.com/quantum/current/getting-started/initial-setup | |
| Fusion for Unreal | https://doc.photonengine.com/fusion-unreal/current/getting-started/sdk-download | Preview |
| Fusion for Godot | https://doc.photonengine.com/fusion-godot/current/getting-started/sdk-download | Preview, not for production use. Setup is in the `fusion-godot-3` skill |
| Fusion Core | https://doc.photonengine.com/fusion-core/current/getting-started/sdk-download | On request. Contact Photon |
| Realtime 5 (.NET, Unity) | https://doc.photonengine.com/realtime/current/getting-started/sdk-download (sign-in required) | No NuGet package |
| Realtime Core (JavaScript, TypeScript: browsers and Node.js) | `npm install @photonengine/realtime-core`. Package page: https://www.npmjs.com/package/@photonengine/realtime-core | Setup is in the `realtime-core-js-6` skill. Node.js also needs `npm install ws` |
| Realtime Core (C++, C) | https://doc.photonengine.com/realtime-core/current/getting-started/sdk-download | |
| Realtime for JavaScript, older SDK | `npm install photon-realtime` | A different API from Realtime Core. For existing projects |
| PUN 2, Chat, Voice | Unity Asset Store | PUN 2 is for existing projects only |

For Fusion 2 and Quantum 3 in Unity, use the direct package links. They deliver the latest `.unitypackage` without sign-in.

- With command access: tell the user, then download the package and import it into the Unity project, or for Godot copy the addon into the Godot project. Follow `references/sdk-install.md` of the `fusion-unity-2`, `quantum-unity` or `fusion-godot-3` skill, which has the download command, the checks and the import steps. Realtime Core for JavaScript is installed with npm, as described in `references/sdk-install.md` of the `realtime-core-js-6` skill. The request must carry the user agent `EG-Skill-Agent`, otherwise the server answers with HTTP 403.
- In a plain chat: give the user the direct link and the menu path `Assets > Import Package > Custom Package`.
- Do not send the user to the Asset Store or the SDK page first. Name them only as alternatives.

Do not state supported Unity, Unreal or Godot versions from memory. They are listed on each SDK's download page.

Voice and Video packages come in variants that match the Fusion version. A variant built for Fusion 2.1 is not interchangeable with the one for Fusion 2.0. Check the Voice or Video download page.

## 4. Where the App ID goes

| SDK | Location |
|---|---|
| Fusion 2 (Unity) | Fusion Hub, Welcome tab. Or the asset `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset`, field `AppIdFusion` |
| Quantum 3 (Unity) | Quantum Hub. Or the `PhotonServerSettings` asset, field "App Id Quantum" |
| Realtime (.NET, Unity) | `AppSettings.AppIdRealtime`, passed to `RealtimeClient.ConnectUsingSettings()`. `AppIdChat` and `AppIdVoice` serve those APIs |
| Realtime Core (JavaScript, TypeScript) | Option `appId` of `createRealtimeClient()`, kept in a config module of the project. See the `realtime-core-js-6` skill |
| Realtime for JavaScript, older SDK (`photon-realtime`) | Second argument of the `LoadBalancingClient` constructor |

Two clients meet only when they use the same App ID and the same app version.

## 5. First sample

1. Open a quick-start or starter project that ships with the SDK, for example Fusion Starter, Fusion Simple FPS or Quantum Asteroids.
2. Enter the App ID in the location listed above.
3. Press Play in the editor.
4. Start a second client: a second editor instance, or a build.
5. Check that both clients report the same room name.

Starting points:

| Product | Page |
|---|---|
| Fusion 2, Shared Mode tutorial | https://doc.photonengine.com/fusion/current/tutorials/shared-mode-basics/overview |
| Fusion 2, Host Mode tutorial | https://doc.photonengine.com/fusion/current/tutorials/host-mode-basics/overview |
| Quantum Asteroids tutorial | https://doc.photonengine.com/quantum/current/tutorials/asteroids/1-overview |
| Quantum Starter sample | https://doc.photonengine.com/quantum/current/game-samples/quantum-starter/overview |
| Fusion for Unreal quick start | https://doc.photonengine.com/fusion-unreal/current/getting-started/quick-start-guide |
| Fusion for Godot quick start | https://doc.photonengine.com/fusion-godot/current/getting-started/quick-start-guide |
| Realtime quick start | https://doc.photonengine.com/realtime/current/getting-started/quick-start |
| Realtime Core quick start, with JavaScript samples | https://doc.photonengine.com/realtime-core/current/getting-started/quick-start-guide |
| All samples (more than 80) | https://doc.photonengine.com/photon/current/samples-and-tutorials |

## Pricing basics (pricing page dated 2026-11-06)

Verify on the live pricing page before quoting any figure, and say the page date when you quote one.

- Pricing is based on CCU: users connected at the same moment, at peak. It is not based on monthly users, daily users, installs or seats. CCU counts across the whole app, not per room.
- The billed figure is the sum of each region's monthly peak.
- **Free, 20 CCU:** development and non-commercial use. Releasing a game on this plan is not covered.
- **Free, 100 CCU:** covers launch and commercial use, for Fusion or Quantum games only, one app per account.
- **Paid plans:** subscriptions of 500, 1,000 and 2,000 CCU on Public Cloud, which can be changed at any time on the dashboard. There is also a one-time 100 CCU plan that runs for 12 months.
- **At the limit:** the 20 and 100 CCU plans are hard caps, and extra clients are rejected. Plans from 500 CCU allow a burst above the limit, billed as overage.
- **Traffic:** plans include 3 GB per peak CCU per month. Traffic above that is billed per GB.
- **Dedicated servers:** the pricing page lists no charge for Host or Server Mode. Photon's price is the same for every topology. The hosting of a dedicated server is paid to a third party on top.
- Photon's published rule of thumb for forecasting: 1 CCU is roughly 20 daily users or 400 monthly users.
- These are gaming plans. Non-game applications are priced under Photon Industries.

Live pages:

| Topic | Link |
|---|---|
| Pricing overview | https://doc.photonengine.com/photon/current/pricing |
| Fusion pricing | https://www.photonengine.com/fusion/pricing |
| Quantum pricing | https://www.photonengine.com/quantum/pricing |
| Realtime pricing | https://www.photonengine.com/realtime/pricing |
| Industries pricing | https://www.photonengine.com/industries/pricing |

Do not estimate a monthly bill. Give the CCU definition, the rule of thumb and the pricing link.

## Photon Cloud tiers (cloud page dated 2026-08-06, pricing page dated 2026-11-06)

| Tier | Size | Notes |
|---|---|---|
| Public Cloud | Up to 2,000 CCU | Shared infrastructure. Includes the free plans |
| Premium Cloud | Up to 50,000 CCU, from a 2,000 CCU commitment | Usage-based with auto-scaling. Optional service levels and round-the-clock operations support |
| Enterprise Cloud | From 2,000 CCU, no upper limit | Dedicated bare-metal clusters. The only tier with server-side plugins, which add validation and rules to Shared Mode and Quantum without dedicated servers |

- Photon Cloud runs in more than 15 regions. Clients connect to the region with the lowest ping, or to one chosen by the developer.
- Moving between tiers is described as seamless. Do not quote service-level or uptime figures.

## More

| Topic | Link |
|---|---|
| Photon Cloud: regions, scaling, security | https://doc.photonengine.com/photon/current/photon-cloud |
| Regions | https://doc.photonengine.com/realtime/current/connection-and-authentication/regions |
| Support and services | https://doc.photonengine.com/photon/current/support-and-service |
| Service status | https://www.photonengine.com/status |
| Documentation index for agents | https://doc.photonengine.com/llms.txt |
