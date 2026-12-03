---
name: photon-get-started
description: "Use when someone asks what Photon Engine is, which Photon product or network topology fits their multiplayer game or app (Fusion, Quantum, Realtime, Voice, Chat, Video), or how to start with Photon (account, App ID, SDK download, first sample). Use while no product is chosen, while the user is comparing options, when a new game is started with any Photon product, or to check whether a chosen product or topology fits their game. Not for writing or debugging code in a chosen SDK, which belongs to quantum-unity, fusion-unity-2, fusion-godot-3 or realtime-core-js-6."
---

# Photon: get started and choose a product

This skill answers three kinds of request:

- **Overview:** what Photon is and what its products do.
- **Product choice:** which product and network topology fit a game or app.
- **First setup:** account, App ID, SDK download and a first connected client.

Once a product is chosen and the user wants code, hand off to that product's skill.

The reference files are dated digests of Photon's own pages. Each file states its source and date in its header.

## Choose the topology first

This applies to every Photon product. The `fusion-unity-2`, `fusion-godot-3`, `quantum-unity` and `realtime-core-js-6` skills send every new game here before any code is written.

The product and the topology are the hardest decisions to change later, even with an AI coding agent. Before any setup or code for a new game, follow "Choosing for a game" in `references/selection-guide.md`: ask about the game, check a product or topology the user has already named, list the options that fit with their trade-offs, recommend one, and wait for the user to confirm. Then hand off as described under "Hand-off".

Ask in one message and end your turn there. Do not create a project, download or import an SDK, or write code until the user has answered.

## Input

Collect these before recommending. Ask only for what is missing, in one message, in this order:

1. **Gameplay.** Genre, players per session, how competitive or cheat-sensitive it is, and whether it needs rollback, replays or frame-exact results.
2. **Engine and platforms.** Unity, Unreal, Godot or a custom engine. Mobile, WebGL, PC, console or XR.
3. **Integrity and budget.** How much cheating would hurt the game, and how cost-sensitive it is. Do not ask about dedicated servers. Raise them only as `references/selection-guide.md` describes.

Also note whether voice, text chat or video is needed, and whether this is a game or a non-game application.

For a specific game, ask the questions under "Ask first" in `references/selection-guide.md`. If the user wants a quick answer, recommend from what they gave and state the assumptions you made.

## Steps

1. Decide which kind of request this is: overview, product choice or first setup.
2. **Overview.** Read `references/photon-products.md`. Explain Photon as two layers, the SDKs and the managed Photon Cloud, then describe only the products relevant to the question.
3. **Product choice.** Read `references/selection-guide.md`, including "Choosing for a game" when the request is about a specific game, then the Quadrant in `references/photon-products.md`.
   - Choose by engine first. Then take the first topology in the preference order of `references/selection-guide.md` that meets the stated requirements.
   - Never open with a dedicated server. Most games do not need one, and it is the most expensive topology to run. Recommend it only when the conditions in the preference order are met.
   - List the options that fit, usually two to four product and topology pairs, with their trade-offs for this game. Then recommend one, and name the single fact that would change the recommendation.
   - Add Voice, Chat or Video only when the user needs communication features. They do not replace a gameplay SDK.
4. **First setup.** Read `references/getting-started.md` and give the steps for the chosen SDK. Ask whether the user already has an App ID before describing account creation.
5. State the SDK line and its status (stable, preview, on request) with the date of the reference you took it from.
6. Hand off as described below.

## Hand-off

| Chosen product | Continue with |
|---|---|
| Quantum in Unity | the `quantum-unity` skill |
| Fusion 2 in Unity, or Fusion in Unity with no version stated | the `fusion-unity-2` skill |
| Fusion for Godot | the `fusion-godot-3` skill |
| Realtime Core in a JavaScript or TypeScript project, for browsers or Node.js | the `realtime-core-js-6` skill |
| Fusion 3 in Unity, Fusion in a JavaScript or TypeScript project, Fusion for Unreal, Fusion Core, Realtime 5 in C# or Unity, Realtime Core in C++ or C, the older `photon-realtime` JavaScript SDK, Voice, Video, Chat, Photon Server | No skill in this plugin. Give the product's link from `references/selection-guide.md` and the documentation index https://doc.photonengine.com/llms.txt |

The references describe Photon's public lineup as of their dates. They do not describe Fusion 3 for Unity or Fusion for JavaScript. When a user already works with one of these, say that this plugin has no skill for it. Do not state their status, features or availability from memory.

## Output

For a product choice, answer in this shape:

- **Options:** the two to four that fit, each with its trade-offs for this game.
- **Recommendation:** product, plus topology or mode.
- **Why:** one or two sentences tied to the requirements the user stated.
- **Trade-offs:** authority model, hosting, cheat resistance, and what this choice is not good at. If you recommend Server Mode, name the requirement that rules out the other topologies and say that hosting is a separate third-party cost.
- **Status:** SDK line and whether it is stable, preview or on request, with the reference date.
- **Why it matters:** one sentence saying that the topology is very hard to change later, even with an AI coding agent.
- **Next steps:** up to three, each with a link.
- **Confirm on the live page:** every price, limit or support claim you quoted.

For overview and setup requests, answer directly and keep the same rules for status and volatile facts.

## Facts not to infer

- **Prices, free-tier limits and CCU figures.** Quote only what `references/getting-started.md` states, give its date, and link the live pricing page. If you can open the live page, check it first. Never estimate a bill, and never estimate what hosting a dedicated server would cost.
- **Engine support, platform support and SDK status.** State what the references say, with their date, and link the SDK page. Do not upgrade a preview or early-access SDK to production-ready.
- **Capabilities the references do not state.** In particular, do not claim dedicated-server authority for Unreal, Quantum outside Unity, or host and server modes in WebGL builds.
- **Cheat resistance.** Report it as Photon's published positioning for a topology. Do not promise that a game will be free of cheating.
- **Other networking products.** Compare on the criteria in `references/selection-guide.md`. Do not state another vendor's features or prices as fact.
- **Service levels, uptime and compliance.** Do not quote figures. Point to https://www.photonengine.com/contact

## When to ask, stop or decline

- Engine or gameplay type is unknown and the user did not ask for a quick answer: ask.
- The requirements fit no Photon product, for example a general backend for accounts, databases or leaderboards: say that Photon is multiplayer networking plus a managed cloud, and do not stretch a product to fit.
- New projects on PUN, Bolt, Fusion 1 or Quantum 1 and 2: do not recommend them. Name them only to move the user to Fusion or Quantum.
- Account sign-up, passwords and CAPTCHA: never attempt them. Give the link and continue when the user confirms.
- App IDs: ask the user not to post a full App ID publicly. Refer to an App ID by its first 8 characters.
- Enterprise terms, private hosting or pricing negotiation: point to https://www.photonengine.com/contact

## Reference files

- `references/selection-guide.md`: read before any product recommendation. Product by need, decision rules, topology preference order, SDK lines and status, common patterns.
- `references/photon-products.md`: read for the Quadrant (four topologies with strengths and weaknesses, the dedicated server last), the product lineup and supported engines.
- `references/getting-started.md`: read before giving setup steps or mentioning the free tier. Account, App ID, SDK download, where the App ID goes, first match, pricing basics, Photon Cloud tiers.

For anything these files do not cover, use the live indexes and read pages as markdown by appending `.md` to a doc.photonengine.com URL:

- https://www.photonengine.com/llms.txt (products, positioning, pricing, account facts)
- https://doc.photonengine.com/llms.txt (documentation index)

If you cannot open web pages in this conversation, say so and give the link instead of guessing.
