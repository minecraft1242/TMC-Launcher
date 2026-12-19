# TMC Launcher

TMC (The mechanic corpartion) is an independent Windows launcher for Minecraft Java Edition. This repository contains public documentation. Visit [the TMC project website](https://tmc-launcher.loftywalrus65.chatgpt.site/) for the current release and screenshots.

## What TMC does

- Manages isolated Vanilla, Fabric and Quilt installations with separate worlds and mod folders.
- Checks official downloads, selects Java, and starts the game directly after account and ownership verification.
- Offers local world backups, a skin preview, version selection, and a mod browser.
- Checks signed release metadata and file hashes before saving launcher updates.

## Mod catalog and distribution

TMC supports Modrinth and local JAR import. The existing CurseForge connector requires a developer API key. We are seeking approval to provide a project-managed CurseForge integration without exposing a shared key in the desktop app.

The proposed integration uses search and file metadata for compatible Minecraft versions and loaders. The launcher shows author names and links to original projects. It respects third-party distribution restrictions and directs users to the author page when external downloads are unavailable. Downloads use authorized CDN links and file integrity checks. TMC does not host copies of mods.

## Access and privacy

Microsoft handles sign-in. Minecraft service access and a valid Java Edition entitlement are required for gameplay. TMC stores settings and worlds locally and protects refresh tokens with Windows DPAPI. Do not post passwords, login codes, keys or tokens in public issues.

TMC is free to use and has no ads, subscription fees or donations. It is an independent project with no affiliation with Mojang, Microsoft or Overwolf.

