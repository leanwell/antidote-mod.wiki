# Installation and Building

## Requirements

- **Minecraft:** `26.3`
- **Fabric Loader:** `0.20.1` or higher
- **Fabric API:** Compatible `26.3` build (`0.166.2+26.3` or newer)
- **Disabilities Mod:** `0.5.0+26.3` or higher ([Modrinth](https://modrinth.com/mod/disabilities))
- **Java:** `25`

---

## Client & Singleplayer Installation

1. Install **Fabric Loader** for Minecraft `26.3`.
2. Download **Disabilities: Antidote** from **[CurseForge](https://www.curseforge.com/minecraft/mc-mods/disabilities-antidote)** or **[GitHub Releases](https://github.com/leanwell/antidote-mod/releases)**.
3. Place **Fabric API**, the **Disabilities** mod, and `antidote-1.3.4.jar` into your `.minecraft/mods/` folder.

---

## Dedicated Server Installation

1. Install **Fabric Loader** for Minecraft `26.3` on your server.
2. Place **Fabric API**, **Disabilities**, and `antidote-1.3.4.jar` into the server's `mods/` directory.
3. Antidote **must be installed on both the server and all connecting clients** for full synchronization of entity models, configs, translations, and particles.

---

## Building from Source

Ensure **Java 25 JDK** is installed, then run:

```bash
git clone https://github.com/leanwell/antidote-mod.git
cd antidote-mod
./gradlew build
```

The compiled JAR will be generated in `build/libs/antidote-1.3.4.jar`.
