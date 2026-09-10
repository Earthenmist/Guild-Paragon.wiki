# Installation

## Install with CurseForge

Guild Paragon supports **Retail WoW**. Classic clients are not supported.

1. Open the CurseForge app and select your **Retail WoW installation**.
2. Search for **Guild Paragon**.
3. Install it.

   ![Guild Paragon already installed in CurseForge for Retail WoW](images/installation-curseforge.png)

   *Guild Paragon is already installed in this CurseForge screenshot.*

4. Start WoW and enable **Guild Paragon** in the AddOns list.
5. Log into a guild character and type `/gp`.

## Manual installation

1. Close WoW.
2. Download the latest Guild Paragon release ZIP from [GitHub releases](https://github.com/Earthenmist/Guild-Paragon/releases) and extract it.
3. Put the `GuildParagon` folder inside your Retail installation's `Interface/AddOns` folder.
4. Check that the path ends in `_retail_/Interface/AddOns/GuildParagon/GuildParagon.toc`. Avoid an extra ZIP-name folder around it.

   ![GuildParagon folder inside Retail Interface AddOns, containing GuildParagon.toc](images/installation-folder-structure.png)

5. Start WoW and enable **Guild Paragon** in the AddOns list.

   ![WoW AddOns list with Guild Paragon enabled](images/installation-addon-enabled.png)

   **Guild Paragon Companion Data is optional** and is only needed if you use the [Companion](Companion-Overview). The AddOns list's appearance may vary with other installed addons.

6. Log into a guild character and type `/gp`.

All required libraries ship with the addon. The [Companion](Companion-Overview) is a separate, optional Windows application.

## Update

Close WoW before updating. Update Guild Paragon through your addon manager, or replace its addon files with those from the latest release ZIP. Start WoW again when the update finishes.

Do not delete your WTF folder when updating; it contains saved addon settings and data.

Your saved guild data is stored in WoW's SavedVariables, separately from the addon code. Updating the addon is different from deleting its saved data. See [Backup and Restore](Backup-and-Restore) before a reset or migration.

## Check the result

Open **Settings** and check the version next to its heading. If the window is missing, try `/guildparagon`, check the AddOns list and confirm the installation path.

![Guild Paragon Settings with the installed version beside the heading](images/installation-version.png)

If you use the optional Companion, generated data goes into a sibling `GuildParagonCompanionData` addon. It should not modify the installed `GuildParagon` package. See [Companion Troubleshooting](Companion-Troubleshooting) if an addon manager reports modified files.

---

[Home](Home) · [Previous: Guild Paragon Wiki](Home) · [Next: Getting Started](Getting-Started)
