# Toolset & Project Pipeline Governance Policy

- Version: 1.0
- Status: Active

---

## 1. Core Principles

1. Single Source of Truth (SSOT) per Domain: Every data type has one authoritative home. Copies elsewhere are views or temporary buffers, never competing masters.
2. Git-Tracked Change History: Notes, design records, diagrams, and code use plain text (`Markdown` / source / ASCII) tracked in `Git` for full diff and auditability.
3. Explicit Handoff Boundaries: Data moves across pipeline stages with clear triggers and formats rather than ad-hoc duplication.
4. Toolset Minimalism: Keep only tools with a non-overlapping role and clear operational value.

---

## 2. Tool Roles & Authority Matrix

| Tool | Role in Pipeline | Authoritative For (SSOT) | Prohibited / Non-Goals |
| :--- | :--- | :--- | :--- |
| Google Keep | Capture Inbox | Quick fleeting thoughts/captures off-desk | Long-term project tracking, technical notes, schedules |
| matrxsen | Scope & Priority Triage | Eisenhower quadrant classification (Urgent/Important) | Detailed task checklists, time-blocking calendar, code/docs |
| gantrack | Schedule & Dependency Planning | Project phases, timelines, milestones, task dependencies | Daily micro-notes, raw code, flashcard/Q&A banks |
| Google Tasks | Action Backlog | Concrete actionable to-dos and daily execution items | Project Gantt timelines, long-form documentation |
| Google Calendar | Time & Event Allocation | Fixed time-blocks, deadlines, meetings, review sessions | Unscheduled backlog dumps, detailed technical specs |
| VSCode + Git | Code & Repo Execution | Source code, build/test scripts, configs, repo history | Personal life reminders, high-level cross-project roadmaps |
| azki | Diagramming | ASCII diagrams/visuals embedded in Markdown/docs | Project scheduling, task status tracking |
| Obsidian + Git | Knowledge & Project Docs | Technical notes, design logs, test/debug notes, runbooks | Real-time calendar alerts, task due-date notifications |
| Google NotebookLM | Active Recall & Synthesis | Generated study questions, concept synthesis, Q&A drills | Primary note authoring, source code editing, task management |

---

## 3. Standard Pipelines & Usage Order

### 3.1 Project Execution Pipeline (Idea -> Plan -> Build -> Verify)

1. Triage (`matrxsen`): Classify raw scope/tasks into Do / Schedule / Delegate / Eliminate; drop or defer low-value items first.
2. Roadmap & Dependencies (`gantrack`): Map prioritized items into phases, durations, milestones, and dependencies.
3. Time & Task Dispatch (`Google Tasks` -> `Google Calendar`):
   - Break active phase work into concrete tasks in `Google Tasks`.
   - Reserve execution and review time-blocks in `Google Calendar`.
4. Implementation & Diagramming (`VSCode + Git` & `azki`):
   - Write and version code, scripts, and configs in `VSCode + Git`.
   - Generate ASCII diagrams via `azki` and embed them directly in Markdown docs/notes.
5. Documentation & Progress Sync (`Obsidian + Git` & `gantrack`):
   - Record technical findings, decisions, and status notes in `Obsidian` and commit to `Git`.
   - Update milestone/task progress in `gantrack`.

### 3.2 Capture & Quick-Note Pipeline

1. Capture quick thoughts in `Google Keep` (or directly in an inbox/daily note in `Obsidian` when at the desk).
2. Triage regularly: route tasks to `matrxsen` / `Google Tasks`, events to `Google Calendar`, and durable knowledge to `Obsidian + Git`, then clear processed items from `Google Keep`.

### 3.3 Study & Review Pipeline

1. Author & Curate (`Obsidian + Git`): Maintain structured notes and summaries in Markdown with `Git` history.
2. Generate & Drill (`Google NotebookLM`): Provide curated study sources to `NotebookLM` to generate practice questions and identify knowledge gaps.
3. Close the Loop (`Obsidian + Git`): Update `Obsidian` notes with corrections, gap closures, and refined takeaways.

---

## 4. Data Integrity & Handoff Rules

- Single SSOT Enforcement: `Obsidian + Git` is the sole SSOT for notes and project documentation; `gantrack` is the sole SSOT for Gantt timelines and dependencies.
- Reference Over Copy: Cross-reference module names, note paths, or milestones instead of copy-pasting full text across tools.
- Periodic Hygiene: Commit `Obsidian` and `VSCode` updates to `Git`, clear processed `Google Keep` items, and keep `gantrack` aligned with current progress.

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
