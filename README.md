# Photon Agent Plugin

Skills that help AI coding agents build multiplayer games with [Photon Engine](https://www.photonengine.com): choosing a Photon product and network topology, setting up a project, and writing, reviewing and debugging code for Photon Quantum 3 and Photon Fusion 2 in Unity.

The plugin contains skills only. Each skill is a folder with instructions and reference files that the agent reads when a request matches. The Quantum and Fusion skills include the SDK manual.

## Skills

| Skill | Use it for |
|---|---|
| `photon-get-started` | What Photon is, which product and topology fit a game, account, App ID, SDK download and first sample |
| `quantum-unity` | Photon Quantum 3 in Unity: simulation code, `.qtn` declarations, systems, input, commands, events, views, tests and desyncs |
| `fusion-unity-2` | Photon Fusion 2 in Unity: `NetworkRunner`, networked properties, RPCs, spawning, input and the Shared, Host and Server modes |

## Installation

### Codex and ChatGPT

1. Add this repository as a plugin marketplace:
   ```
   codex plugin marketplace add PhotonEngine/photon-agent-plugin
   ```
2. Restart the app.
3. Open the Plugins Directory, choose the source **Photon** and install the **Photon** plugin.
4. Start a new chat.

After an update, restart the app. If the change does not show, remove the plugin and install it again.

## Try it

- Which Photon product should I use for a 4-player co-op game in Unity?
- Add a Health component and a damage system to my Quantum 3 game.
- Show me how to spawn a player object in Fusion 2 Shared Mode.
- Set up Photon Fusion in this new Unity project.

## Links

- Photon Engine: https://www.photonengine.com
- Documentation: https://doc.photonengine.com
- Support: https://doc.photonengine.com/photon/current/support-and-service
