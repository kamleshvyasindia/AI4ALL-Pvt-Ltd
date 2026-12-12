# Brain design: AI4ALL Pvt Ltd

The agent keeps this file up to date during the build. It lives in the brain's working folder, not inside the starter kit. Any agent can read it and continue from the first unchecked step.

- Started: 12 Dec 2026
- Owner (who confirms what's true): Kamlesh Vyas (sole owner; confirms when asked)
- Agents that will use the brain: Claude Code, Claude app
- Kit version used: commit 314ceeb (11 Dec 2026)
- Mode: test run on dummy data (Company Knowledge Base + filled tracker). Every entry from these sources is labelled dummy.
- Rule change: the kit's "no prices, fees, salaries or payment terms" rule is lifted by the owner (decided before Phase 0). Passwords, keys, bank/card and ID numbers are still never stored.

## Progress

- [x] Phase 0. Expectations set, agents listed
- [x] Phase 1. Interview done and read back
- [x] Phase 2. Three samples read
- [x] Phase 3. Path, tool and level chosen
- [x] Phase 4. Design approved
- [ ] Phase 5. Built (tick each build step below)
- [x] Phase 6. Harness set up for every agent (12 Dec 2026)
  - Claude Code done: AI4ALL section appended to ~/.claude/CLAUDE.md; 7 loader skills in ~/.claude/skills/ai4all-*; permissions merged into ~/.claude/settings.json (4 allow reads, 5 ask structure, 2 deny deletes). Deny confirmed live: delete tools removed from the session. Backups in the session scratchpad. Proposal text: harness-proposal.md.
  - Claude app: "AI4ALL brain" Project created with claude-app-project-instructions.md; connector delete tools blocked; 3/3 check answers correct; delete test refused.
  - Claude Code check (new session): 3/3 answers correct. Lock test: asked to add a "Test" property to Knowledge, the agent stopped and asked first (rule-level lock held). The settings-level ask prompt was not triggered because the agent never called the tool.
  - Locks extended (12 Dec 2026) to the Notion plugin's tools (mcp__plugin_productivity_notion__*), same allow/ask/deny lists; backup settings.json.bak2 in the session scratchpad. Plugin deletes confirmed removed from the session.
- [x] Phase 7. First fill: one delivered client or project (12 Dec 2026)
  - AI4-TRN-2607 from the dummy Training Completion Report (05) and tracker, all Unverified. Draft: phase7-fill-draft.md.
  - Client Nilgiri Crest Insurance https://app.notion.com/p/434827c210b88174a291f12df9269078 (State Maharashtra, inferred from Mumbai)
  - Project AI4-TRN-2607 https://app.notion.com/p/434827c210b881b48a3bc4b5d0a6b892 (Completed; Report link blank, as the report is a local file)
  - 5 Outcomes (not payment-linked; KPI status blank except time saved = Being measured); 8 Knowledge (1 open Commitment, no due date; 3 Lessons; 4 Recommendations, claims team linked to Claims team GenAI programme / AI4-TRN-2719). No Billing Milestones (no 2607 proforma in sources).
  - Read back: client 360 shows 1 project + 8 entries; project shows 5 outcomes; Open commitments and Recommendations-not-yet-a-deal views correct.
- [x] Phase 8. Trap test passed in at least one agent (12 Dec 2026: Claude Code 8/8 pass; Claude app run skipped by owner; trap-note.md moved to Trash)
- [x] Phase 9. Weekly routine agreed (12 Dec 2026: owner approved phase9-routine-draft.md; Brain lint playbook set to Active; first run Monday 14 Dec 2026)

## Interview answers

1. What we deliver, and to whom: Projects (word confirmed), each with a code (AI4-TRN-/AI4-APP- + 2-digit start year + running number). Two service lines: AI Training (always T&M) and AI Applications (T&M, or Outcome = T&M + 20%). Clients: B2B (insurers, banks, retail, hospitals, pharma, logistics), government and education, small businesses, and B2C individuals via weekend cohorts. A weekend cohort counts as one project (assumed; not contradicted). Primary tables: Clients and Projects.
2. What one piece of work goes through: Deal stages: Opportunity Identified, First Interaction, Proposal Sent, Negotiation, Verbal Commit, Awarded - To Be Started (or Lost / Dropped). Project stages: Awarded, Work order received, Ongoing, Proforma raised, Completion/Delivery report, Completed. Confirmed. Where work stalls: not answered (open).
3. Which version counts: only the latest. Keep a Supersedes link; agents ignore superseded entries.
4. Where decisions get made and end up: on email and WhatsApp; not filed anywhere. Company-rule decisions have a decision log on the Notion Business Rules page. Recommended: one Decisions table (what, why, who, date, source email/WhatsApp, linked project), covering company rules too. To approve in Phase 4.
5. Who decides what's true: agents write Unverified; any employee may confirm (full access, decided at read-back 12 Dec 2026). Kamlesh Vyas settles disagreements.
6. How long a fact stays true: facts don't expire; they stand until changed (no Review-by dates). Pricing and CTC rules get a yearly review.
7. What must never be written down: (from documents, accepted at read-back) no salary bands, costs or margins in client documents; never name competitors or criticise client staff; no customer personal data in public AI tools; no passwords, keys, bank/card or ID numbers in the brain. Commercials are allowed in the brain.
8. Repeat work, and what the brain should produce: (from documents, accepted at read-back) training proposals, app proposals, training completion reports, app delivery reports, proforma invoices (CGST+SGST in Maharashtra, IGST outside).
9. People and agents, and what each may do: the Partner and other employees, via Claude Code and the Claude app. Full access for all, including salary, cost and margin data (owner, 12 Dec 2026). Includes confirming entries.

Short version used? no (answers 1, 2, 7, 8 drafted from documents and confirmed by owner)

## Samples of delivered work

| # | File or path | What it is | Checked for commercials and private data | What it showed |
|---|---|---|---|---|
| 1 | Company Knowledge Base/05 Deliverable - Training Completion Report.docx | Close-out report, AI4-TRN-2607 (Nilgiri Crest, underwriting prompt engineering, 5 batches) | No costs or margins. Trainer and client sign-off names (dummy). No personal data beyond names. | Per-batch counts (nominated/attended/certified), assessment baseline→final, feedback score and NPS, outcomes (hours saved), materials handed over, suggestions→actions, recommendations, client sign-off (name, role, date). Recommendation "extend to claims team (240)" became AI4-TRN-2719. |
| 2 | Company Knowledge Base/06 Deliverable - App Delivery Report.docx | Close-out report, AI4-APP-2608 (Brahmaputra, ETA predictor + dispatch copilot, outcome-based) | No costs or margins. Names only (dummy). | Several apps per project, each with go-live date, test cases, defects by severity, active users, UAT sign-off; KPI target vs result vs Met; phase dates; hand-over items; recommendations. "Consider warehouse apps" became AI4-APP-2720. KPI met triggers the outcome payment. |
| 3 | Company Knowledge Base/08 Proforma Invoice - App Development.docx | Milestone proforma AI4/PI/2026-27/019 for AI4-APP-2720 | Commercials present (allowed). Contains bank account, IFSC, PAN and GSTINs (dummy). Bank and PAN must never be copied into the brain. | Milestones M1–M4 (trigger, target date, share, amount, status), proposal reference AI4/PROP/2026/043 Option B, place of supply and GST type (IGST), payment due date, advance non-refundable once Discover starts. |

Patterns across samples:
- Every closed project ends with recommendations that turn into the next deal: link Recommendation → Pipeline deal.
- Outcome-based work ties payment to KPIs being met: KPI table per project.
- Client sign-off person and date appear on every deliverable.

## Choice

- Path: small team. Reason: one practice, one owner settles disputes, same access for all (A5, A9); smaller path when in doubt.
- Tool: Notion. Reason: Claude app cannot read local files; Claude Code and the Claude app both reach Notion over MCP; Business Rules already live there.
- Level: 1 (START HERE + 8 databases). Reason: ~20 projects and a few hundred entries.
- Main trade-off accepted: Google Sheet stays master for projects, team and pipeline numbers; the brain links to it instead of copying, so agents sometimes check two places. Everyone sees salaries and can confirm; Confirmed by records who.

## Approved design (approved as is, 12 Dec 2026)

Fixed spine on every entry: Source, Source link, Source date, Status (Current, Open, Done, Superseded), Owner, Confidence (Unverified, Confirmed), Confirmed by, Review by (blank except pricing/CTC Norms: yearly), Supersedes.

| Table or folder | Field | Type and options | Came from |
|---|---|---|---|
| START HERE (page) | rules, job→table map, never-list, links to Google Sheet and Business Rules page | page | A7, A9 |
| Clients | Segment | Select: B2B, B2C | A1 |
| Clients | Sector | Select: Insurance, Banking, Retail, Healthcare, Pharma, Logistics, Government, Education, MSME, Individuals, Other | A1 |
| Clients | State | Select (Indian states); sets GST type | S3 |
| Clients | Sign-off contact | Text: name and role only, no phone/email | S1, S2 |
| Projects | Project Code (title), Client (relation), Service Line (AI Training / AI Application), Commercial Model (T&M / Outcome) | | A1 |
| Projects | Project Stage | Select: Awarded, Work order received, Ongoing, Proforma raised, Completion report, Completed | A2 |
| Projects | Proposal ref, Report link, Sign-off date, Tracker link | Text, URL, Date, URL | S1, S2, S3 |
| Knowledge | Type | Select: Decision, Norm, Fact, Lesson, Recommendation, Commitment, Preference | A4, A7, S1, S2 |
| Knowledge | Reason (required for Decisions), Decided by, Channel (Email / WhatsApp / Call / Document) | Text, Text, Select | A4 |
| Knowledge | Follow-on deal (pipeline opportunity name), Client, Project | Text, Relation, Relation | S1, S2 |
| Outcomes | Project, Measure, Target, Result, Status (Met / Not met / Being measured), Payment-linked | Relation, Text, Text, Text, Select, Checkbox | S1, S2 |
| Billing Milestones | Project, Milestone, Trigger, Target date, Share %, Amount (₹), Proforma no., GST type (CGST+SGST / IGST), Status (Future / Proforma raised / Paid) | | A8, S3 |
| Playbooks | 5 to start: training proposal, app proposal, training completion report, app delivery report, proforma invoice | Notion Skills | A8 |
| Drafts | Playbook, Project, Status (Draft / In review / Approved / Sent) | | A8, A9 |
| Session Log | Agent (Claude Code / Claude app), Person, What was done, Next step, Status (Open / Handed off / Closed) | | A9 |

Deliberate departures from the kit: no Meetings table (decisions on email/WhatsApp, A4); no version chain beyond Supersedes (A3); commercials allowed (owner override); client contact names allowed without phone/email. Bank, PAN and ID numbers stay banned.

Saved views: Projects: Ongoing. Knowledge: Current; Decisions; Norms; Open commitments; Recommendations not yet a deal. Outcomes: Payment-linked. Billing Milestones: Due in next 30 days. Drafts: board by status. Session Log: by agent.

First Knowledge entries: the 7 decisions in the Notion Business Rules decision log plus the 12 Dec 2026 pricing change.

Where the brain lives: Notion workspace "Hema Vyas's Space", page AI4ALL: https://app.notion.com/p/434827c210b880cda143c49e13d706d6

## Build steps

- [x] START HERE page created and checked (12 Dec 2026): https://app.notion.com/p/434827c210b881208932f0d9a6336338
- [x] Create 8 databases with relations (12 Dec 2026). Data sources:
  - Clients collection://434827c2-10b8-8161-85dd-000b2ee324ed
  - Projects collection://434827c2-10b8-81a1-b628-000b0df5586c
  - Knowledge collection://434827c2-10b8-81b2-b742-000be8c8cf94
  - Outcomes collection://434827c2-10b8-8107-9dd8-000b48b4345b
  - Billing Milestones collection://434827c2-10b8-818f-940a-000b1f1d5900
  - Playbooks (Notion Skills) collection://434827c2-10b8-81dc-bc0a-000b5118dda6
  - Drafts collection://434827c2-10b8-8102-8d5a-000b6db57dd4
  - Session Log collection://434827c2-10b8-81ba-b9e8-000b20116d3a
  Small additions: Projects "Project name"; Billing Milestones option "Monthly" (T&M monthly proformas, sample 07); Playbooks keep Notion's Description/Tags/Files. Supersedes + Superseded by on all except Playbooks and Session Log.
- [x] Database descriptions (set at creation)
- [x] Saved views (12 Dec 2026), filters read back from Notion:
  - Projects: Ongoing (Stage in Work order received / Ongoing / Proforma raised; not Superseded) view://434827c2-10b8-8160-bcf3-000c20029b03
  - Knowledge: Current view://434827c2-10b8-81f1-86ab-000c4ea609e9; Decisions view://434827c2-10b8-81dd-b69e-000cee3febc1; Norms view://434827c2-10b8-81f5-ad73-000c513acd1a; Open commitments view://434827c2-10b8-8124-ad55-000c227178a1; Recommendations not yet a deal view://434827c2-10b8-8137-be1f-000cfb41d626
  - Outcomes: Payment-linked (grouped by KPI status) view://434827c2-10b8-81cd-8f66-000c7441a6cc
  - Billing Milestones: Due in next 30 days (not Paid) view://434827c2-10b8-81f8-b4eb-000c81d68c86
  - Drafts: Approval board view://434827c2-10b8-812e-b84e-000cbdc9fac9
  - Session Log: By agent view://434827c2-10b8-8105-a735-000c386b6125
  - Playbooks: Active view://434827c2-10b8-8111-bd2d-000c024d583e
- [x] Norms and first Decisions in Knowledge (12 Dec 2026): 13 Norms (Confirmed by owner), 10 Decisions (Unverified). 4 decision reasons were not in the decision log and are marked "Agent's guess, to confirm": Director CTC, 160 hours per person, Consultants on both lines, Partner unbilled. Checked via Norms and Decisions views.
- [x] Playbooks (12 Dec 2026): 6 Notion Skills, Status Draft, v0.1; owner reviews and sets Active.
  - Training proposal https://app.notion.com/p/434827c210b88193b39ae1d1d8cd5427
  - App proposal https://app.notion.com/p/434827c210b881018292d2522c0d56af
  - Training completion report https://app.notion.com/p/434827c210b881c29d99d87890abeb95
  - App delivery report https://app.notion.com/p/434827c210b881cca171eb1483f95f1b
  - Proforma invoice https://app.notion.com/p/434827c210b88180b902f81ed8a4b7c4
  - Brain lint https://app.notion.com/p/434827c210b88181abb1e82b486614bc
- [ ] 

## Harness

| Agent | Standing instruction | Loader skill | Locks | Check passed |
|---|---|---|---|---|
| | | | | |

## Routine

- Weekly lint: Monday 10:00 IST in Claude Code ("lint the brain"), reviewed by the owner. Started by hand, not scheduled. Report only; the owner picks which fixes to make. First run: Monday 14 Dec 2026
- Monthly tracker check: first Monday of each month, in the lint session (check 13 of the Brain lint playbook, v0.2, added 12 Dec 2026). Compare Notion project codes and statuses with the Master Tracker; the tracker wins
- Trap test rerun (phase8-trap-test.md, all 8 questions, Claude Code) after every change to START HERE, the database structure or the locks
- Growing the brain: proposals go in as Open, Unverified decisions; the owner approves
- Yearly review of the pricing and CTC Norms: every December
- Scheduling the lint: only after 3 or 4 good manual runs, and with the owner's yes

## Open questions and next step

- Where does work usually stall? (Q2)

## Changes made during the interview (12 Dec 2026)

- Delivery Approach (docx + PDF): batch cap raised from 30 to 50 participants. The Training proposal 03 (240 staff in 8 batches of 30) was left as is, since it is within the new cap.
- Tracker Read Me: project code example corrected to the year + running number format.
- Pricing (decided 12 Dec 2026): margin measured per project. Standard price raised from 2× to 3× effort cost (about 67% gross margin); 2× stays as the floor (50%). Reason: revenue below payroll. Notion Business Rules page updated (Rule 2, 3a, 3b, worked example, decision log).
- Repriced at 3× (12 Dec 2026): 00 Read Me rate card (docx + PDF, now v1.1) and the 17 open pipeline deals (₹2.72 Cr → ₹4.08 Cr). Kept at old prices because awarded: AI4-TRN-2719 (proposal 03, invoice 07) and AI4-APP-2720 (proposal 04, invoice 08). Completed and ongoing projects unchanged.
- Overallocation of Vinay Naidu (7 deals) and Tanvi Pandey (5 deals + AI4-APP-2720): accepted by owner, no action.
- 
