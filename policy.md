# Toolset & Project Pipeline Governance Policy

- Version: 1.3
- Status: Active

---

## 1. Core Principles

1. Single Source of Truth (SSOT) per Domain: Every data type has one authoritative home. Copies elsewhere are views or temporary buffers, never competing masters.
2. Git-Tracked Change History: Notes, design records, diagrams, and code use plain text (`Markdown` / source / ASCII) tracked in `Git` for full diff and auditability. Transient tool state is not tracked; test datasets are exempt (see Section 4).
3. Explicit Handoff Boundaries: Data moves across pipeline stages with clear triggers and formats rather than ad-hoc duplication.
4. Toolset Minimalism: Keep only tools with a non-overlapping role and clear operational value.

---

## 2. Tool Roles & Authority Matrix

| Tool | Role in Pipeline | Authoritative For (SSOT) | Prohibited / Non-Goals |
| :--- | :--- | :--- | :--- |
| Google Keep | Capture Inbox | Quick fleeting thoughts/captures off-desk | Long-term project tracking, technical notes, schedules |
| matrxsen | Scope & Priority Triage | Eisenhower quadrant classification (Urgent/Important) | Detailed task checklists, time-blocking calendar, code/docs |
| gantrack | Schedule & Dependency Planning | Project phases, timelines, milestones, task dependencies, archive of closed items (`Deprecated`) | Daily micro-notes, raw code, flashcard/Q&A banks, execution checklists (use Google Tasks) |
| liflo | Inbound Concurrency Aid | None. Transient in-flight context of concurrent tasks (stopping point, next step, linked resources, focus time per layer), removed on completion | Any source of truth, permanent task record, due dates, durable notes (move to Obsidian when done), long-term plans |
| Google Tasks | Action Backlog | Concrete actionable to-dos, daily execution items, and their open/done status | Project Gantt timelines, long-form documentation |
| Google Calendar | Time & Event Allocation | Fixed time-blocks, deadlines, meetings, review sessions, planned work sessions (15–60 min) | Unscheduled backlog dumps, detailed technical specs |
| VSCode + Git | Code & Repo Execution | Source code, build/test scripts, configs, repo history | Personal life reminders, high-level cross-project roadmaps |
| azki | Diagramming | ASCII diagrams/visuals embedded in Markdown/docs | Project scheduling, task status tracking |
| Obsidian + Git | Knowledge & Project Docs | Technical notes, design logs, test/debug notes, runbooks, daily time logs of completed liflo cards | Real-time calendar alerts, task due-date notifications |
| Google NotebookLM | Active Recall & Synthesis | Generated study questions, concept synthesis, Q&A drills | Primary note authoring, source code editing, task management |

---

## 3. Standard Pipelines & Usage Order

### 3.1 Project Execution Pipeline (Idea -> Plan -> Build -> Verify)

1. Triage (`matrxsen`): Classify raw scope/tasks into Do / Schedule / Delegate / Eliminate; drop or defer low-value items first.
2. Roadmap & Dependencies (`gantrack`): Map prioritized items into phases, durations, milestones, and dependencies.
3. Time & Task Dispatch (`Google Tasks` -> `Google Calendar`):
   - Break active phase work into concrete tasks in `Google Tasks`. Use the gantrack `Google Task` helper to copy an item's title and details; the copy is a one-time view, not a synced master.
   - A Google Task with a due date appears in `Google Calendar` automatically (Tasks layer). Do not create a separate event for it.
   - Create a `Google Calendar` event only for (a) a non-movable `EXDL` deadline, or (b) a planned work session on a task of 15, 30, 45, or 60 minutes. Session events are a daily plan, not a time record (Section 3.5).
4. Implementation & Diagramming (`VSCode + Git` & `azki`):
   - Write and version code, scripts, and configs in `VSCode + Git`.
   - Generate ASCII diagrams via `azki` and embed them directly in Markdown docs/notes.
5. Documentation & Progress Sync (`Obsidian + Git` & `gantrack`):
   - Record technical findings, decisions, and status notes in `Obsidian` and commit to `Git`.
   - Update milestone/task progress in `gantrack`.
   - When a `Google Tasks` item is completed, set the matching `gantrack` item to `Deprecated` and archive it (Section 4).

### 3.2 Capture & Quick-Note Pipeline

1. Capture quick thoughts in `Google Keep` (or directly in an inbox/daily note in `Obsidian` when at the desk).
2. Triage regularly: route tasks to `matrxsen` / `Google Tasks`, events to `Google Calendar`, and durable knowledge to `Obsidian + Git`, then clear processed items from `Google Keep`.

The liflo Push hotkey (`Ctrl + Shift + Space`) is for interruptions of an active task (Section 3.4), not for fleeting thoughts. Send those to `Google Keep`.

### 3.3 Study & Review Pipeline

1. Author & Curate (`Obsidian + Git`): Maintain structured notes and summaries in Markdown with `Git` history.
2. Generate & Drill (`Google NotebookLM`): Provide curated study sources to `NotebookLM` to generate practice questions and identify knowledge gaps.
3. Close the Loop (`Obsidian + Git`): Update `Obsidian` notes with corrections, gap closures, and refined takeaways.

### 3.4 Concurrency Support Pipeline (liflo)

liflo is an inbound aid for working on several tasks at once. It holds only the in-flight context of those tasks and removes it when each task completes. It is never a source of truth.

1. Start: Pick the task from `Google Tasks` and `Push` it to liflo when active work on it begins. Use the task's `Name` as the card title.
2. Switch: `Push` the current card with a short breadcrumb (stopping point and next step, one or two lines) when switching to another task. Put links to notes or files in the Resource field, never their content.
3. Resume: `Pop` restores the breadcrumb and resource links.
4. Finish: Before completing a card, move every durable result to its SSOT: update the task status in `Google Tasks`, record findings in `Obsidian + Git`, and update schedule changes in `gantrack`. Then append the card's time to the daily time log (Section 3.5). Only after that, use `Complete & Pop`, which removes the card and its time from liflo.

### 3.5 Time Tracking & Session Planning

Planned time and actual time are recorded separately, each with one owner.

| Record | Owner | Granularity | Where |
| :--- | :--- | :--- | :--- |
| Planned work session | Google Calendar | 15, 30, 45, or 60 minutes | Event in the category calendar (`tools/gcalendar.md`) |
| Actual time on a card | Obsidian daily time log | Minutes, per completed card | `time-log/YYYY-MM-DD.md` (proposed path) |

1. Planned sessions: Create an event only for a session you intend to work on that day. Do not create events for every task. A Google Task with a due date needs no event, since it appears in the calendar automatically.
2. Actual time: liflo records the time on the top card while its timer runs. Record it in the daily log before the card is completed (Section 3.4, step 4).
3. Log entry format:

   ```text
   - [CODE] Name - 42 min (completed 14:30)
   ```

4. Daily log file: one file per day, named `YYYY-MM-DD.md`, in the `time-log/` folder of the Obsidian vault. Append only. Commit to Git during daily hygiene (Section 4).
5. Planned vs. actual: Do not edit a calendar event to match actual time. Compare them in the weekly review.
6. Scope: The log records only your own work and is used only for your own review.

---

## 4. Data Integrity & Handoff Rules

- Single SSOT Enforcement:
  - `Obsidian + Git` is the sole SSOT for notes, project documentation, and actual time logs.
  - `Google Calendar` is the sole SSOT for planned sessions and fixed-time events.
  - `gantrack` is the sole SSOT for Gantt timelines and dependencies.
  - `Google Tasks` is the sole SSOT for to-do items and their open/done status.
  - `liflo` is not an SSOT. It holds transient, in-flight context of concurrent tasks, and that data is removed on completion. No fact may exist only in liflo.
- Reference Over Copy: Cross-reference module names, note paths, or milestones instead of copy-pasting full text across tools.
- Identifier Rule: `gantrack` HEX IDs are display labels only. They are randomly generated, regenerated by `Đổi mã HEX` and on every import, and not stored in the CSV. Never reference an item by HEX ID in `Git`, tickets, `Google Tasks`, or handoffs. Use the unique `Name` (or the ticket ID from `ticket.md` when one exists).
- Copies Are Views: The `Google Task` helper text, CSV exports, and liflo breadcrumbs are views. When the source changes, regenerate or update the view. Do not edit a view and expect the source to follow.
- Closed Items Archive: Set the item's `Urgency` to `Deprecated`, export with `Export Deprecated`, and commit the file to `Git` as a read-only archive. The active `gantrack` chart keeps open items only.
- Transient Tool State: Transient tool data (liflo cards) is removed when its task completes and is not versioned in `Git`. Sample datasets kept for testing, such as liflo `flow_stack_data.json`, are exempt.
- Periodic Hygiene: Commit `Obsidian` and `VSCode` updates to `Git`, clear processed `Google Keep` items, confirm no stale liflo cards remain, and keep `gantrack` aligned with current progress.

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
2. Export & Migrate: Move active data into its designated SSOT (`Obsidian + Git`, `gantrack`, `Google Tasks`, or `Google Calendar`) and keep a read-only archive if historical reference is needed.
3. Cutover: Stop adding new records on a set cutover date and clean up obsolete links/references.
4. Policy Update: Remove the tool from Section 2 and revise affected workflows in Section 3.

### 5.3 Active Trials

| Tool | Trial Start | Review Window | Status |
| :--- | :--- | :--- | :--- |
| liflo | 2026-12-06 | 2026-12-20 to 2026-12-27 | Trial, decision pending |

- liflo overlap check: Partial overlap with `Google Tasks` (next action) and `Obsidian` (notes). The tool passes the overlap check only if the trial shows it supports concurrent work beyond what the `Google Tasks` next-action text already does.
- liflo trial criteria: Switching between concurrent tasks is faster than re-reading code and folders; cards are removed on completion with no leftover data; breadcrumbs do not duplicate `Google Tasks` or `Obsidian` content; typical maximum stack depth stays manageable (record it during the trial); maintenance overhead stays near zero.

---

## 6. Change Log

- 1.3 (2026-12-07): Added Section 3.5 to separate planned calendar sessions (15, 30, 45, or 60 minutes) from actual time, logged per completed liflo card in a daily Obsidian file. Google Tasks with a due date follows the Tasks layer and needs no separate event. Updated Sections 2, 3.1, 3.4, and 4.
- 1.2 (2026-12-07): Reclassified liflo as an inbound concurrency aid, not an SSOT. Rewrote Section 3.4, updated the liflo SSOT and transient-state rules (Section 4), and revised the trial criteria (Section 5.3). Sample datasets are exempt.
- 1.1 (2026-12-07): Added liflo role (Section 2, 3.4, 5.3). Updated gantrack role to include the closed-item archive and the `Google Task` helper. Added identifier, copy-vs-view, archive, and runtime-state rules (Section 4).
- 1.0: Initial policy.
