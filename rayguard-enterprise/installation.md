# Installation

## Requirements

- **Server software**: Paper 1.21.8 to 26.3 (or a Paper fork, Folia supported).
- **Java**: 21 or newer.
- **PacketEvents plugin**: required. Grab the latest release from [Modrinth](https://modrinth.com/plugin/packetevents) or SpigotMC and drop it into `plugins/`.
- **LuckPerms**: optional. If present, the bypass permission is checked through LuckPerms.

RayGuard Enterprise is free. No license key, no account and no activation step are needed.

## Install

1. Stop your server.
2. Drop `PacketEvents-<version>.jar` and `RayGuard-Enterprise-<version>.jar` into `plugins/`.
3. Start the server. The console shows `Enabling RayGuard-Enterprise` once it loaded.

On this first start every configuration file (`config.yml`, `antifreecam.yml`, `entityculling.yml`, `tileculling.yml`, `anti-xray/`, `chunkprotect.yml`, `fakeworld.yml`, `transparency.yml`) is created. Ship-time defaults protect the world named `world` (overworld) and `world_nether` (nether) with sensible values. If your world folders are named differently, edit the `worlds:` block of each feature and run `/rayguard reload`. See [`configuration/`](configuration/README.md).

## Upgrading

Drop in the new JAR and restart. Existing configs are preserved: on the next start every config file is rebuilt from the shipped template, but only the *layout* and *comments* are refreshed. Values you have set are never overwritten, and keys the new template does not know about are kept. New options appear at their spot in the template with their explanatory comment.

Coming from an older version that still asked for a license key: the `license:` block in `config.yml` is no longer read. You can delete it or leave it, it does nothing.

The bundled fake-world pack `packs/default.rgpack` is always replaced by the pack inside the new JAR, so a fix baked into it reaches every installation. If you baked your own pack under a different name (see [`fakeworld.yml`](configuration/fakeworld.md)), that file is left alone.

## First-run checklist

- PacketEvents is in `plugins/` alongside RayGuard Enterprise.
- The world names in `antifreecam.yml`, `entityculling.yml`, `tileculling.yml`, `chunkprotect.yml`, and the file names under `anti-xray/` (`world.yml`, `world_nether.yml`, ...) match your actual world folders. Missing worlds are silently unprotected.
- Staff who need to see the raw world for testing have the `rayguardenterprise.bypass` permission.
