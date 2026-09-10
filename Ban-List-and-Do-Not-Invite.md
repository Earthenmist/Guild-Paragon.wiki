# Ban List and Do Not Invite

The Ban List records guild safety decisions. Recruitment's Do Not Invite list prevents unwanted recruitment contact. They are related safeguards, but separate records.

## Ban List

Open **Ban List** as an officer. Select an existing record or press **New**, then enter **Name**, **Ban Date** in **YYYY-MM-DD** format and **Reason Banned:**. Press **Save** after reviewing the character identity.

Use a realm-qualified name when needed to distinguish characters. Keep reasons factual and useful to your officers.

Adding a ban record does **not** kick a guild member. The page records the decision; removal from the guild is a separate action.

![Selected ban showing stored details and Remove Ban; personal details and recorded reason redacted](images/ban-list-details.png)

Selecting a ban displays its stored details and the Remove Ban control. Personal details and the recorded reason are redacted.

**Remove Ban** opens a confirmation with **Remove** and **Cancel**. Check the identity, then confirm **Remove** only if you intend to delete the stored ban entry. **Cancel** leaves it unchanged. Removing the ban does not necessarily remove a separate recruitment Do Not Invite entry.

## Do Not Invite (Recruitment)

The same tab includes **Do Not Invite (Recruitment)**. Use **New**, fill in **Name** and **Reason**, then **Save**. For an editable entry, **Remove** opens a confirmation with **Remove** and **Cancel**. Confirm **Remove** only if contact is appropriate again; **Cancel** leaves the entry unchanged.

**Recruitment → Review List** opens the **Ban List** tab; it is not a separate review panel.

![Recruitment overview with the Review List button in the Do Not Invite section](images/recruitment-overview.png)

The Do Not Invite list can also show read-only entries originating from bans or automatic anti-spam history. Ban-derived entries are managed through **Ban List**; anti-spam entries expire with their configured cooldown. Their **Save** and **Remove** controls are disabled.

A person asking not to be contacted should stay excluded even if a normal anti-spam cooldown has expired.

![Read-only On Ban List exclusion with Save and Remove disabled; personal details redacted](images/do-not-invite-ban-entry.png)

An entry marked On Ban List is read-only here. Manage its underlying record in the Ban List section.

![Selected automatic anti-spam exclusion with Save and Remove disabled; personal details redacted](images/do-not-invite-antispam-entry.png)

Anti-spam entries are managed automatically and expire after the configured cooldown. Save and Remove are disabled for the selected entry.

## After a kick or a rejoin

The post-kick review helps officers decide whether to add safety records after a removal. A banned character returning can generate a warning. Neither a warning nor a saved ban should be mistaken for an automatic kick.

The post-kick options are:

- **Add kicked character to Ban List**
- **Also add linked characters to Ban List**
- **Build kick macro for linked characters**

Review the choices, then use **Confirm** or **Skip**. The linked-ban option applies when adding the kicked character’s ban. These options create Ban List records or prepare a macro; they do not create a separate manual Do Not Invite record or immediately execute the linked-character kicks. Review [Macro Tool](Macro-Tool) before executing a prepared macro.

Ban and Do Not Invite records can be shared with eligible clients through [Guild Sync](Guild-Sync). Local anti-spam contact history is a different mechanism; removing a safety record does not mean all other contact checks are satisfied.

---

[Home](Home) · [Previous: Recruitment Settings](Recruitment-Settings) · [Next: Guild Sync](Guild-Sync)
