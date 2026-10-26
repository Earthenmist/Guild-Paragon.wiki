# Companion: Troubleshooting

Identify which stage failed before changing settings: the desktop fetch, WoW loading the file, or note application.

## Desktop cannot sync

| Message or symptom | Check |
| --- | --- |
| No WoW path / select folder | Use Browse… to select the correct Retail Wow.exe |
| Guild settings incomplete | Region, guild realm slug and guild name are all required |
| API credentials not set | Expand Blizzard API Settings, enter both values and Save Settings |
| Authentication failure | Recheck the client credentials in the portal; restart the app after changing them if a cached token is involved |
| Guild roster request fails | Check region, guild name/realm slug, network access and the exact HTTP error |
| File write fails | Check the output path and whether the Windows user can write to that AddOns directory |

**Configured** is not an authentication check. At startup, this indicator checks whether a **Client ID** is stored; it does not verify that the credentials work. Run **Sync Now** and read the completed result to check the fetch.

Do not share `settings.json`, Client Secret, access tokens or unredacted credential screenshots. The app stores its settings locally; masking the password box does not encrypt the file.

## Some characters are skipped

Individual profiles may return HTTP 404/Not Found or omit required specialization/equipped item level. The app continues with readable profiles.

A result such as “430 written, 4 skipped” is a partial successful dataset, not proof that those four people left the guild. A renamed/transferred/unavailable profile may need a later retry. The app cannot force Blizzard to expose an unavailable profile.

The transient status line can show the last character error during processing. Read the final **Wrote … Skipped …** line to distinguish completion from an aborted whole sync.

![Completed Companion sync with written and skipped totals](images/companion-desktop-sync.png)

This completed sync wrote 430 entries and skipped four. Individual profile errors do not necessarily prevent the remaining roster from being written.

Use **Verbose Blizzard logging (debug)** only when needed; logs can contain character and guild names. Redact them before sharing.

## WoW cannot see the data

1. Confirm the completed output path ends in `_retail_/Interface/AddOns/GuildParagonCompanionData/ExternalRoster.lua`.
2. Ensure this is the installation you actually launched.
3. After first creation, restart WoW and enable **Guild Paragon Companion Data**.
4. Log into the intended guild and inspect the Companion status again.

The app can create empty initial files before the first successful sync. A folder existing is not proof of a populated roster.

![Separate Companion data-addon folder with generated files](images/companion-generated-files.png)

Generated Companion files belong in the separate GuildParagonCompanionData addon folder. Their presence alone does not confirm a successful roster sync.

If data is for another guild, realm or client, change the desktop settings, save, finish a sync, and reload. Do not edit the Lua by hand to disguise the mismatch.

## No setup button, or settings are read-only

Before setup, you need officer access and matching data for **Set Up Companion** to appear under General. After setup, only the Guild Master can change configuration or apply notes, unless the Guild Master has turned on **Officers can manage Companion**. Officers may still view the page without local data.

That saved-guild visibility is intentional. A visible Companion tab alone does not mean this computer has installed the desktop app.

## Notes did not change

**Preview** uses the current destination and field-order selections, including unsaved changes. **Apply Companion Notes** uses the saved configuration. Save the intended destination and field order before applying. Already-matching notes need no write. Missing/blank generated entries are not cleared through normal apply. Data is read only at addon load, so a completed desktop sync still needs `/reload`.

If a protected-state or startup-expired message appears, return to ordinary play and apply manually after review. Saving settings alone never writes notes.

## CurseForge shows modified files

Current generated output should be outside the main `GuildParagon` folder. Stop any older writer that still targets the old directory, install the matching published addon and current companion, then sync again and refresh the addon manager.

A development build can legitimately differ from the published package. Check the installed version and files before treating its warning as the same problem.

## Wrong notes were applied

Stop further auto-apply and have the Guild Master disable integration if needed. Preserve evidence and inspect backups. **Disable Companion does not undo writes**, and **Move existing notes** can have dropped oversized text. Read [In-Game Setup](Companion-In-Game-Setup) and [Backup and Restore](Backup-and-Restore) before recovery.

---

[Home](Home) · [Previous: Companion: Everyday Use](Companion-Everyday-Use)
