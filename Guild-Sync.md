# Guild Sync

**Guild Sync** shares supported Guild Paragon information with online guildmates running the addon. It is separate from the desktop companion's Blizzard API sync.

## Normal use

1. Open **Guild Sync** and review the status and online peers.
2. Review **Sync status**, local category counts and **Peer progress**.
3. Use **Sync Now** to request supported guild data. It does not replace the Event Log.
4. Give a large catch-up time to finish rather than repeatedly restarting it.

Shared categories include supported profile data, main/alt links, custom notes, officer labels, safety records and eligible recruitment/macro settings. Officer-sensitive categories are restricted to eligible clients.

**Sync categories** shows local counts and diagnostics. These are not category-selection controls.

Personal aliases, local backups and housing observations are not general sync categories. Companion's raw generated files are not distributed as a roster snapshot; applied custom notes use the normal note-sharing paths.

![Guild Sync status, local category counts, diagnostics and peer activity with personal details redacted](images/guild-sync-status.png)

Guild Sync displays sync status, local category counts, diagnostics and peer activity. ‘Probably offline’ reflects the age of the peer’s activity.

## Understand progress

Live changes and large full-state catch-ups are different operations. Updated clients admit up to three peers for full/safety catch-up work; additional peers can defer for roughly ten minutes before retrying.

A summary counter and a peer row can describe different directions of work. **Probably offline** is based on the age of activity, not guaranteed proof of logout.

Loading screens, instance restrictions, protected roster data and transport gaps can delay a transfer. Guild Paragon has recovery paths, but it cannot promise immediate delivery through every transition. Return to ordinary play, allow the roster to settle, and inspect progress.

## Replace Event Log

**Replace Event Log** is a separate manual operation. It replaces your current guild log with a transferred log; routine sync does not continuously merge the Event Log.

Take a local backup first if you need your existing history.

1. Press **Replace Event Log** to open the confirmation.
2. Review the warning, then choose **Replace** to request replacement or **Cancel** to dismiss the confirmation before replacement starts.
3. The addon selects the best online guild source automatically; you do not choose a source in the confirmation.

**Cancel** on this confirmation is not an in-progress cancellation control. Large logs can take **30 minutes or longer**. Stay online and avoid repeatedly issuing the request.

![Replace Event Log confirmation offering Replace and Cancel](images/guild-sync-replace-event-log.png)

Replace Event Log asks for confirmation before requesting a full copy from the best online guild source. Choose Cancel to dismiss the request without starting replacement.

Restoring a backup also does not make your snapshot the guild's authoritative shared state. Newer peer records can supersede old restored values. See [Backup and Restore](Backup-and-Restore).

For a report, include both clients' versions, status/peer screenshots and whether the issue started after combat, an instance, zoning or reload.

---

[Home](Home) · [Previous: Ban List and Do Not Invite](Ban-List-and-Do-Not-Invite) · [Next: Macro Tool](Macro-Tool)
