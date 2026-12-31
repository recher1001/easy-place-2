# Easy Place 2.0 – Litematica addon (Fabric, Minecraft 1.21.11)

[Deutsche Version](README.de.md)

A separate easy place mode for [Litematica](https://modrinth.com/mod/litematica) that places blocks
only with normal right clicks. Litematica says **which** block goes **where**; the mod then clicks
a real neighbor face, the way a player could.

- Look at a missing schematic block (the "ghost block") and right click.
- The correct item is picked from your hotbar or inventory using Litematica's own pick block logic.
- The mod looks for a neighbor face you can **see** and **reach** from where you stand.
- It first works out the result with vanilla's own placement logic and only clicks if that matches
  the schematic, for example a stair facing the right way.

**What it does not do:** no air place, no fake rotations, no easy place or accurate placement packets,
no server mod. Blocks that cannot be placed this way are skipped.

Servers have their own rules about building aids. Check them before you use the mod there.

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for Minecraft 1.21.11.
2. Put these files into `.minecraft/mods`:
   - [Fabric API](https://modrinth.com/mod/fabric-api) for 1.21.11
   - [MaLiLib](https://modrinth.com/mod/malilib) 0.27.20 or newer for 1.21.11
   - [Litematica](https://modrinth.com/mod/litematica) 0.26.16 or newer for 1.21.11
   - the Easy Place 2.0 `.jar`: open the latest green **build** run under **Actions** and download
     the **easy-place-2** artifact, or build it yourself (see below)

## Usage

Open Litematica's menu (default `M`) → configuration → **Easy Place 2.0** tab.

| Option | Meaning |
|---|---|
| Easy Place 2.0 | Turns the mode on or off; you can set a hotkey next to it |
| Delay (ticks) | Delay while holding right click. 4 is vanilla speed, higher is slower |
| Strict crosshair | Only clicks the face your crosshair actually hits |
| Debug messages | Shows why a block was skipped |

Keep Litematica's old *Easy Place Mode* off.

## Building and testing

You need Java 25 or newer to build.

```sh
./gradlew build                 # the .jar ends up in build/libs/
./gradlew runClientGameTest     # starts Minecraft and tests against a vanilla server
```

## Contributing

Bug reports, translations and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Litematica, MaLiLib and Fabric API are separate projects with their own licenses and
are not included in this mod.
