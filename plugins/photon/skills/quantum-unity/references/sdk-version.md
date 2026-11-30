# SDK version these references were written for

| | |
|---|---|
| Product | Photon Quantum for Unity |
| Version | 3.1.0 Stable |
| Build | 2313, dated 2026-11-16 |
| Source | The agent guide `Assets/Photon/Quantum/AGENTS.md` shipped in that build |
| Packaged manual | `docs/`, an unchanged copy of `QuantumDocumentation.zip` from this build: an export of https://doc.photonengine.com/quantum/v3/ from 2026-11-16, 188 pages. `docs/version.txt` names the export |

## Find the project's version

- `Assets/Photon/Quantum/build_info.txt`. Its first line has the form `build: <version> <channel> <build number>`, for example `build: 3.1.0 Stable 2313`.
- `Assets/Photon/Quantum/CHANGELOG.md` lists the changes per version.

If neither file can be read, ask the user which Quantum version the project uses.

## If the versions differ

- Tell the user which version the project has and that these references were written for 3.1.0.
- Prefer the documentation installed in the project (`Documentation~`), because it matches the installed SDK. If the project has its own `AGENTS.md`, follow it where it differs from the packaged references.
- If the project has no documentation folder, use the packaged manual in `docs/` and say that it describes 3.1.0. The migration guide and release notes for 3.1 in the manual list what changed since 3.0.
- Same major version, different minor or build: the references still apply in general. Confirm API details against the project before relying on them.
- Major version 1 or 2: do not generate code from these references. Point to the migration guide: [`getting-started/migration-guide/migration-guide-3.0.md`](docs/getting-started/migration-guide/migration-guide-3.0.md), online at https://doc.photonengine.com/quantum/v3/getting-started/migration-guide/migration-guide-3.0
