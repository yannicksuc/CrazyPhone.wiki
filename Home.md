# CrazyPhone

A held-item smartphone: contacts, group texting with pixel-art emoji (paste a real Unicode emoji,
type a `:shortcode:`, or a classic emoticon like `:)`/`<3` - converts live as you type, no separate
resource pack needed), a native camera with photos/albums, sneak-presenting, an optional mayor election,
and an optional [Simple Voice Chat](https://modrepo.de/minecraft/voicechat) integration (calls + voice
messages). Built with [Stonecutter](https://stonecutter.kikugie.dev/) on a single shared source tree
targeting both **NeoForge** and **Fabric**, across several Minecraft versions.

> CrazyPhone is a standalone, hand-written rewrite of the smartphone feature originally found in my own
> **crazythings** mod. It keeps the same look and core features, but the codebase was re-architected -
> most importantly to fix a server-crashing data growth bug. See [Architecture](Architecture) for why.

## Wiki contents

- **[Installation](Installation)** - getting the mod (and its optional dependency) running as a player or server admin
- **[Building from source](Building-from-Source)** - Stonecutter subprojects, Gradle tasks, running tests
- **[Commands](Commands)** - the full `/crazyphone` command tree
- **[Configuration](Configuration)** - every config option, defaults, and permission nodes
- **[Camera and Photos](Camera-and-Photos)** - capture overlay, My Photos gallery, placeable photo frames, sneak-presenting, the photo item
- **[Voice Calls and Messages](Voice-Calls-and-Messages)** - Simple Voice Chat integration
- **[Mayor Election](Mayor-Election)** - the optional in-app election feature
- **[Architecture](Architecture)** - why this mod exists, project structure, per-version/per-loader platform support

## Quick facts

- **Platforms**: NeoForge (1.20.4, 1.21.1, 1.21.10, 26.1, 26.2) and Fabric (1.20.1, 1.21.1, 26.1, 26.2).
  NeoForge 1.21.1 and 26.1 are the primary development targets; see
  [Architecture](Architecture#platform-support) for exactly what works where today.
- **License**: All Rights Reserved.
- **Source**: [github.com/yannicksuc/CrazyPhone](https://github.com/yannicksuc/CrazyPhone)
