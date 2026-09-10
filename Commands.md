# Commands

Type commands in WoW chat. `/guildparagon` is an alias for `/gp`. The in-game **Help** list filters restricted commands by your access.

![Help diagnostics and commands available to the current character](images/commands-help-overview.png)

Help displays diagnostics and commands available to your access level. Clicking a command places it in chat; pressing Enter runs it.

The `/gp fulllog` description in this Help screenshot reflects older wording; its bootstrap path is currently disabled. Use **Guild Sync → Replace Event Log** for manual replacement.

## Everyday and diagnostic commands

| Command | Result |
| --- | --- |
| `/gp` | Open or close the window |
| `/guildparagon` | Open or close the window |
| `/gp roster` | Print a compact roster summary |
| `/gp log [count]` | Print newest Event Log entries; default 15 |
| `/gp scan` | Request a roster scan |
| `/gp housingscan` | Scan guild House Finder subdivisions |
| `/gp housingdebug` | Print the last housing scan summary and unmatched owner samples |
| `/gp perf` | Print performance/memory and data-pressure diagnostics |
| `/gp minimap` | Toggle the minimap button |
| `/gp chatpreview CharacterName` | Print a local example of a roster member's chat hint; does not send a guild message |

## Legacy full-log command

`/gp fulllog` is a legacy full-log bootstrap command and is currently disabled. For manual replacement, use **Guild Sync → Replace Event Log**. Read [Guild Sync](Guild-Sync) for the replacement warning, backup advice and confirmation steps.

## Maintenance commands

The forms shown below are **dry runs**. Adding a space and `confirm` applies the described changes directly; do not expect another confirmation dialog.

| Dry-run command | Confirmed effect | Access |
| --- | --- | --- |
| `/gp cleanuplog` | Remove suspicious mass Event Log batches identified by the report | Officer |
| `/gp trimlog` | Remove oldest entries above the configured retention target for the current guild; default **50,000** | Officer |
| `/gp fixgrmlogdates` | Correct supported imported GRM log dates into Guild Paragon timestamps | Officer |
| `/gp normalizejoindates` | Convert supported Joined/Rejoined DD-MM-YY custom-note tags to YYYY-MM-DD | Officer |
| `/gp migratejoindates` | Pull legacy note dates into Guild Paragon's join-date field | Guild Master |
| `/gp stripjoindatenotes` | Remove Joined:/Rejoined: tags while retaining other note text | Guild Master |
| `/gp importgrm` | Wipe current-guild Guild Paragon data and import from GRM | Guild Master |

Take a backup, run the dry run, and read its proposed changes before using `confirm`. These are targeted maintenance tools, not a list to run after installing.

![Lower Help command list with maintenance dry runs and confirmed forms](images/commands-help-maintenance.png)

The lower command list includes maintenance dry runs and their confirmed forms. Commands ending in confirm apply changes.

The `/gp fulllog` description in this Help screenshot reflects older wording; its bootstrap path is currently disabled. Use **Guild Sync → Replace Event Log** for manual replacement.

![Trim dry-run chat result showing no cleanup needed](images/commands-trimlog-dry-run.png)

The trim dry run reports that no cleanup is needed: 6,118 entries are below the 50,000-entry retention target.

## WoW reload

`/reload` is a WoW command, not a Guild Paragon sync command. It reloads addons and is how an existing session loads a newly generated Companion snapshot. It does not tell the desktop companion to fetch data.

For a newly created Companion data-addon folder, restart WoW first and enable that addon. See [Companion Setup](Companion-Setup).

---

[Home](Home) · [Previous: Settings](Settings) · [Next: Troubleshooting](Troubleshooting)
