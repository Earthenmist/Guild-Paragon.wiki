# Recruitment

Recruitment separates finding candidates from contacting them. Scanning does not itself mean everybody found receives an invitation.

You need guild invite permission. If **Restrict Recruitment tab to officers** is enabled, you also need officer access. Scanning and contacting are started separately with the page's buttons. Review [Recruitment Settings](Recruitment-Settings) before use.

## 1. Prepare your recruitment session

Check the guild's messages, filter, contact mode, anti-spam rules and Do Not Invite list. Use **Manage Filters**, **Manage Templates** and **Review List** to reach the relevant controls.

The contact modes are **Invite**, **Whisper** and **Whisper + Invite**. The default is **Whisper**. Verify the displayed mode before starting the executor.

![Recruitment overview showing the active message, filter, scanner and executor controls](images/recruitment-overview.png)

The Recruitment screen shows the active message, filter, scanner and executor controls.

## 2. Scan for candidates

Press **Start Scan**. When the scanner needs another query, the control becomes **Next Query**, with a countdown when it is not yet available. Use **Stop** to end scanning and **Clear** to clear the scan display.

Queries use Blizzard's /who results, which can be limited, delayed or unavailable. Candidates are screened against settings such as guild membership, filters, invalid zones, cooldowns and safety lists. A scan is not a complete census of all recruitable players.

![Recruitment candidates and skipped results with exclusion reasons and an empty queue](images/recruitment-scan-results.png)

Candidates and skipped results appear separately, with reasons for exclusions. The queue is empty in this example.

## 3. Review the queue

Clicking a candidate adds them to the queue. **Add Visible** adds candidates matching the candidate search, so check that search before using it.

Left-click a queued candidate to preview them; right-click to remove them. Review the resulting queue and remove unwanted entries before execution. **Clear Queue** clears that working queue.

![One queued candidate and the prepared whisper in the executor; personal details redacted](images/recruitment-queue-preview.png)

One candidate is queued, and the executor shows the prepared whisper. Review the message and contact mode before clicking Start Executor.

This screenshot demonstrates preparation, not a completed contact.

## 4. Contact candidates deliberately

**Start Executor** starts actions on queued candidates in the selected mode. This can send real whispers or invitations. It is not a preview button. Check the rendered message and intended recipients before pressing it.

Selecting a candidate for preview does not restrict execution to that person. Review the whole queue before pressing **Start Executor**.

Use **Stop Executor** to stop contacting candidates; **Stop** ends scanning. Contacts remain throttled and protected actions depend on Blizzard's rules. Combat or leaving the world can stop recruitment work.

## Follow-ups and outcomes

Pending contacts and recruitment statistics help track outcomes. Do not read every timeout as an explicit decline: the addon may not have received enough evidence.

![Guild Health Recruitment statistics showing activity, pending contacts and recruiter retention; personal details redacted](images/recruitment-outcomes.png)

Guild Health → Recruitment shows activity, pending contacts and recruiter retention. Personal details are redacted.

Review **Pending Welcomes** when a welcome cannot be sent automatically. A row's **Send** button sends that welcome; it is not just a status acknowledgement.

![Pending Welcomes panel showing no welcomes waiting to be sent](images/recruitment-pending-welcomes.png)

Open Pending Welcomes to review welcomes waiting to be sent. This example shows the empty panel.

---

[Home](Home) · [Previous: Event Log](Event-Log) · [Next: Recruitment Settings](Recruitment-Settings)
