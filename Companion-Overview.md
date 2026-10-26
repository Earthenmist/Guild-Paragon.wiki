# Guild Paragon Companion

Guild Paragon Companion is an **optional Windows desktop application**. It fetches your configured guild's roster and available character profiles from Blizzard's Profile API, then writes data for Guild Paragon to load.

Its current use is to generate a chosen Guild Paragon custom note, such as specialization and equipped item level. It does not run a guild-wide inspect scan.

## Three separate stages

| Stage | Where it happens | What changes |
| --- | --- | --- |
| Desktop sync | Companion's **Sync Now** or its timer | Fetches Blizzard data and writes local Lua files |
| Load data | WoW | When the data-addon folder is first created, restart WoW and enable **Guild Paragon Companion Data**. Later generated-file updates can be loaded with `/reload`. This makes the snapshot available to Guild Paragon |
| Apply notes | Guild Paragon's **Apply Companion Notes** or startup auto-apply | Writes changed **Custom Notes** or **Custom Officer Notes** values, according to the saved setup |

Success at one stage does not mean the next stage has happened. A new file written while you are playing does not immediately appear inside WoW.

A successful desktop sync can still include skipped profiles. Review the **written/skipped** totals: unavailable Blizzard profiles may be skipped, and API data is not a live in-game inspection.

Desktop automatic syncing requires the Companion application to remain running. It fetches and writes files; loading those files into WoW and applying notes remain separate stages.

![Completed desktop sync with written and skipped counts and redacted character-profile errors](images/companion-desktop-sync.png)

The Companion wrote 430 entries and skipped four profiles. The log includes character-profile HTTP 404 responses; skipped profiles do not prevent available records from being written.

![Loaded Companion data and saved Custom Notes setup with application and preview results](images/companion-in-game-status.png)

Guild Paragon has loaded 430 Companion members. This saved setup uses Custom Notes with Spec and Equipped Item Level, and startup auto-apply is enabled.

**1 applied, 0 failed** is the displayed last application result, while **3 would change** describes the current preview. These are separate results; the image shows an existing application result, not a newly observed end-to-end test.

## Who needs it?

Whoever will apply the notes, the Guild Master or an officer the Guild Master allows, needs matching local data. Officers do not all need to install the companion: after setup, they can view the guild's configured Companion page read-only. Ordinary members do not need the desktop app or API credentials.

The addon works normally without the companion. The companion is Windows-only; this does not make the ordinary addon Windows-only.

## Where the files go

Companion 1.0.18 creates:

```text
World of Warcraft/_retail_/Interface/AddOns/GuildParagonCompanionData/
    GuildParagonCompanionData.toc
    CompanionStatus.lua
    ExternalRoster.lua
```

This is a separate addon folder. It keeps generated data out of the CurseForge-managed `GuildParagon` package. Use it with Guild Paragon 1.3.1 or later.

The status file identifies configuration and the last sync. The roster file contains the generated members. Neither file is a WoW account login or an API credential file.

## Follow the guides in order

1. [Install and configure the desktop app](Companion-Setup).
2. [Choose and apply the in-game note setup](Companion-In-Game-Setup).
3. [Use sync, reload and auto-apply day to day](Companion-Everyday-Use).
4. [Troubleshoot by stage](Companion-Troubleshooting).

Before assigning a note destination, review existing text and take a [backup](Backup-and-Restore). Note application can overwrite the selected custom field.

---

[Home](Home) · [Previous: Frequently Asked Questions](FAQ) · [Next: Companion: Installation and First Sync](Companion-Setup)
