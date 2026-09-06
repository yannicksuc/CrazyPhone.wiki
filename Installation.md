# Installation

See [Architecture § Platform support](Architecture#platform-support) for exactly which features work on
which target before picking a version.

## NeoForge

1. Install [NeoForge](https://neoforged.net/) for your target Minecraft version (1.21.1 or 26.1 are the
   actively maintained ones - 1.20.4 and 1.21.10 still build locally but aren't published; 26.2 isn't
   buildable yet).
2. *(Optional)* Install **[Simple Voice Chat](https://modrepo.de/minecraft/voicechat)** into `mods/` for
   calls and voice messages. The mod loads and works normally without it - calls/voice messages are simply
   unavailable.
3. Drop the built `crazyphone-*.jar` for that version into `mods/`.
4. Launch the game, obtain a Crazy Phone (creative inventory, or have a server admin
   `/crazyphone give <number>` you one), and register a number.

## Fabric

1. Install [Fabric Loader](https://fabricmc.net/) `0.16.9+` and
   [Fabric API](https://modrinth.com/mod/fabric-api), matching your target Minecraft version (1.21.1 or
   26.1 are the actively maintained ones - 1.20.1 is a walking skeleton only; 26.2 isn't buildable yet).
2. *(Optional)* Install **[Simple Voice Chat](https://modrepo.de/minecraft/voicechat)** into `mods/` for
   calls and voice messages - supported on Fabric 1.21.1 and 26.1.
3. Drop the built `crazyphone-*.jar` for that version into `mods/`.
4. Launch the game, obtain a Crazy Phone, and register a number.

## First run

The first time you right-click a fresh, unregistered phone you're walked through a two-step registration:
pick a 3-digit number and a display name, then set a password (there's an on-screen warning that this
password is visible to server admins - it's not meant as real security). After that, every future
right-click goes to the lock screen (PIN sign-in) unless the phone is still open from a previous use.
