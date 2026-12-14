# Toolset & Project Pipeline Governance Policy

- Version: 1.8
- Status: Active

---

## 1. Core Principles

1. Single Source of Truth (SSOT) per Domain: Every data type has one authoritative home. Copies elsewhere are views or temporary buffers, never competing masters.
2. Git-Tracked Change History: Notes, design records, diagrams, code, and SSOT data files use plain text (`Markdown` / source / CSV / ASCII) tracked in `Git` for full diff and auditability. Transient tool state is not tracked; test datasets are exempt (see Section 4).
3. Explicit Handoff Boundaries: Data moves across pipeline stages with clear triggers and formats rather than ad-hoc duplication.
4. Toolset Minimalism: Keep only tools with a non-overlapping role and clear operational value.

---

## 2. Tool Roles & Authority Matrix

| Tool | Role in Pipeline | Authoritative For (SSOT) | Prohibited / Non-Goals |
| :--- | :--- | :--- | :--- |
| Google Keep | Capture Inbox | Quick fleeting thoughts/captures off-desk | Long-term project tracking, technical notes, schedules |
| gantrack | Work Items, Priority & Dependency Planning | Work items, `Urgency` (priority), project phases, timelines, milestones, task dependencies, open/done status (`Deprecated` = done), archive of closed items | Daily micro-notes, raw code, flashcard/Q&A banks, execution checklists (use Obsidian), planned daily sessions (use Kalenthe) |
| Kalenthe (trial) | Schedule View | Planned work sessions (15, 30, 45, or 60 min) in the weekly view, stored in `obsidian/data/events.csv`. Read-only display of open `Exams & Deadlines` items from gantrack | Task status (gantrack), priority decisions, creating or editing gantrack items, durable notes (Obsidian), actual time spent (Obsidian time log) |
| liflo | Inbound Concurrency Aid | None. Transient in-flight context of concurrent tasks (stopping point, next step, linked resources, focus time per layer), removed on completion | Any source of truth, permanent task record, due dates, durable notes (move to Obsidian when done), long-term plans |
| Google Calendar | Fixed-Time Events | Meetings, exams, and non-movable external deadlines (`EXDL`) | Planned work sessions (use Kalenthe), to-do items and status (use gantrack), unscheduled backlog dumps, detailed technical specs |
| VSCode + Git | Code & Repo Execution | Source code, build/test scripts, configs, repo history | Personal life reminders, high-level cross-project roadmaps |
| azki | Diagramming | ASCII diagrams/visuals embedded in Markdown/docs | Project scheduling, task status tracking |
| Obsidian + Git | Knowledge & Project Docs | Technical notes, design logs, test/debug notes, runbooks, checklists, daily time logs of completed liflo cards | Real-time calendar alerts, task due-date notifications |
| Google NotebookLM | Active Recall & Synthesis | Generated study questions, concept synthesis, Q&A drills | Primary note authoring, source code editing, task management |

---

## 3. Standard Pipelines & Usage Order

### 3.1 Project Execution Pipeline (Idea -> Plan -> Build -> Verify)

1. Triage (`gantrack` Urgency): Set `Urgency` (`Critical`, `High`, `Medium`, or `Low`) on each work item. It is the only priority signal. Drop low-value items by deleting them from gantrack; defer them by keeping `Low`. A second priority field is a separate proposal and is not adopted.
2. Roadmap & Dependencies (`gantrack`): Map prioritized items into phases, durations, milestones, and dependencies.
3. Schedule & Dispatch (`Kalenthe` & `Google Calendar`):
   - Open gantrack items are shown on the Kalenthe Gantt overlay, read from a gantrack CSV export. Plan work sessions for active items in Kalenthe (Section 3.5).
   - Open `Exams & Deadlines` items (gantrack category in `Tags`, `Urgency` not `Deprecated`) are shown in the Kalenthe UI as read-only deadlines. Kalenthe does not create or edit them.
   - Create a `Google Calendar` event only for a non-movable `EXDL` deadline or a fixed external commitment (meeting, exam). Do not create calendar events for planned work sessions or for deadlines that exist only in gantrack.
4. Implementation & Diagramming (`VSCode + Git` & `azki`):
   - Write and version code, scripts, and configs in `VSCode + Git`.
   - Generate ASCII diagrams via `azki` and embed them directly in Markdown docs/notes.
5. Documentation & Progress Sync (`Obsidian + Git` & `gantrack`):
   - Record technical findings, decisions, and status notes in `Obsidian` and commit to `Git`.
   - Update milestone and item progress in `gantrack`.
   - When an item is done, set `Urgency = Deprecated`, export the archive, and commit it (Section 4).

### 3.2 Capture & Quick-Note Pipeline

1. Capture quick thoughts in `Google Keep` (or directly in an inbox/daily note in `Obsidian` when at the desk).
2. Triage regularly: route actions to `gantrack` as work items with `Urgency` and `Deadline`, planned sessions to `Kalenthe`, fixed-time events to `Google Calendar`, and durable knowledge to `Obsidian + Git`. Then clear processed items from `Google Keep`.

The liflo Push hotkey (`Ctrl + Shift + Space`) is for interruptions of an active task (Section 3.4), not for fleeting thoughts. Send those to `Google Keep`.

### 3.3 Study & Review Pipeline

1. Author & Curate (`Obsidian + Git`): Maintain structured notes and summaries in Markdown with `Git` history.
2. Generate & Drill (`Google NotebookLM`): Provide curated study sources to `NotebookLM` to generate practice questions and identify knowledge gaps.
3. Close the Loop (`Obsidian + Git`): Update `Obsidian` notes with corrections, gap closures, and refined takeaways.

### 3.4 Concurrency Support Pipeline (liflo)

liflo is an inbound aid for working on several tasks at once. It holds only the in-flight context of those tasks and removes it when each task completes. It is never a source of truth.

1. Start: Pick an open work item from `gantrack` and `Push` it to liflo when active work on it begins. Use the item's `Name` as the card title.
2. Switch: `Push` the current card with a short breadcrumb (stopping point and next step, one or two lines) when switching to another task. Put links to notes or files in the Resource field, never their content.
3. Resume: `Pop` restores the breadcrumb and resource links.
4. Finish: Before completing a card, move every durable result to its SSOT: set the item's status in `gantrack` (`Deprecated` when done), record findings in `Obsidian + Git`, and update planned sessions in `Kalenthe`. Then append the card's time to the daily time log (Section 3.5). Only after that, use `Complete & Pop`, which removes the card and its time from liflo.

### 3.5 Time Tracking & Session Planning

Planned time and actual time are recorded separately, each with one owner.

| Record | Owner | Granularity | Where |
| :--- | :--- | :--- | :--- |
| Planned work session | Kalenthe | 15, 30, 45, or 60 minutes | `obsidian/data/events.csv` with the category name from `tools/gcalendar.md` Section 2 |
| Fixed-time event | Google Calendar | As scheduled | Event in the category calendar |
| Actual time on a card | Obsidian daily time log | Minutes, per completed card | `time-log/YYYY-MM-DD.md` (proposed path) |

1. Planned sessions: Create a Kalenthe event for each session you intend to work on that day. Do not create calendar events for planned sessions.
2. Actual time: liflo records the time on the top card while its timer runs. Record it in the daily log before the card is completed (Section 3.4, step 4).
3. Log entry format:

   ```text
   - [CODE] Name - 42 min (completed 14:30)
   ```

4. Daily log file: one file per day, named `YYYY-MM-DD.md`, in the `time-log/` folder of the Obsidian vault. Append only. Commit to Git during daily hygiene (Section 4).
5. Planned vs. actual: Do not edit a Kalenthe event to match actual time. Compare them in the weekly review.
6. Scope: The log records only your own work and is used only for your own review.

---

## 4. Data Integrity & Handoff Rules

- Single SSOT Enforcement:
  - `Obsidian + Git` is the sole SSOT for notes, project documentation, checklists, and actual time logs.
  - `gantrack` is the sole SSOT for work items, `Urgency`, dependencies, timelines, and open/done status.
  - `Kalenthe` is the sole SSOT for planned work sessions. Its data file is `obsidian/data/events.csv`, versioned in the Obsidian Git repo.
  - `Google Calendar` is the sole SSOT for fixed-time events (meetings, exams, and non-movable `EXDL` deadlines).
  - `liflo` is not an SSOT. It holds transient, in-flight context of concurrent tasks, and that data is removed on completion. No fact may exist only in liflo.
- Reference Over Copy: Cross-reference module names, note paths, or milestones instead of copy-pasting full text across tools.
- Identifier Rule: `gantrack` HEX IDs are display labels. They are randomly generated, regenerated by `Đổi mã HEX` and on every import. The unique `Name` (or the ticket ID from `ticket.md` when one exists) is the only key for linking, lookup, and relations.
  - Output: the gantrack `Google Task` helper (`build_google_task`) includes a `Hex ID:` line, and bracketed HEX codes after related item names. The Kalenthe `Copy Google Task` button copies the same text. This output is accepted as is; no cleanup step is needed.
  - Copying that output verbatim into Google Tasks or a note, including `obsidian/data/events.csv`, is allowed. The HEX there is a label, not a reference.
  - Never use a HEX ID as a link, lookup key, or relation in `Git`, tickets, gantrack notes, Kalenthe notes, Obsidian, or handoffs. A bracketed HEX after a `Name` is display only.
  - A HEX copied into Google Tasks or a note can be stale after an import or `Đổi mã HEX`. When matching items, use `Name`, never the HEX.
- Copies Are Views: The gantrack CSV export read by Kalenthe, the gantrack CSV archive, and liflo breadcrumbs are views. When the source changes, regenerate or update the view. Do not edit a view and expect the source to follow. The gantrack `Google Task` helper and the Kalenthe `Copy Google Task` button are views. Their output follows the Identifier Rule, where HEX codes are display labels. They are removed at cutover (Section 5.4).
- Closed Items Archive: Set the item's `Urgency` to `Deprecated`, export with `Export Deprecated`, and commit the file to `Git` as a read-only archive. The active `gantrack` chart keeps open items only.
- Transient Tool State: Transient tool data (liflo cards) is removed when its task completes and is not versioned in `Git`. SSOT data files are versioned: Kalenthe `obsidian/data/events.csv` and the gantrack CSV archive must be committed. Sample datasets kept for testing, such as liflo `flow_stack_data.json`, are exempt.
- Periodic Hygiene: Commit `Obsidian` (including `data/events.csv`), `VSCode`, and gantrack updates to `Git`, clear processed `Google Keep` items, confirm no stale liflo cards remain, and keep `gantrack` aligned with current progress.

---

## 5. Policy for Adding or Removing a Tool

### 5.1 Adding a New Tool

1. Problem Statement: Identify a concrete workflow bottleneck or missing capability not covered by existing tools.
2. Overlap Check: Check against Section 2. If existing tools can cover greater than or equal to 80% of the need with minor adjustment, reject adding a new tool.
3. Time-Boxed Trial (14–21 days): Evaluate on real work with clear criteria (fewer handoffs, clearer SSOT, low maintenance overhead).
4. Adopt or Reject:
   - Adopt: Define role in Section 2, add pipeline steps in Section 3, and document migration/removal of any replaced tool.
   - Reject: Remove immediately and archive trial data cleanly.

### 5.2 Removing or Deprecating a Tool

1. Trigger: Overlap with existing tools, unused/low-value overhead, or workflow mismatch.
2. Export & Migrate: Move active data into its designated SSOT (`Obsidian + Git`, `gantrack`, `Kalenthe`, or `Google Calendar`) and keep a read-only archive if historical reference is needed.
3. Cutover: Stop adding new records on a set cutover date and clean up obsolete links/references.
4. Policy Update: Remove the tool from Section 2 and revise affected workflows in Section 3.

### 5.3 Active Trials

| Tool | Trial Start | Review Window | Status |
| :--- | :--- | :--- | :--- |
| liflo | 2026-12-06 | 2026-12-20 to 2026-12-27 | Trial, decision pending |
| Kalenthe | 2026-12-09 | 2026-12-23 to 2026-12-30 | Trial, decision pending. Listed in Section 2 as the proposed Schedule View |

- liflo overlap check: Partial overlap with `gantrack` (open work items) and `Obsidian` (notes). The tool passes the overlap check only if the trial shows it supports concurrent work beyond what the gantrack item and its Note already provide.
- liflo trial criteria: Switching between concurrent tasks is faster than re-reading code and folders; cards are removed on completion with no leftover data; breadcrumbs do not duplicate `gantrack` or `Obsidian` content; typical maximum stack depth stays manageable (record it during the trial); maintenance overhead stays near zero.
- Kalenthe overlap check: Overlaps with `Google Calendar` (weekly view) and `gantrack` (Gantt view). It is adopted only if the trial shows that planned sessions in Kalenthe replace session events in Google Calendar, and that no work item is duplicated in Kalenthe. Its Gantt overlay reads a gantrack CSV export, which is a view and not an SSOT.
- Kalenthe trial criteria: Open `Exams & Deadlines` items from gantrack appear in the UI, read-only, and `Deprecated` items do not; a planned session takes under one minute to create; no item status is edited in Kalenthe; Kalenthe reads and writes `obsidian/data/events.csv` directly (or through a documented sync), so the SSOT file is the one the app uses; `obsidian/data/events.csv` is committed to Git at least weekly; the `id` column stays stable through an export and re-import.

### 5.4 Removals in Progress

| Tool | Replaced By | Export & Migrate | Cutover | Status |
| :--- | :--- | :--- | :--- | :--- |
| Google Tasks | gantrack (work items, open/done) and Kalenthe (planned sessions) | Each open task becomes a gantrack work item with `Urgency` and `Deadline`. Each done task becomes a `Deprecated` gantrack item | TBD, set at the Kalenthe trial review | Pending |

- At cutover: stop creating Google Tasks, remove the gantrack `Google Task` helper and the Kalenthe `Copy Google Task` button in their repos, and clean up references in `tools/gkeep.md`, `tools/gcalendar.md`, and `tools/gtasks.md`.

---

## 6. Change Log

- 1.8 (2026-12-14): Accepted the HEX display output of the gantrack `Google Task` helper and the Kalenthe `Copy Google Task` button, so no manual cleanup step is required. HEX stays a display label; `Name` remains the only key. Supersedes the 1.7 cleanup requirement.
- 1.7 (2026-12-14): Identifier Rule now names the HEX leak path from the gantrack `Google Task` helper and the Kalenthe `Copy Google Task` button into `events.csv` notes. Added copy-time cleanup, clean-on-edit for existing records, and a requirement that helper output emit no HEX code. Helpers are views under Copies Are Views.
- 1.6 (2026-12-10): Removed matrxsen from the policy (no local data found in `pwork`). Kalenthe UI shows open `Exams & Deadlines` items from gantrack as read-only deadlines (Sections 2, 3.1, 5.3). Google Calendar keeps the `EXDL` event for the date.
- 1.5 (2026-12-10): Set the Kalenthe SSOT file to `obsidian/data/events.csv`, versioned in the Obsidian Git repo. Kalenthe currently reads and writes `events.csv` beside its own script, so this location needs a sync method (Section 5.3 trial criteria).
- 1.4 (2026-12-10): Removed matrxsen and Google Tasks from the pipeline (Section 5.4). `gantrack` `Urgency` is the only priority signal. Kalenthe is proposed as the Schedule View and stores planned sessions in `events.csv`, which is versioned in Git. Google Calendar is limited to fixed-time events. Updated Sections 2, 3.1–3.5, 4, and 5.3.
- 1.3 (2026-12-07): Added Section 3.5 to separate planned calendar sessions (15, 30, 45, or 60 minutes) from actual time, logged per completed liflo card in a daily Obsidian file. Google Tasks with a due date follows the Tasks layer and needs no separate event. Updated Sections 2, 3.1, 3.4, and 4.
- 1.2 (2026-12-07): Reclassified liflo as an inbound concurrency aid, not an SSOT. Rewrote Section 3.4, updated the liflo SSOT and transient-state rules (Section 4), and revised the trial criteria (Section 5.3). Sample datasets are exempt.
- 1.1 (2026-12-07): Added liflo role (Section 2, 3.4, 5.3). Updated gantrack role to include the closed-item archive and the `Google Task` helper. Added identifier, copy-vs-view, archive, and runtime-state rules (Section 4).
- 1.0: Initial policy.
