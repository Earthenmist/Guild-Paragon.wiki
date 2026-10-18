# Settings

Open **Settings** inside Guild Paragon. Its header shows the addon version; the subpages organise everyday preferences and feature-specific controls.

## Find the right page

| Subpage | Controls to look for |
| --- | --- |
| General | Window/display preferences, minimap, roster display and related defaults |
| Chat | Local nickname/main hints and channel choices |
| Logs & Sync | Sync/maintenance actions and Event Log **Numbered Lines** and **Category Colors** |
| Recruitment | Scanner, contact rules, filters, messages and GM controls |
| Health | Guild Health attention and activity settings |
| Labels | Officer label definitions |
| Backup & Restore | Local backups, schedules and restoration |
| Companion | Configured guild integration; before setup use its matching-data entry point |

Not every subpage or edit control is available to every rank. The Companion tab is deliberately conditional. See [Permissions](Permissions).

![General settings and Settings subpage bar](images/installation-version.png)

## Guild shortcut

In **General > Guild Data**, enable **Use Guild Paragon for the guild shortcut**
and click **Reload UI**. Calls to `ToggleGuildFrame()` will then toggle Guild
Paragon outside combat. This is off by default. To restore the Blizzard guild
window, uncheck the option and reload again. The separate Guild Paragon
keybinding remains available regardless of this setting.

## Useful initial preferences

- **Show minimap button:** toggle it here or with `/gp minimap`. The Addon Compartment entry remains available.
- **Window Scale:** enter a percentage from 50–125, then press **Apply**.
- **Hide Guild Paragon in combat:** enabled by default; hides the main window during combat.
- **Class color roster names** and **Show roster levels:** both start enabled.
- **Show housing icon in roster table:** starts disabled. Known housing information can still appear in the selected member's profile.
- **Scan after login:** requests a roster scan shortly after login when guild data is available.
- **Scan roster updates:** lets roster-update events queue a scan instead of waiting for a manual refresh.
- **Roster note columns:** initially show the Blizzard note and officer-note fields; selecting a different display field does not migrate its contents.

See [Roster and Profiles](Roster-and-Profiles), [Housing](Housing) and [Notes and Labels](Notes-and-Labels) for those features in detail.

## Logs & Sync

This subpage contains sync and maintenance actions, plus Event Log **Numbered Lines** and **Category Colors**. Event Log chat-output controls are on the **Event Log** page.

![Logs and Sync settings with maintenance actions and Event Log display controls](images/grm-import-settings.png)

Read [Guild Sync](Guild-Sync), [Event Log](Event-Log), [GRM Import](GRM-Import) and [Commands](Commands) before using their maintenance actions.

## Chat preferences

Guild and officer chat hints start on. Party, raid and achievement hints start off. These controls change your local display:

- **Show nicknames** uses saved nicknames in chat hints. **Prefer nickname over main name** prefers the nickname when both are known; nickname preference starts enabled.
- **Show my nickname on my messages** starts off. It adds your nickname only to your local display; it does not change the message other players receive.
- **Show main/alt tags** adds compact tags identifying linked characters.
- **Show main name for alts** displays the linked main when an alt speaks. **Fallback to main name** uses the linked main name when no nickname is available.
- **Color hints by class** colours hinted names using the character's or linked main's class colour.

See [Nicknames and Aliases](Nicknames-and-Aliases) and [Mains and Alts](Mains-and-Alts) for managing the names and links these hints use.

![Chat settings with all channel and name-hint options enabled](images/settings-chat.png)

Chat settings control local name hints, channel coverage, nickname preferences and main/alt information. All options are enabled in this example; these are saved preferences, not new-profile defaults.

## Saving and scope

Use the nearby **Save** button for text fields that have one. A checkbox or selector may take effect immediately. Read its description before changing a feature's enablement or policy.

Local preferences and shared guild settings are not interchangeable. GM-enforced recruitment policy and Companion configuration have their own ownership rules. Consult [Recruitment Settings](Recruitment-Settings) and [Companion In-Game Setup](Companion-In-Game-Setup) rather than resetting your profile to bypass a lock.

For detailed feature settings, see [Recruitment Settings](Recruitment-Settings), [Guild Health](Guild-Health), [Notes and Labels](Notes-and-Labels), [Backup and Restore](Backup-and-Restore) and [Companion In-Game Setup](Companion-In-Game-Setup).

The in-game **Help** page is a useful companion to [Commands](Commands), especially when troubleshooting.

---

[Home](Home) · [Previous: Importing from Guild Roster Manager](GRM-Import) · [Next: Commands](Commands)
