# Quantum project layout

Written for Quantum 3.1.0 Stable, build 2313. Paths are relative to the Unity project folder and are valid only when a project with the SDK is open.

## Where code goes

| Path | Assembly | Purpose |
|---|---|---|
| `Assets/Photon/Quantum/**` | SDK | Overwritten on SDK upgrade. Do not edit |
| `Assets/QuantumUser/**` | User and generated code | Preserved across SDK upgrades |
| `Assets/QuantumUser/Simulation` | `Quantum.Simulation` (asmref) | Deterministic gameplay code. All simulation code goes here |
| `Assets/QuantumUser/Simulation/Generated` | `Quantum.Simulation` (asmref) | Codegen output. Never edit |
| `Assets/QuantumUser/Simulation/User` | `Quantum.Simulation` (asmref) | Partial class stubs that extend Quantum config and classes, for example `RuntimeConfig` |
| `Assets/QuantumUser/View` | `Quantum.Unity` (asmref) | Unity-side code: views, scripts, UI. Using this folder is optional |
| `Assets/QuantumUser/View/Generated` | `Quantum.Unity` (asmref) | Codegen output. Never edit |
| `Assets/QuantumUser/Editor` | `Quantum.Unity.Editor` (asmref) | Additional editor-only settings |
| `Assets/QuantumUser/Editor/Generated` | `Quantum.Unity.Editor` (asmref) | Codegen output. Never edit |
| `Assets/QuantumUser/Resources` | none | Default location for configs and assets |

## Config objects

| Object | Holds |
|---|---|
| `PhotonServerSettings` | App ID and connection settings. Online games only. The App ID goes in `AppSettings.AppIdQuantum` of `Assets/QuantumUser/Resources/PhotonServerSettings.asset`. A delivered build must play online with this asset as shipped. It must not depend only on an environment variable, a command-line argument or a file the user must create. See `sample-patterns.md`, section 11 |
| `RuntimeConfig` | Per-session settings such as map and game mode. Every player passes it when starting a game |
| `RuntimePlayer` | Per-player data such as character selection. Passed on `AddPlayer` |
| `SessionConfig` | Configuration of the deterministic simulation and online behaviour |
| `SimulationConfig` | Asset with physics, thread count and entity limits |
| `SystemsConfig` | The ordered list of systems that run |

## Installing the Quantum user files

After the SDK is imported, the Quantum Hub installs the user files: the `Assets/QuantumUser` folder with user scripts and asmrefs, the default configs (`PhotonServerSettings`, `SessionConfig`, `SimulationConfig`, `SystemsConfig` and others), the Qtn codegen output, a game scene with a map, and the documentation.

If `Assets/QuantumUser` is missing, install the user files before anything else:

- **Editor closed:** `unity run <project> -- -executeMethod Quantum.Editor.QuantumEditorHubWindow.InstallAllUserFiles`
  `unity run` starts the project's editor version in batch mode. It fails while the project is open in an editor.
- **With the user:** Quantum Hub, menu `Tools > Quantum > Quantum Hub`, button Install. The Hub only runs in an interactive editor.

Existing user files are not overwritten. The install can be repeated safely.

## Installing the documentation

The Quantum manual is installed as markdown into `Documentation~` together with the user files. The index is `Assets/Photon/Quantum/Documentation~/index.md`. When the SDK is a registry or git UPM package, the folder is `PackagesDocumentation/<package name>/Documentation~` in the project folder.

If the folder is missing or outdated:

- **Editor open:** `unity command script eval 'Quantum.Editor.QuantumDocumentation.Install();' --project-path <project>`
  This needs the `com.unity.pipeline` package. Alternatively run the same C# through another editor bridge.
- **Editor closed:** `unity run <project> -- -executeMethod Quantum.Editor.QuantumDocumentation.Install`
- **With the user:** Quantum Hub, menu `Tools > Quantum > Quantum Hub`.

When the manual is not installed in the project, use the packaged copy in `docs/`, next to this file. Installing the manual into the project is then optional.

## Looking up an API in the project

The SDK ships as C# source code plus three assemblies: Engine, Log and CodeGen.Qtn. For example, `Quantum.Frame` is defined in `Quantum.Simulation` and derives from `FrameBase` in `Quantum.Engine.dll`.

XML code documentation sits next to the assemblies, under `Assets/Photon/Quantum/`:

| Assembly | XML documentation |
|---|---|
| Quantum Engine | `Assemblies/Quantum.Engine.xml` |
| Quantum Log | `Assemblies/Quantum.Log.xml` |
| Quantum CodeGen | `Editor/Assemblies/Quantum.CodeGen.Qtn.xml` |
| Quantum Simulation (user) | `Editor/EditorResources/Quantum.Simulation.xml` |
| Quantum Unity (user) | `Editor/EditorResources/Quantum.Unity.xml` |
| Quantum Unity Editor | `Editor/EditorResources/Quantum.Unity.Editor.xml` |
| Quantum Unity Editor Codegen | `Editor/EditorResources/Quantum.Unity.Editor.CodeGen.xml` |

Without a project, use the online API reference: https://doc-api.photonengine.com/en/quantum/current/index.html
