# Macro Tool

Macro Tool prepares a visible WoW macro named **Paragon_Tool**. You press the macro yourself to perform the guild action.

You need officer access to use the tool and Blizzard's permission for the selected action. A macro preview is not approval to remove or change the rank of everyone listed.

## Build a rule

1. Open **Macro Tool**.
2. Use **Pick**, or enter a saved rule name and press **Load**, or start a new rule.
3. Choose **Kick**, **Promote**, **Demote** or **Special**. Promote/demote actions need a **Target Rank**.
4. Review **Apply Rules To**, **Activity**, **Ranks**, **Level**, **Require Text Match** and **Ignore Rule With Text Match**.
5. Inspect the preview and its reason for including each player.

![Loaded Kick rule with five selected matches and proposed macro commands; character names redacted](images/macro-tool-rule-preview.png)

A loaded Kick rule shows five selected matches and their proposed macro commands. This example shows a preview; no macro batches have run this session.

Offline days, rank days and recent activity can have different meanings. Review linked mains/alts before treating an inactive character as an inactive person. Protected ranks and unsafe rank moves are skipped.

### Special rules for linked alts

**Special** adjusts linked alts using criteria based on their main, including the main's rank and activity. Choose an **Alt Target Rank**, or enable **Move alts to same rank as main**. Enable **Disable demote option; only promote alts** if the rule should only raise alts' ranks. Review each proposed move and its reason before building the macro.

![Special rule targeting Officer Alts with no queued matches](images/macro-tool-special-rule.png)

Special rules use main-character criteria to determine linked-alt rank changes. This example targets Officer Alts and has no queued matches.

## Select and execute

**Executing a kick removes a guild member; promotion/demotion changes their rank.** Review every selected player before proceeding.

1. Use individual checks, **Select All** or **Clear Selection** to choose the intended set.
2. Review the current preview row and execution queue, then press **Build Macro**. Checked rows are used when present. With nothing checked, it can continue the remaining execution queue; if no execution queue remains, it can use the current preview row. Unchecked rows do not always prevent building.
3. Read the **Current Macro** text.
4. Press **Paragon_Tool** on an action bar, or its assigned shortcut.
5. Read the queue status and execution hint after each press. An armed batch shows its action count and remaining steps; the hint can say **Guild Paragon will arm the next step automatically**. Review the updated macro before pressing its shortcut again. If the hint says **Build Macro will arm the next batch from the remaining queue**, press **Build Macro**, review the new text, then execute it. Large selections are split into batches; continue only while the remaining actions are intended.

**Build Macro** prepares the macro; it does not itself execute the guild action.

### Clearing selections, macros and rules

| Control | What it clears |
| --- | --- |
| **Clear Selection** | The row checkboxes. |
| **Clear Macro** | The armed macro contents and execution queue. |
| **Clear All** | The armed macro contents, execution queue and row selections, and resets the working rule. |

**Clearing checkboxes alone does not disarm an already-built macro.** Use **Clear Macro** to clear its contents and execution queue before preparing a different action.

## Keyboard shortcut and saved rules

Choose **Keybindings** and find **Execute Macro Tool batch** under **Guild Paragon** in Blizzard Keybindings. Blizzard manages key conflicts and account/character bindings. Build the macro again after returning from Keybindings before running it.

**Save Rule** stores reusable rules; eligible officer clients can share them through Guild Sync. Review a received rule before executing it.

![Pick menu grouping saved rules by action](images/macro-tool-saved-rules.png)

Pick groups saved rules under Kick, Promote, Demote and Special.

Macro building, clearing and binding are unavailable in combat. Per-player **Macro Rules** and ignore flags can help exclude people from future selections; check them when a player is unexpectedly absent from the preview.

---

[Home](Home) · [Previous: Guild Sync](Guild-Sync) · [Next: Backup and Restore](Backup-and-Restore)
