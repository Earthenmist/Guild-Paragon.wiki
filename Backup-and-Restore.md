# Backup and Restore

Open **Settings > Backup & Restore** for local current-guild restore points. Backups are kept on your machine and are not sent through Guild Sync.

## Create a backup

Officers can enter a useful name and choose **Create Backup**. Wait for completion and check that the new entry appears before making the risky change.

Automatic backups start disabled. Choose **Daily**, **Every 3 days** or **Weekly**; the initial schedule is **Daily**. **Keep: 1 / 2 / 3** controls how many automatic backups are retained, starting at one. Manual backups default to three; the separate pre-restore safety class retains one.

![Manual backup selected with Restore Preview and automatic backup controls](images/backup-restore-preview.png)

Selecting a backup shows its class, readiness, contents and restore comparison. This example is a manual backup; automatic backups are disabled.

A schedule runs through the addon while you play, not as an independent Windows backup service. A roster scan or sync mutation can postpone a snapshot until data is stable.

## What a backup contains

The snapshot contains the current guild's stored data, including supported roster/history, relationships, shared nicknames, notes, labels, log, recruitment state and local housing observations.

It does **not** back up the whole addon installation or every preference. Personal aliases, UI/profile settings and saved Macro Tool rules are outside the guild-data snapshot. External Companion files and API credentials are also outside it.

For disaster recovery, keep a separate copy of WoW's relevant WTF/SavedVariables files with WoW closed. An in-addon backup stored in the same SavedVariables file cannot protect against deletion of that entire file.

## Restore deliberately

**Restore replaces the current local guild-data bucket with the selected snapshot. It is not a selective merge.**

1. As Guild Master, select the intended backup.
2. Read **Restore Preview**, including sensitive categories and newer-current-data warnings.
3. Press **Restore** to open the confirmation. Opening this dialog does not start the restore.
4. If you accept the rollback, enter the exact phrase displayed: the displayed guild name followed by `RESTORE`.
5. Click **Restore** in the dialog to accept and start the restore, or **Cancel** to leave the current data unchanged.
6. Follow the reload prompt after a successful restore.

**Ready** means the backup passed validation; it does not mean the rollback is appropriate for your guild. An invalid backup is **Blocked** in Restore Preview, and its list entry can show **Unsupported** or **Corrupt**. A blocked backup cannot be restored through the UI. Review both the backup's state and the proposed changes before continuing.

Guild Paragon validates the snapshot and creates a **Before restore** safety backup before replacement. If data changes during validation, it can abort without replacing active data.

![Restore confirmation with the guild name redacted and an empty confirmation field](images/backup-restore-confirmation.png)

Restoring requires the exact displayed guild name followed by RESTORE. The guild name is redacted here; the confirmation field is empty.

Restored records retain their old revisions. Guild Sync does not automatically broadcast the restore as authoritative; newer shared records or roster scans may replace some restored values later.

## Remove a backup

**Remove** opens a confirmation for deleting the selected restore point. Ordinary backup removal needs officer access and requires `DELETE`. Removing a pre-restore backup needs the Guild Master and requires the displayed guild name followed by `DELETE`. Enter the exact requested phrase, then click **Remove** in the dialog to delete the backup, or **Cancel** to keep it.

![Manual backup removal confirmation with an empty confirmation field](images/backup-remove-confirmation.png)

Removing a manual backup requires typing DELETE. The confirmation field is empty in this example.

A missing or corrupt backup is not fixed by forcing a restore. Preserve the evidence and seek help through [Troubleshooting](Troubleshooting).

---

[Home](Home) · [Previous: Macro Tool](Macro-Tool) · [Next: Importing from Guild Roster Manager](GRM-Import)
