# Troubleshooting

Start with the least disruptive check. Do not delete SavedVariables or use an import/restore command just to see whether it helps.

## The addon does not open

Check the **Retail** AddOns list, enable Guild Paragon and verify the installation path in [Installation](Installation). Try `/gp` or `/guildparagon`. If the minimap icon is hidden, use the Addon Compartment or command.

If the window disappears when combat starts, check **Settings → General → Hide Guild Paragon in combat**, which is enabled by default.

## A page or button is missing

Check [Permissions](Permissions). Recruitment requires invite permission. The optional **Restrict Recruitment tab to officers** setting can also limit access; see [Recruitment Settings](Recruitment-Settings). Officer access is based on officer-note capabilities, not a rank's displayed name. Companion setup also depends on the guild's saved configuration and matching data.

A missing or disabled action can be a normal protection while data or permission is unavailable.

## Roster information is missing or old

Allow login/zone loading to finish and request `/gp scan`. Clear the roster search box and check **Online Only**, **Untagged Only** and **Roster Audit** filters; they can narrow the list together. Return to ordinary open-world play if the problem began during combat or an instance.

A protected value is not an empty record. Guild Paragon may retain its last accessible value instead of replacing it with unreliable data.

## Sync seems stuck

Use [Guild Sync](Guild-Sync) to distinguish a busy peer, an age-based offline hint and a large Event Log replacement. Record both client versions and the status text. Repeatedly clicking Sync Now can make diagnosis harder.

## Notes or names keep changing

Check whether the field is Companion-managed, whether a personal alias changes the local name display, and whether a newer shared record arrived. A personal alias does not overwrite the shared nickname; see [Nicknames and Aliases](Nicknames-and-Aliases). Restored old data can also be superseded by peers.

## Report a problem

Find the Guild Paragon version in the **Settings** header; the approved General settings image below shows its location.

![General settings with the addon version in the Settings header](images/installation-version.png)

Open **Help** for memory estimates and stored-data counts. Include relevant `/gp perf`, housing or sync diagnostics when requested.

![Help diagnostics showing memory estimates and stored-data counts](images/commands-help-overview.png)

Help shows memory estimates and stored-data counts. These figures describe this session and are not performance targets.

Copy this template and fill in the details. Crop and anonymise screenshots, removing private notes, credentials and other people's personal details.

```yaml
Guild Paragon version:
WoW Retail version:
Page or feature:
Steps to reproduce:
Expected result:
Actual result / exact error:
Context: combat, instance, housing, zoning or reload
Relevant diagnostics:
Anonymised screenshot:
```

For desktop API errors, skipped profiles or generated files, use [Companion Troubleshooting](Companion-Troubleshooting). For destructive recovery, read [Backup and Restore](Backup-and-Restore) first.

---

[Home](Home) · [Previous: Commands](Commands) · [Next: Frequently Asked Questions](FAQ)
