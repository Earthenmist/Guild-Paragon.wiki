# Recruitment Settings

Open **Settings > Recruitment** to prepare the scanner, messages and safeguards before contacting anybody.

The five sub-tabs are **Recruitment Safety**, **Follow-up**, **Message Templates**, **Invalid Zones** and **Filters**.

## Defaults worth checking

| Setting | New-profile default |
| --- | --- |
| Restrict Recruitment tab to officers | Off; guild invite permission is still required |
| Require manual review before invites or messages | Permanently on; the disabled checkbox cannot be switched off |
| Respect blocked invites | On |
| Anti-spam | On, 14 days |
| Pending timeout | 7 days |
| Message delay | 0.5 seconds |
| Executor mode | Whisper |
| Guild welcome / whisper welcome | Off / off |
| GM enforcement and message/filter locks | Off |
| Retail context menus | Off |

Saved settings or guild-master-enforced policy can differ from these defaults. Follow the effective values shown by your client.

![Recruitment Safety showing saved cooldown, executor and guild-master policy settings with enforcement unchecked](images/recruitment-settings-safety.png)

Recruitment Safety controls cooldowns, the default executor mode and guild-master policy. These are saved settings, not new-profile defaults; guild-master enforcement is unchecked in this example.

## Messages and templates

Open **Message Templates**, or use **Manage Templates** from Recruitment. Supported placeholder tokens include `PLAYERNAME`, `GUILDNAME` and `GUILDLINK`.

The rendered preview substitutes the tokens so you can inspect the resulting message. **Message length: … / …** shows the rendered length against the allowed limit. Invalid messages show an error and the length indicator turns red. The editor preview uses an example player name; review the prepared executor message for the actual candidate too.

**Save** stores the template entry; **Use** makes it the active template. Saving is not sending.

**Test Whisper** sends the selected saved template to **your own character**, not a configurable recipient. Save edits before testing so the test uses the updated text.

![Selected saved Message Template showing its message, rendered preview, length indicator and action buttons](images/recruitment-settings-message-templates.png)

Selecting a saved template displays its message, rendered preview, length indicator and action buttons. This example is already active.

## Follow-up

Guild welcome and whisper welcome are separate options under **Follow-up**. Leave them disabled until you have agreed their text and audience with the guild. Follow-up settings remain personal and editable even when the Guild Master enforces recruitment safety settings. Use **Save Follow-up** after editing.

![Follow-up settings with guild welcomes enabled and whisper welcomes disabled](images/recruitment-settings-follow-up.png)

Configure guild-chat and whisper welcomes separately. This example has guild welcomes enabled and whisper welcomes disabled.

## Filters and invalid zones

Open **Filters** before starting a scan and review level, class and race restrictions. **Save** stores the filter entry; **Use** makes it the active filter.

![Selected saved filter for level 90 characters with no class or race restrictions and its action buttons](images/recruitment-settings-filters.png)

Selecting a saved filter displays its criteria and action buttons. This example matches level 90 characters without additional class or race restrictions.

**Invalid Zones** separates two lists:

- **Default Invalid Zone List** is built automatically from the current season's Mythic dungeons/raids, common PvP battlegrounds and arenas, and Delves.
- **Your Invalid Zone List** contains custom entries shared with the guild. These are separate from the automatically built exclusions.

Enter the actual zone name as expected by the game; a made-up spelling will not reliably match.

![Invalid Zones showing automatically built exclusions on the left and an empty custom list on the right](images/recruitment-settings-invalid-zones.png)

The automatically built exclusions appear on the left. Custom exclusions appear on the right; this example has no custom entries.

A filter narrows scanning; it is not permission to ignore the Ban List, Do Not Invite list or contact cooldown.

## Guild Master controls

Under **Recruitment Safety**, the Guild Master can enable **Use these as guild-master defaults**. Enforced safety settings become read-only for non-GMs.

**Lock message templates to guild master** and **Lock filters to guild master** are separate options under enforcement. They control template and filter editing/selection respectively. **Follow-up settings remain personal and editable**; these locks do not make welcome settings read-only.

Shared recruitment policy and safety lists are handled through [Guild Sync](Guild-Sync); do not assume every local template, cooldown or statistic is shared automatically.

---

[Home](Home) · [Previous: Recruitment](Recruitment) · [Next: Ban List and Do Not Invite](Ban-List-and-Do-Not-Invite)
