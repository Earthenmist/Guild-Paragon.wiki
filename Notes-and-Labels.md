# Notes and Labels

Guild Paragon custom notes are separate from Blizzard's public and officer notes. Choosing which columns to display does not copy or replace the underlying notes.

## Choose the right note field

| Field | Purpose |
| --- | --- |
| Blizzard notes | Existing game-managed guild notes |
| Custom Note | Guild Paragon's general custom note, edited by officers |
| Custom Officer Note | Guild Paragon's officer-only custom note |

Select a member in **Roster**, edit the appropriate custom field and press its **Save** button. Custom notes allow up to 150 characters; some accented characters and symbols can reach the storage limit sooner.

General custom-note editing still requires officer access. Officer-only content remains restricted in the UI and sync.

![Profile showing separate Custom Note and Custom Officer Note fields with Save buttons; note contents redacted](images/nicknames-profile-fields.png)

Custom Note and Custom Officer Note are separate fields with their own Save buttons. Note contents are redacted.

Choose the displayed note columns under **Settings > General**, using **Roster note column 1** and **Roster note column 2**.

![General settings showing the two roster note-column selectors](images/installation-version.png)

## Companion-managed notes

When Companion integration owns a destination field, ordinary edits to that field are locked. Applying Companion notes replaces the current text for matched characters in that destination.

Do not disable and re-enable the integration simply to work around a lock: future application can overwrite your manual text again. Agree which field should be managed and read [Companion In-Game Setup](Companion-In-Game-Setup), especially the move/clear warnings.

## Officer labels

Labels let officers apply categories such as “Trial” or “Social” without squeezing them into note text. Use **Manage Labels** from the roster profile or **Settings > Labels** to work with the label system.

- **Create:** Open **Settings > Labels > New**, enter **Label Name**, choose a **Color**, then **Save**.
- **Rename/recolour:** Select an existing label, edit its name or colour, then **Save**.
- **Assign/remove:** Select a roster member, open **Manage Labels**, then use **Add** or **Remove**.
- **Find members:** Enter a label name in the roster search. Search also matches other member information.

Labels are officer information; they are not a member self-description field.

![Label settings showing Label Name, Color, New, Save and Archive controls](images/labels-settings.png)

Select a label to edit its name and colour. Use New to create another label or Archive to retire the selected label.

![Manage Labels showing Add and Remove controls for the selected member](images/labels-member-assignment.png)

Manage Labels shows Remove for assigned labels and Add for available labels.

![Roster search for serious raider with matching member information redacted](images/labels-roster-search.png)

Searching for serious raider finds matching roster entries, including characters assigned that label.

Archive prevents new assignments without deleting the label or its existing assignments. Enable **Show archived**, select the label and press **Unarchive** to make it available again. Archiving does not open a confirmation dialog.

Label changes are shared with eligible officers through [Guild Sync](Guild-Sync). Use [Backup and Restore](Backup-and-Restore) before a broad reorganisation.

---

[Home](Home) · [Previous: Nicknames and Aliases](Nicknames-and-Aliases) · [Next: Guild Health](Guild-Health)
