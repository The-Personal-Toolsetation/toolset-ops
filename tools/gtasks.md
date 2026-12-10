# Google Tasks Tool Specification

- Tool: Google Tasks
- Pipeline Role: Action Backlog (see [policy.md](../policy.md) Section 2 and 3.1)
- Version: 1.0
- Status: Deprecated (removed from pipeline, cutover pending; see policy Section 5.4)

> This spec is kept as a read-only reference until cutover. Do not use it for new work. Work items and their open/done status are kept in gantrack (`Deprecated` = done); planned sessions are kept in Kalenthe.

---

## 1. Role & Scope

Google Tasks is the SSOT for concrete to-do items and their open or done status. It is not a Gantt timeline, a note, or a schedule of fixed time blocks.

- A Google Task is a work item with a due date. It is not a calendar event and has no start or end time.
- Google Tasks is the only SSOT for whether a to-do is open or done. gantrack, Keep, and liflo must not hold a competing status.
- Google Tasks stores no dependency graph. Dependencies stay in gantrack (Section 2 of the policy).

---

## 2. Source of Each Task

Tasks are created from gantrack, not typed from scratch, unless the item has no Gantt entry.

1. Select the item in gantrack and click **Google Task**.
2. Copy the title and the details from the dialog.
3. Paste into Google Tasks. The paste is a one-time view. Later changes in gantrack do not update the Task.

Items that do not need a Gantt entry (single quick actions) may be created directly in Google Tasks. Use the same title format.

---

## 3. Title Format

```text
[CODE] Name
```

- `CODE` is the calendar code from [gcalendar.md](gcalendar.md) Section 2 that matches the item's category (for example `PRJEG`).
- `Name` is the unique item name used in gantrack.
- If the item has no category, use `Name` without a code.

This is the same identity format as calendar events (gcalendar.md Section 4). Google Tasks has no category field, so the code in the title is the only category signal on a Task.

---

## 4. Details Format

The details block is free text. Include only fields that are useful after the Task is created in Google Tasks:

```text
Note: [text from gantrack Note]
Blocked by: [item Names, or none]
Blocking: [item Names, or none]
Deadline: YYYY-MM-DD
```

Rules:

- Reference related items by `Name`, never by HEX ID. HEX IDs are regenerated on every import and by `Đổi mã HEX`, so they become wrong after the first regeneration (policy Section 4, Identifier Rule).
- The current gantrack output includes a `Hex ID:` line and HEX codes in brackets. Those are not stored in this spec's details format and should be removed from the Google Task body (see Section 8).
- Do not paste long content. Put a file path or URL in `Note` instead.

---

## 5. Due Date

- Set the Google Task due date to gantrack `Deadline` (the item's end date).
- Google Tasks stores a date only. Do not rely on a time of day for this item.
- A Task without a deadline has no due date and does not appear on the calendar.
- A Task with a due date appears in the Google Calendar Tasks layer automatically. Do not add a separate event for the due date. Planned sessions and non-movable `EXDL` deadlines are events (gcalendar.md Section 5).

---

## 6. Status Lifecycle

```text
open -> in progress -> done
```

- Open and done are the only states that matter for this tool. Progress detail belongs in liflo (during active work) or Obsidian (durable findings). Actual time spent belongs in the Obsidian time log (policy Section 3.5).
- When a Task is marked done, set the matching gantrack item to `Urgency = Deprecated` and export it (policy Section 3.1, step 5).
- Do not delete a done Task to clean up. Clear completed Tasks only after the gantrack archive is committed, so the record remains.

---

## 7. Hygiene

- Review open Tasks at the daily triage (gkeep.md Section 7) and at every sprint or planning boundary.
- Each open Task must have either a due date or a note saying why it has none.
- Remove duplicate Tasks created from the same gantrack item. Keep the one with the most recent details.

---

## 8. Known Limits & Open Questions

- The current gantrack Google Task output does not match Sections 3 and 4. It produces `Tag - Name` (or `[Name]` with no tag) as the title, and includes `Hex ID:` and HEX codes in the details. Changing gantrack output is a separate task and has not been done.
- The current gantrack Tag field is free text. Sections 3 and 4 assume the primary Tag is a calendar code. This needs confirmation before the sample data is changed.
- Confirm whether Google Tasks sync from the Google Tasks app and the Calendar Tasks layer behave as described in gcalendar.md before relying on the calendar view.

---

## 9. Change Log

- 1.1 (2026-12-10): Marked deprecated. Google Tasks removed from the pipeline (policy 1.4, Section 5.4).
- 1.0 (2026-12-07): Initial specification covering role, source, title and details format, due date, status lifecycle, hygiene, and open questions.
