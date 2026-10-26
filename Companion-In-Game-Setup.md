# Companion: In-Game Setup and Notes

Complete [desktop setup](Companion-Setup) first. This page explains changes to actual Guild Paragon custom notes. It is best done by the Guild Master. Preparation and application need the Guild Master, or an officer the Guild Master has allowed to manage Companion.

## Exact access rules

| Action | Who can do it? |
| --- | --- |
| Start/save initial setup | An officer with matching loaded local data |
| View after setup | Officers, including officers without local companion files |
| Allow officers to manage Companion | Guild Master |
| Disable integration | Guild Master |
| Change saved settings | Guild Master, or allowed officers |
| Prepare existing notes | Guild Master, or allowed officers, with matching local data |
| Apply notes manually or by auto-apply | Guild Master, or allowed officers, with matching local data |

Normal members cannot open Companion settings. Before setup, the setup entry appears only when suitable local data matches the guild. After setup, saved guild configuration can keep the Companion tab visible even without local files.

If an officer performs the initial setup, Guild Sync allows the Guild Master to receive that initial configuration only when the GM has no existing configuration revision, then relay it. Later policy changes come from the Guild Master, or from officers while **Officers can manage Companion** is on. For the simplest first setup, have the Guild Master complete this walkthrough directly.

## Officer access

Some guilds have an officer run Companion for the Guild Master. The Guild Master can tick **Officers can manage Companion** on the Companion page and save. Officers who can view officer notes can then change the saved settings, prepare existing notes and apply notes, including startup auto-apply on their own client. Only the Guild Master can turn this option off or disable Companion. The option is off by default.

## 1. Open setup and check the data

Open **Settings > General**, find **Companion** and press **Set Up Companion**. For an already configured guild, open **Settings > Companion**.

Check the data-ready line, member count, generation time and status. A saved setup line is not proof that fresh local data has loaded.

## 2. Choose the managed note field

Choose **Custom Notes** or **Custom Officer Notes** under **Managed note field**. The initial selection is Custom Notes.

These are Guild Paragon's fields, not Blizzard guild notes. Once setup is enabled, the selected destination is managed by Companion and normal manual editing is locked.

**Applying notes replaces existing text in that destination for matched characters. It does not append the new specialization/item level to your existing note.**

Take a [backup](Backup-and-Restore) and decide where existing text should go before using the write actions.

## 3. Choose fields and order

Use the checkboxes under **Note fields and order** and the adjacent **Up**/**Down** buttons. Available fields are:

Name, Spec, Item Level, Equipped Item Level, Level, Class, Race, Faction, Gender and Achievement Points.

Initial selection is **Spec**, then **Equipped Item Level**. The separator is ` - `, for example `Holy - 300`. Optional values missing from a profile may be omitted. At least one field must be selected.

The note limit is 150 in the implementation's string-length check. Use a short format and inspect long examples in Preview.

**Auto-apply Companion notes after login or reload** starts off for a fresh setup. Leave it off while reviewing existing notes so a later reload does not apply the chosen format before you are ready.

![Configured Companion page with destination, field ordering, conflict summary and existing application result](images/companion-in-game-status.png)

This existing setup uses Custom Notes with Spec followed by Equipped Item Level. Auto-apply Companion notes after login or reload is enabled here; this is a saved setup, not a fresh-setup default. The page also shows its conflict summary and an existing application result.

## 4. Preview, then save the configuration

Press **Preview**. The full preview uses the **currently selected destination and field order**, including unsaved changes. Review current and proposed notes, plus matched, would-change, already-match, missing and blank counts.

![Companion Preview showing current and proposed notes with character names redacted](images/companion-note-preview.png)

Companion Preview compares Current notes with proposed Companion notes. This example has 430 matched characters: three would change and 427 already match, with none missing or blank. Character names are redacted.

**Change** means the proposed note differs from the current note. It can include a lower item level or a different specialization; it does not mean an upgrade. **Preview does not write notes.**

- “Missing” means the generated character could not be matched to this roster.
- “Blank” means the selected fields produced no usable note.
- Characters absent from the generated snapshot are not cleared by normal application.

Close the preview and press **Save Companion Setup**. For later edits, the caption is **Save Companion Settings**.

Saving enables/stores the configuration and destination lock. **It does not immediately write notes.** **Prepare Existing Notes** and **Apply Companion Notes** use the **saved** configuration. Save destination or field-order changes before relying on the preparation counts or applying notes; an unsaved full Preview can describe a different setup.

## 5. Handle existing notes before applying

The **Existing managed-field notes** section uses the saved destination and field order to find matched characters whose existing destination text is non-empty and differs from the generated note. Save any setup changes before relying on these preparation counts.

Choosing **Move existing notes** or **Clear existing notes** selects a preparation mode; the write happens when the Guild Master (or an allowed officer) presses **Prepare Existing Notes**.

| Choice | What Prepare Existing Notes does |
| --- | --- |
| Move existing notes | Appends the old destination text to the other custom-note field when it fits, then clears the managed field |
| Clear existing notes | Clears the conflicting managed-field text without preserving it elsewhere |

**Important: “Move” is not a guarantee that every note is preserved.** If the combined text would exceed the 150-length limit, that row is counted as **would be dropped**. Preparation clears its source text without moving it. Stop if the drop count is not acceptable.

Moving from **Custom Officer Notes** to **Custom Notes** moves sensitive text to the general field. Review its audience before doing that.

The on-page conflict excerpt shows only **one affected row**, followed by a count of additional rows when present. Use the totals and inspect affected profiles; the excerpt is not the full conflict list. The current preparation button begins work directly; do not expect a second typed-confirmation dialog. Selecting a mode alone is not a backup.

You can instead preserve/edit notes yourself before applying. Skipping preparation does not protect old text: application can still replace it.

## 6. Apply and check the result

When the saved format and handling of existing text are correct, press **Apply Companion Notes** as Guild Master or as an allowed officer.

Guild Paragon applies changed, matched notes in small batches. Read the applied/failed summary and Preview again. A successful repeat preview should show fewer or no remaining differences.

The apply action is also a real write, not a preview. It writes normal custom-note updates that eligible clients can receive through Guild Sync. It does not distribute the raw API roster file to every guildmate.

The configured-page image shows the existing last result **1 applied, 0 failed**, while **3 would change** belongs to its current preview. These are separate results and do not demonstrate a newly observed apply cycle.

## Disable

Only the Guild Master can press **Disable Companion**. It disables the integration; it does not restore overwritten notes or undo a move/clear. Existing note text remains. Restore deliberately from a backup if necessary.

Disabling the desktop app, disabling the data addon and disabling guild integration are different actions. See [Everyday Use](Companion-Everyday-Use).

---

[Home](Home) · [Previous: Companion: Installation and First Sync](Companion-Setup) · [Next: Companion: Everyday Use](Companion-Everyday-Use)
