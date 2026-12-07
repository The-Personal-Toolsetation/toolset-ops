# Google Calendar Tool Specification

- Tool: Google Calendar
- Pipeline Role: Time & Event Allocation (see [policy.md](../policy.md) Section 2 and 3.1)
- Version: 1.0
- Status: Draft

---

## 1. Role & Scope

Google Calendar is the SSOT for fixed time blocks, meetings, exams, and reviews that have a set start time. It is not the source of to-do items or their status.

- Calendar events are timed commitments. A to-do without a set time belongs in Google Tasks.
- Google Tasks items appear in the calendar through the **Tasks** layer on their due date. That view is derived from Google Tasks and is not edited in Calendar.
- Calendar stores no dependency or Gantt data. That stays in gantrack.

---

## 2. Calendars & Layers

Calendar categories are separate Google calendars, each with a fixed color, shown in the sidebar.

| Calendar | Code | Color (screen) | Source | Use |
| :--- | :--- | :--- | :--- | :--- |
| Personal & Life | `PSN` | Grey | Event | Personal commitments and errands with a set time |
| Birthdays | (none) | Green outline | Auto / managed separately | Not part of this toolset |
| Exams & Deadlines | `EXDL` | Dark red | Event | Exams and hard external deadlines |
| Major Courses & Office Hours | `MJC` | Yellow | Event | Lectures, labs, and office hours |
| Practice & Revision | `PTRV` | Red | Event | Practice sessions and review blocks |
| Project Engagement | `PRJEG` | Blue | Event | Project meetings and project work blocks |
| Self-Study & Research | `SSR` | Green | Event | Study and research blocks |
| Tasks | (none) | Light blue | Google Tasks | Shows Google Tasks by due date. Created and edited in Google Tasks |

Colors are for display only. Category is set by the calendar, and the code is set in the title (Section 4).

---

## 3. Category Rules

Use the calendar that matches the main purpose of the event. If two apply, choose the one that describes why the time is blocked.

- `PSN`: Errands, appointments, and personal time. No work content.
- `EXDL`: An exam, a submission, or any deadline set by someone else where the date cannot move.
- `MJC`: Scheduled course sessions and office hours.
- `PTRV`: A block for practice or revision of a known topic.
- `PRJEG`: Project meetings, reviews with collaborators, or a block of focused work on a project.
- `SSR`: A block for self-study or research without a fixed external output.

If an event does not fit any category, do not create a new calendar. Record the item in gantrack first and decide the category at the next triage.

---

## 4. Event Title Format

```text
[CODE] Name
```

- `CODE` is the code from the table in Section 2. Use the same code as the calendar the event is in.
- `Name` matches the unique item name in gantrack, when the event comes from gantrack.
- The title must still make sense if the calendar name is hidden or the event is shared.

Events with no gantrack item may use a plain title, but include the code if the event is in one of the code-based calendars.

Session events (planned work) last 15, 30, 45, or 60 minutes. Longer work is planned as consecutive sessions. Actual time is not recorded in the event; it goes to the Obsidian time log (policy Section 3.5).

---

## 5. Avoiding Duplicates Between Tasks and Events

A single deadline can exist as a Google Task (the work), an event (a fixed time), or both.

| Situation | Where it lives |
| :--- | :--- |
| Work with a due date, no planned session | Google Tasks only. It appears in the Tasks layer automatically |
| Work with a due date and one or more planned sessions | Google Tasks (the work) + session events (15, 30, 45, or 60 min, in its category) |
| Non-movable external deadline or exam | `EXDL` event on the date, plus a Google Task for the preparation work if needed |

Do not create a Calendar event that only repeats a Task's due date. The Tasks layer already shows it.

---

## 6. Reading the Calendar

- The Tasks layer shows a Google Task on its due date. Whether checking it off here updates Google Tasks is not confirmed (Section 8).
- An event and a Task on the same day are separate items. Check the category code in the title to know which one it is.
- Calendar is not used to decide priority. Priority comes from matrxsen (policy Section 3.1, step 1).

---

## 7. Hygiene

- Review the calendar weekly. Remove events that have passed without a record, and move any unfinished work into Google Tasks.
- Check each `EXDL` event against gantrack once a week. A date changed in gantrack must be changed in the event.
- Do not put personal details of other people in event titles or descriptions (see gkeep.md Section 8).

---

## 8. Known Limits & Open Questions

- The current gantrack output does not create calendar events. Calendar events are entered manually or through a separate tool (TOOL-001 in todo.md, not yet implemented).
- The codes in Section 2 are taken from the calendar names in the screen capture. Confirm them before using them in gantrack Tag values.
- Birthdays calendar is not defined by this spec. Confirm whether it is imported or managed separately.
- Confirm whether Google Tasks items show in the Tasks layer exactly on the due date for all accounts used.
- Confirm whether checking off a Task in the Tasks layer updates Google Tasks. Until confirmed, mark done only in Google Tasks.
- The calendar list in Section 2 is taken from one screenshot. Confirm that each code maps to a separate Google calendar and not to a label.

---

## 9. Change Log

- 1.0 (2026-12-07): Initial specification covering calendar layers and codes, category rules, event title format, task and event duplication, and hygiene.
