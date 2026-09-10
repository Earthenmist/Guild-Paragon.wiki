# Importing from Guild Roster Manager

GRM import is a Guild Master migration tool. It reads supported data from Guild Roster Manager's SavedVariables available in the current session.

**Confirming an import wipes Guild Paragon's data for the current guild and replaces it with imported data.** It is not a harmless refresh or a merge into an established Guild Paragon dataset.

## Before importing

- Back up your current Guild Paragon data using [Backup and Restore](Backup-and-Restore), and copy the relevant SavedVariables files with WoW closed.
- Check that you are on the intended guild character.
- GRM's relevant SavedVariables must be loaded in the current session. If they are missing, follow the reported instruction to enable GRM, log in and try again.
- Coordinate with your officers so nobody mistakes this for routine syncing.

You do not need GRM for normal Guild Paragon use after migration.

## Dry-run first

Run:

```text
/gp importgrm
```

You can also choose **Settings → Logs & Sync → Import GRM** to run the same dry run.

![Import GRM in Settings Logs and Sync](images/grm-import-settings.png)

Settings → Logs & Sync includes Import GRM, which runs the import dry run.

The chat report names the current guild and counts active members, former members, alt groups and log records. It does not perform the full conversion or report every unsupported record. If it cannot find GRM data, follow the reported instruction to enable GRM, log in and try again; if it lists other available guild keys, check that you are using the intended guild character and data before proceeding.

![Missing GRM SavedVariables response with the guild name redacted](images/grm-import-missing-data.png)

If GRM SavedVariables are unavailable for the current guild, the command reports the problem and asks you to enable GRM, log in and try again. The guild name is redacted.

Supported areas include current/former members, main/alt relationships, nicknames, custom notes, birthdays, bans and supported history. The dry-run counts describe the source data; they are not a guarantee that every record will convert.

## Confirm only after review

**The following command performs the current-guild replacement directly. There is no additional confirmation dialog.** Run it only when the Guild Master accepts the dry run and has a backup:

```text
/gp importgrm confirm
```

## Read the completion summary

Completion is reported in chat, with imported counts and skipped-member and skipped-alt totals. Review those skipped totals, then check representative profiles, relationships, notes and Event Log dates. The import does not display a reload prompt. Review Guild Sync separately rather than assuming import means every peer now has an identical copy.

## Historical date maintenance

Commands such as `/gp fixgrmlogdates`, `/gp normalizejoindates`, `/gp migratejoindates` and `/gp stripjoindatenotes` address specific legacy date representations. Each has a dry run.

Do not run all of them as a standard installation checklist. Read [Commands](Commands), confirm the reported changes apply to your data, and use the destructive confirmation form only when needed.

GRM migration is unrelated to [Companion setup](Companion-Setup). The companion writes its own generated roster snapshot; it does not import GRM or require a GRM installation.

---

[Home](Home) · [Previous: Backup and Restore](Backup-and-Restore) · [Next: Settings](Settings)
