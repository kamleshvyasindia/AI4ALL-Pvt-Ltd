# Phase 9: Weekly routine (draft for your review)

Date: 12 Dec 2026. Status: approved by owner, 12 Dec 2026. Answers: Monday 10:00 with the owner as reviewer; option b (playbook set to Active, first run Monday 14 Dec 2026); monthly tracker check yes.

The checks are already written: the playbook "Brain lint (AI4ALL weekly health check)" has 12 checks, from forbidden data to Session Log rows left Open ([link](https://app.notion.com/p/434827c210b88181abb1e82b486614bc)). The Claude Code skill `ai4all-brain-lint` loads it. Phase 9 only decides **when it runs, who reads it, and what happens next**.

## 1. The weekly lint

| Item | Proposal | Your choice |
|---|---|---|
| Day and time | Monday, 10:00 IST, before the week's proposal work starts | |
| Where it runs | Claude Code, in the `AI4ALL Pvt Ltd` folder, default (ask) mode | |
| How it starts | You type "lint the brain". Not scheduled at first (see section 4) | |
| Who reads the report | You (owner) | |
| Time needed | About 15 minutes: 5 for the run, 10 to decide on fixes | |

**What happens on the day:**
1. Open a new Claude Code session and type "lint the brain".
2. Claude reads START HERE and the playbook, runs the 12 checks, and reports in chat. It changes nothing.
3. You say which fixes to make, for example "fix 2 and 5, leave the rest".
4. Claude makes only those fixes, reads each entry back, and adds one Session Log row ("Weekly brain lint", counts per check).
5. Anything you want to think about stays in that row as the Next step, with Status Open.

**Rules for the run:**
- Never delete, archive, or mark anything Confirmed. Only you confirm.
- Never put a forbidden value (bank, PAN, GSTIN and so on) in the report or the log. Give the link only.
- If Notion can't be reached, stop and say so. Don't lint from memory.

## 2. Other standing routines

| Routine | When | Who |
|---|---|---|
| Rerun the trap test (phase8-trap-test.md, all 8 questions, Claude Code) | After every change to START HERE, a database's structure, or the locks in settings.json | Owner runs it, Claude scores it |
| Growing the brain | Any time. Agents add proposals as Knowledge entries with Type Decision, Status Open, Confidence Unverified. The Monday lint lists them (check 4) | Owner approves or rejects |
| Yearly review of pricing and CTC Norms | Every December, flagged by check 2 | Owner |
| Monthly tracker check | First Monday of the month, in the same session as the lint. Claude compares project codes and statuses in Notion with the Master Tracker sheet, and reports any mismatch. The tracker wins | Owner |

## 3. Before the first real run

The playbook is still **Draft (v0.1)**. The skill will ask whether to treat the run as a test. Two options:
- **a. Recommended:** run it once now on the dummy data as a test. If the report is useful, set the playbook to Active (your yes; Claude changes the Status field only).
- b. Set it to Active first, then run it on Monday.

A run today should find at least these items. That makes it a useful check of the lint itself:
- 10 Decisions and the Phase 7 rows still Unverified, 4 of them marked "Agent's guess, to confirm" (check 4)
- 6 playbooks still Draft (check 11, only after 30 days, so not flagged yet)
- 2 Session Log rows Open (check 12, only after 7 days, so not flagged yet)
- 3 Recommendations not yet a deal (check 10)
- 1 Open commitment with no due date (check 8 can't place it, so the lint should note the missing date)

## 4. Scheduling it later (optional, not now)

Once 3 or 4 manual runs have gone well, the lint could start itself:
- **Local scheduled task** in Claude Code: runs on this Mac on Mondays while it's awake, and the report waits for you. The fix step still needs you.
- **Cloud schedule:** runs even when the Mac is off, but needs the Notion connector set up in the cloud and gives less control. Not recommended for the brain yet.

Either one is a schedule change and needs your yes. The report-only part is safe to run unattended. Fixes never run unattended.

## 5. What goes into brain-design.md once you agree

- Weekly lint: Monday 10:00 IST in Claude Code, reviewed by the owner
- Trap test rerun after every structure change
- Growing the brain: proposals go in as Open, Unverified decisions; the owner approves
- Phase 9 ticked

## Questions for you

1. Is Monday 10:00 right, and are you the reviewer?
2. Test run now (option a) or straight to Active (option b)?
3. Do you want the monthly tracker check?
