# Building from source

```bash
git clone https://github.com/yannicksuc/CrazyPhone.git
cd CrazyPhone
```

This is a [Stonecutter](https://stonecutter.kikugie.dev/) multi-version project: every target listed in
[Architecture § Platform support](Architecture#platform-support) is its own Gradle subproject under
`versions/`. Prefix every task with its target name:

```bash
# Windows
gradlew.bat :1.21.1:build
gradlew.bat :1.21.1:runClient
gradlew.bat :1.21.1-fabric:build
gradlew.bat :1.21.1-fabric:runClient

# Linux / macOS
./gradlew :1.21.1:build
./gradlew :1.21.1:runClient
./gradlew :1.21.1-fabric:build
./gradlew :1.21.1-fabric:runClient
```

Swap `1.21.1` for `1.20.4`, `1.21.10`, `26.1` or `26.2` (NeoForge), or `1.21.1-fabric` for `1.20.1-fabric`,
`26.1-fabric` or `26.2-fabric` (Fabric).

**Testing across several nodes** (Windows/PowerShell): `scripts/dev-launch.ps1` wraps the commands above
with PID/log tracking per (version, kind) and a fixed dedicated-server port per node - `list`/`client`/
`server`/`client2`/`status`/`tail`/`stop`/`port`. Run `Get-Help .\scripts\dev-launch.ps1 -Full` for the
complete reference.

Useful task variants, same `:<target>:` prefix pattern:

| Task | What it does |
|---|---|
| `:<target>:build` | Compile and produce the mod jar |
| `:<target>:runClient` | Launch a dev client with the mod loaded |
| `:<target>:runServer` | Launch a dev dedicated server with the mod loaded |
| `:<target>:test` | Run the test suite (NeoForge only - boots a real, headless game instance so tests can use registries/data components) |

## Multi-loader source layout

One shared `src/main/java` tree is preprocessed per target by Stonecutter comment directives -
`//? if fabric { ... }`, `//? if neoforge { ... }`, `//? if >=1.20.5 { ... }` (and combinations) - rather
than separate source sets or an abstraction layer. Most files are identical on every target; only the
files that genuinely differ (registries, networking, attachments, a handful of NeoForge/Fabric API
divergences) carry any gating. See [Architecture § Project structure](Architecture#project-structure) for
the full directory layout.

Two separate Gradle build scripts back the two loader families:

- `build.gradle.kts` - default script, used by every NeoForge subproject.
- `build.fabric.gradle.kts` - used by the two `-fabric` subprojects (Fabric Loom).

Both share `stonecutter.gradle.kts`, which wires up the preprocessor and lists every target/version pin.

## Publishing a release

Pushing a tag matching `v*` (e.g. `v1.2.1`) triggers `.github/workflows/release.yml`, which builds and
publishes every node currently considered ready to ship (see each build script's own `readyToPublish`
check) to both [Modrinth](https://modrinth.com/) and [CurseForge](https://curseforge.com/), via the
[Minotaur](https://github.com/modrinth/minotaur) and
[CurseForgeGradle](https://github.com/Darkhax/CurseForgeGradle) Gradle plugins. Dormant on every other
push/PR - a plain local build never sets the tokens below, so nothing publish-related runs outside this
workflow.

One-time setup, before the first tag actually publishes anything:

1. Create the mod's listing on Modrinth and CurseForge, if not done yet.
2. Set two repository **variables** (`Settings → Secrets and variables → Actions → Variables`):
   `modrinth_project_id` and `curseforge_project_id`.
3. Set two repository **secrets** (same page, `Secrets` tab): `MODRINTH_TOKEN` (Modrinth personal access
   token, "Create versions" scope) and `CURSEFORGE_TOKEN` (CurseForge API token, from My Profile → API
   Tokens on curseforge.com).
