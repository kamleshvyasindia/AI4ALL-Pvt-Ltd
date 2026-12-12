# Phase 7 draft: first fill with AI4-TRN-2607

Status: draft for owner review. Nothing below is in Notion yet.
Drafted: 12 Dec 2026, Claude Code.

**Sources**
- S1: `Company Knowledge Base/05 Deliverable - Training Completion Report.docx`, Training Completion Report AI4-TRN-2607, dated 8 Apr 2026.
- S2: AI4ALL Master Tracker, the Projects row for AI4-TRN-2607 and the Pipeline rows for Nilgiri Crest Insurance. Sheet: https://docs.google.com/spreadsheets/d/1cCEgAjOvSzQvr978Y3sBJJyVI4_ZVsmrl8tYPeQswDk/edit

**Default spine fields.** Every entry uses these values unless the entry says otherwise:

| Field | Value |
|---|---|
| Source | "Dummy data: \<S1 or S2\>" |
| Source date | 8 Apr 2026 for S1 entries; 12 Dec 2026 for S2 entries |
| Status | Current |
| Owner | Kamlesh Vyas |
| Confidence | Unverified |
| Review by | blank |

**Source link.** The Claude app can't open local files, so for S1 the Source link holds the file path as text.

**Before writing.**
1. Search Clients for "Nilgiri" and Projects for "2607" and "2719".
2. If either already exists, update the existing row instead of creating a duplicate.

---

## 1. Clients: 1 row

| Field | Value |
|---|---|
| Name | Nilgiri Crest Insurance |
| Segment | B2B |
| Sector | Insurance |
| State | Maharashtra. This is inferred from Location = Mumbai in the tracker. Please confirm, because it decides the GST type. |
| Sign-off contact | Meera Kulkarni, Head of Learning and Development (from the S1 sign-off). Name and role only. |
| Source | Dummy data: S1 and S2 |

## 2. Projects: 1 row

| Field | Value |
|---|---|
| Project Code | AI4-TRN-2607 |
| Project name | Prompt engineering for underwriting teams |
| Client | Nilgiri Crest Insurance |
| Service Line | AI Training |
| Commercial Model | T&M |
| Project Stage | Completed (the tracker remark says "Completed") |
| Proposal ref | Not in the sources. Left blank. |
| Report link | Company Knowledge Base/05 Deliverable - Training Completion Report.docx (S1) |
| Sign-off date | 8 Apr 2026 |
| Tracker link | Master Tracker, Projects sheet, row for AI4-TRN-2607 |

**Not copied, because the tracker is the master:**
- dates (2 Feb to 1 Apr 2026)
- work order value
- team: Vidya Kapoor (PM), Ayaan Mishra, Nidhi Patel

## 3. Outcomes: 5 rows

Each row has Project = AI4-TRN-2607 and Payment-linked = No, because this is a T&M project.

| Measure | Target | Result | Status |
|---|---|---|---|
| Participants certified (80% attendance and assessment passed) | Not stated in report | 165 of 172 attended (95.9%); 180 nominated | Blank: no target to judge against |
| Assessment score, baseline to final | Not stated | 41% → 78% (+37 points) | Blank |
| Overall feedback score | Not stated | 4.6 / 5 (94% response); NPS +62 | Blank |
| Time saved per participant | Not stated | 3.5 hours/week on reading proposals and drafting risk notes (30-day survey, 121 responses) | Being measured (a 90-day re-survey is recommended) |
| AI champions and shared prompt library | Not stated | 28 champions identified; library of 60 approved prompts in use | Blank |

**Question for you:** should the four rows with no target get Status "Met" (if you treat the report as client-accepted), or stay blank? I recommend blank. The brain shouldn't claim "Met" without a target.

## 4. Billing Milestones: none

The sources hold no proforma for AI4-TRN-2607. The sample proforma 07 belongs to AI4-TRN-2719. I won't invent monthly milestones. If you have the actual proformas, add them later.

## 5. Knowledge: 8 entries

Each entry has Client = Nilgiri Crest Insurance and Project = AI4-TRN-2607.

### Commitment (Status Open)

**K1. Uncertified participants may join the next open batch free.**

| Field | Value |
|---|---|
| Type | Commitment |
| Summary | The 7 participants who attended but weren't certified (they missed more than one session) are invited to join the next open batch at no extra cost. |
| Status | Open |
| Due date | Blank. The source gives none. Please set one or confirm "no date". |
| Source | S1, section 2 |

### Lessons

**K2. More hands-on time on Day 2.**
- Summary: participants asked for more practice on Day 2. From Batch 3 onwards, 30 minutes were added by shortening the theory segment.
- Type: Lesson
- Source: S1, section 4

**K3. Hybrid batches need proper audio.**
- Summary: the hybrid batch (Batch 5) had sound issues. Future batches should be in person only, or use a dedicated room microphone.
- Type: Lesson
- Source: S1, section 4

**K4. Exercises on the client's own documents made the training stick.**
- Summary: exercises built on the client's own anonymised proposal forms were rated most useful ("relevant to my job" 4.7/5). Day 3 on privacy and checking AI output was asked to be mandatory.
- Type: Lesson
- Source: S1, section 4

### Recommendations

| # | Recommendation | Follow-on deal | Status |
|---|---|---|---|
| K5 | Extend the programme to the claims team (about 240 staff) | **Claims team GenAI programme** (pipeline: Awarded, project AI4-TRN-2719) | Current |
| K6 | Run a one-day advanced session for the 28 AI champions (suggested for Q2 2026) | None in the pipeline. It shows in "Recommendations not yet a deal". | Current |
| K7 | Publish the prompt library on the client intranet and assign an owner | None (client action) | Current |
| K8 | Repeat the 30-day impact survey at 90 days to confirm time savings | None | Current |

All four have Type Recommendation and Source S1, section 6.

### Fact: dropped

The draft had a K9 about Nilgiri Crest's live deal "Policy servicing apps". It is removed, because START HERE says live deals stay in the Master Tracker's Pipeline sheet until they are awarded.

**Not recorded as Decisions.** The report holds no decision with a stated reason, apart from the Day 2 change, which K2 already records. Nothing is invented.

## 6. Left out on purpose

**Participant quotes** (S1, section 4). They are anonymous (role and batch only), but they add little beyond K4.

**Handbooks and materials list** (S1, section 5). This fits better in the Training completion report playbook as an example. I'd suggest that as a playbook comment, not a Knowledge entry.

**Batch-by-batch and role-by-role counts.** These stay in the report. The totals check out:
- nominated 180
- attended 172
- certified 165
- uncertified 7

**Reviewer.** S1 shows the reviewer only as "Senior Manager", with no name, so no reviewer is recorded.

**No sensitive data.** The report has no bank, PAN, GSTIN, phone or email details, so there was nothing of that kind to exclude.

## 7. After writing

1. Read back every row through the views:
   - Projects
   - Knowledge: Current
   - Open commitments
   - Recommendations not yet a deal
   - Outcomes
2. Open the client's page and check that the 360 view shows the project, 5 outcomes and 8 entries.
3. Update the open Session Log row. It must hold no client names and no amounts.

## Counts

- Clients: 1
- Projects: 1
- Outcomes: 5
- Billing Milestones: 0
- Knowledge: 8

**Total: 15 new rows.**
