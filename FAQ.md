# Frequently Asked Questions

## Do all guild members need Guild Paragon?

No. You can browse accessible game roster data with your own installation. Sharing Guild Paragon-specific information requires other users of the addon to exchange supported data.

## Is it only for officers?

No. Members can browse profiles and linked characters and edit their supported personal details. Officer tools and sensitive information remain restricted. See [Permissions](Permissions).

## Does it support Classic?

No. This guide and addon target Retail WoW.

## Do I need GRM or Guild Recruiter installed?

No. GRM is only needed when supplying existing data for a deliberate [GRM import](GRM-Import). Guild Paragon runs independently.

## Does it replace Blizzard guild notes?

Guild Paragon's custom notes are separate fields. Companion can use **Custom Notes** or **Custom Officer Notes** as its destination; it does not write Blizzard's protected guild-note fields. See [Companion In-Game Setup](Companion-In-Game-Setup).

## Will it automatically kick members?

No. The [Ban List](Ban-List-and-Do-Not-Invite) stores records, and [Macro Tool](Macro-Tool) builds a macro you review and execute yourself.

## Does scanning contact players?

No. Recruitment scanning collects candidates. Contact begins when you queue candidates and start the executor. Review the queue, message and contact mode before starting; see [Recruitment](Recruitment).

## Why are my Event Log and an officer's log different?

History depends on what was recorded locally or imported. Routine sync does not continuously merge Event Logs, and sensitive entries may be hidden according to access. Manual replacement is covered in [Guild Sync](Guild-Sync).

## Do all officers need the Windows companion?

No. Officers can view a configured guild's Companion settings without local generated data. Applying notes requires the Guild Master and matching local data. Ordinary addon users do not need API credentials.

## Does desktop Sync Now update my notes instantly?

No. The desktop app writes files; WoW loads them at login/reload; Guild Paragon then applies notes manually or through its configured startup auto-apply. A newly created Companion data-addon folder requires restarting WoW and enabling **Guild Paragon Companion Data** before its data can load. See [Companion Overview](Companion-Overview) and [Companion Setup](Companion-Setup).

## Is My Alias shared or backed up with the guild?

No. **My Alias** is a private local profile preference excluded from in-addon guild-data backups. A separate copy of the relevant SavedVariables file, made with WoW closed, can preserve local profile preferences. See [Nicknames and Aliases](Nicknames-and-Aliases) and [Backup and Restore](Backup-and-Restore).

![Profile showing separate Nickname and My Alias fields](images/nicknames-profile-fields.png)

Nickname and My Alias are separate fields. My Alias is a local preference; matching example values do not demonstrate which takes precedence.

## Are backups an online backup service?

No. They are local restore points stored by the addon. Keep separate file backups if you need protection against loss of the whole SavedVariables file.

## Does Guild Health know why someone is inactive?

No. Its signals summarise available records. Check a person's linked characters and circumstances before taking action.

---

[Home](Home) · [Previous: Troubleshooting](Troubleshooting) · [Next: Guild Paragon Companion](Companion-Overview)
