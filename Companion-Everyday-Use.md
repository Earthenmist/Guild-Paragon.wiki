# Companion: Everyday Use

Once setup is complete, keep the three stages in order: **fetch**, **load**, then **apply**.

## Manual refresh

1. In the desktop companion, press **Sync Now** once.
2. Wait for its completion line and check written/skipped counts.
3. In WoW, use `/reload` to load the finished snapshot.
4. As Guild Master (or an allowed officer), open **Settings > Companion** and check the data time.
5. Review **Preview** and use **Apply Companion Notes**, unless startup auto-apply has already completed the intended changes.

Do not reload in the middle of a file write. The roster file is produced at the end of a successful run.

### Separate examples of each stage

These images are separate examples, not evidence of one newly observed fetch/load/apply cycle.

![Desktop sync example with written and skipped counts](images/companion-desktop-sync.png)

Desktop example: 430 entries written and four profiles skipped.

![In-game example showing loaded Companion data and saved setup](images/companion-in-game-status.png)

In-game status example: 430 members loaded. The displayed last application result, **1 applied, 0 failed**, is separate from the current preview's **3 would change**.

![Companion Preview example comparing current and proposed notes](images/companion-note-preview.png)

Preview example: three notes would change and 427 already match. Preview does not write notes; this image does not demonstrate a completed application.

## Desktop auto-sync

**Auto-sync every 45 minutes** is checked by default. While the application is running, its timer attempts a sync every 45 minutes if the box is checked.

The checkbox is not saved in the app settings model in 1.0.18; it starts checked again when the app restarts. Unchecking it stops future timer-triggered runs in that app session, not an already active run.

Auto-sync writes files only. It cannot reload your WoW UI or instantly apply notes in a running session. The app also writes a status marker when starting or saving settings; that marker alone does not mean a new roster fetch finished.

## Tray and Windows startup

- The window's **x** hides it to the tray; it keeps running.
- The **-** button minimises the window.
- Double-click the tray icon or choose **Open** to return.
- Tray **Sync now** starts a desktop sync.
- Tray **Help** opens help.
- Tray **Exit** stops the application and future desktop fetches. Previously generated files remain available for WoW to load.

The MSI registers the app to run at Windows startup. If you do not want it running, use Windows' startup-app controls and exit it from the tray. It does not promise an immediate full roster sync merely because Windows started.

![Companion tray menu with Sync now, Open, Help and Exit](images/companion-tray-menu.png)

Right-click the Companion tray icon for Sync now, Open, Help and Exit. Use Exit to stop the application.

![Windows Startup settings with Guild Paragon Companion enabled](images/companion-windows-startup.png)

Windows Settings → Apps → Startup controls whether Guild Paragon Companion launches when you sign in. Startup is enabled in this example.

## In-game auto-apply

**Auto-apply Companion notes after login or reload** is a separate saved guild option. It requires the Guild Master or an allowed officer, matching loaded local data and a saved enabled configuration. With officer access on, it runs on whichever permitted player logs in with matching data.

The addon schedules **one startup cycle**, initially after about 12 seconds. Within that cycle, it can retry while **Guild Sync is still finishing**, subject to its retry limit and startup window. It does not continually retry every blocking condition. Combat/protected content, mismatched data or the startup window expiring can prevent application. It does not watch generated files continuously.

If it did not run, read the status, return to safe play and use **Preview** followed by **Apply Companion Notes**. Do not assume the desktop timer will trigger another in-game apply cycle.

## Stop the part you intend to stop

| Action | Effect |
| --- | --- |
| Uncheck desktop auto-sync | Stops future timer runs for this app session |
| Tray Exit | Stops future desktop fetches; previously generated files remain available to WoW |
| Disable the data addon in WoW | Prevents loading local snapshot data on the next addon load |
| Uncheck in-game auto-apply and save | Keeps integration configured but stops startup application |
| Guild Master: Disable Companion | Turns off this guild's integration |

None of these actions restores overwritten custom notes. See [Backup and Restore](Backup-and-Restore) for recovery.

---

[Home](Home) · [Previous: Companion: In-Game Setup and Notes](Companion-In-Game-Setup) · [Next: Companion: Troubleshooting](Companion-Troubleshooting)
