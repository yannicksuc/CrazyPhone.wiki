# Architecture

## Why this exists

The original `crazythings` implementation stored every phone, contact, and message ever sent, in every
conversation, forever, in one `SavedData` blob - and broadcast the *entire* thing to *every online player*
on every login and every message sent. History was never pruned, so the payload only grew across the
server's lifetime; that's what eventually crashed the server on player connect.

This rewrite splits that blob by purpose:

| Data | Storage | Sync behavior |
|---|---|---|
| Phone registry, contacts, mayor state | `PhoneRegistrySavedData` | Small by construction, still synced in full on login |
| Conversation messages (incl. voice audio, images) | `ConversationSavedData`, one bucket per conversation | **Never** broadcast; fetched on demand when a conversation is opened, capped and trimmed on write |

A new message now notifies only the participants who are online, instead of the whole server, so payload
size stays bounded no matter how long the world has run or how much history has accumulated. The same
principle carries through the voice features added later, and through the native photo pipeline: call
audio, voice message audio, and photo bytes are only ever sent to the players who actually need them, on
demand, never broadcast.

## Platform support

One shared `src/main/java` tree, preprocessed per target by [Stonecutter](https://stonecutter.kikugie.dev/)
(`//? if fabric` / `//? if neoforge`, plus per-version checks) into 9 build targets.

The maintenance-status table and the detailed per-target/per-feature parity table live in one place only,
the README, to avoid the two drifting out of sync with each other:
[**Platforms & versions**](https://github.com/yannicksuc/CrazyPhone#-platforms--versions).

## Project structure

Stonecutter splits the codebase into a shared source tree and one subproject per target version/loader:

```
CrazyPhone/
├── src/main/java/fr/lordfinn/crazyphone/   Shared source tree - every target compiles from here
│   ├── client/gui/       Screens (one per phone page) + shared widgets
│   ├── client/picture/   Native screenshot capture + texture cache, shared by both loaders
│   ├── command/          /crazyphone command tree
│   ├── data/             SavedData + player attachments (the crash fix lives here)
│   ├── enchantment/       Soulbound enchantment (≥1.20.5 only)
│   ├── fabric/            Fabric entrypoints + per-loader registration glue
│   ├── init/              Item/menu/screen/tab/sound/permission registration
│   ├── item/              The Crazy Phone item and photo item, vanilla item models & inventory capability
│   ├── mixin/             Cross-loader mixins (capture overlay input/rendering, sneak-presenting and
│   │                      selfie-mode pose/hand-grip, camera override)
│   ├── network/           Client-server packets
│   ├── procedures/        Gameplay logic (ported from the original mod, adapted to the new data layer)
│   ├── utils/              Shared helpers (contacts, screen navigation, NBT/registry compat)
│   ├── voicechat/         Optional Simple Voice Chat integration (NeoForge only)
│   └── world/inventory/   Container menus backing each screen
├── versions/                One Stonecutter subproject per build target (1.20.4, 1.21.1, 1.21.10, 26.1,
│                            26.2, 1.20.1-fabric, 1.21.1-fabric, 26.1-fabric, 26.2-fabric) - each has its
│                            own gradle.properties pinning that target's Minecraft/loader/dependency versions
├── build.gradle.kts            Default build script - NeoForge targets
├── build.fabric.gradle.kts      Build script for the 1.20.1-fabric/1.21.1-fabric subprojects (Fabric Loom)
├── build.fabric26.gradle.kts    Build script for the 26.1-fabric/26.2-fabric subprojects (a newer Loom)
└── stonecutter.gradle.kts       Wires up the //? if fabric / //? if neoforge / //? if >=X.Y preprocessor
```

Per-loader and per-version differences in the shared tree are handled with Stonecutter comment directives
(e.g. `//? if fabric { ... }`, `//? if >=1.20.5 { ... }`) rather than separate source sets or an
abstraction layer - most files are identical on every target; only the files that genuinely differ
(registries, networking, attachments, a handful of NeoForge/Fabric API divergences) carry any gating.

## Localization

Every piece of UI text (button labels, tooltips, placeholders, headers) is routed through the lang files,
no hardcoded strings:

```
src/main/resources/assets/crazyphone/lang/en_us.json
src/main/resources/assets/crazyphone/lang/fr_fr.json
```

Want to add another language? Copy `en_us.json` to `<your_locale>.json` and translate the values; the keys
must stay identical between files.

## Credits

- **[Simple Voice Chat](https://modrepo.de/minecraft/voicechat)** by [henkelmax](https://github.com/henkelmax):
  the voice engine calls and voice messages are built on top of (NeoForge only).
- Original `crazythings` project (also mine): source of the feature set and assets this mod ports and rebuilds.
