# Event Log

The **Event Log** records supported guild changes observed or imported by Guild Paragon, including joins, departures, rank changes, notes, nickname and alt changes, birthdays, labels and other tracked events.

It is guild history, not a searchable archive of guild-chat messages.

## Find an event

1. Open **Event Log**.
2. Enter a search and adjust the event-type filters.
3. **Check All** selects every available event-type filter; **Clear All** deselects them. Neither deletes history.
4. Review the time, event and member details.

Sensitive entry types require officer access. Members may see fewer entries than officers. Numbered lines and category colours start enabled; chat output preferences are separate.

![Event Log filters showing 305 matching entries; personal names and dates redacted](images/event-log-filters.png)

Event-type filters narrow the displayed history. This example shows 305 matching entries; personal names and dates are redacted.

## Export visible results

Officers can use **Export Visible** to copy the filtered results. Check filters before exporting, and protect any officer information in the copied text.

Filtering the display does not erase history.

## Remove entries carefully

Removal controls require officer access.

- Right-click a row and choose **Remove Event Line** to request removal of that entry. The same menu has **Show in Roster** for entries about a member.
- **Clear Visible** requests removal of all entries matching the current search and filters, including matching entries beyond the screen.
- **Clear Lines** uses **From/To** line numbers in the filtered results. **Confirm Clear** opens its confirmation.

Each removal dialog offers **Remove** and **Cancel**. History changes only after confirming **Remove**.

Take a backup before broad cleanup. Maintenance commands also have dry-run forms; see [Commands](Commands). Do not run a command ending in `confirm` until you have read its dry-run result.

![Clear Visible confirmation asking to remove 305 matching Event Log entries, with Remove and Cancel buttons](images/event-log-clear-confirmation.png)

Clear Visible asks for confirmation before removing all matching entries, including those off-screen. Cancel leaves the history unchanged.

## Sharing history

Routine Guild Sync does **not** continually merge Event Log entries. **Guild Sync > Replace Event Log** requests a manual replacement, and large logs can take 30 minutes or longer.

Replacement is not the same as adding a few missing rows: read [Guild Sync](Guild-Sync) before using it. A new installation or a period when nobody recorded events can leave gaps.

For incorrect imported dates, use the GRM date-cleanup dry run only after reading [GRM Import](GRM-Import) and [Commands](Commands).

---

[Home](Home) · [Previous: Upcoming Dates](Upcoming-Dates) · [Next: Recruitment](Recruitment)
