# Google Calendar Tool Specification

- Tool: Google Calendar
- Pipeline Role: Fixed-Time Events (see [policy.md](../policy.md) Section 2 and 3.1)
- Version: 1.2
- Status: Draft

---

## 1. Role & Scope

Google Calendar is the SSOT for fixed-time events: meetings, exams, and non-movable external deadlines (`EXDL`). It is not the source of planned work sessions (Kalenthe), to-do items or their status (gantrack), or priority (gantrack `Urgency`).

- Calendar events are timed commitments that others depend on, or that cannot move.
- Planned work sessions are not created here. Use Kalenthe (policy Section 3.5).
- Calendar stores no dependency or Gantt data. That stays in gantrack.
- Google Tasks is removed from the pipeline (policy Section 5.4). Calendar has no Tasks layer in use.

---

## 2. Calendars

Calendar categories are separate Google calendars, each with a fixed color, shown in the sidebar.

| Calendar | Code | Color (screen) | Use |
| :--- | :--- | :--- | :--- |
| Personal & Life | `PSN` | Grey | Personal fixed-time commitments and appointments |
| Birthdays | (none) | Green outline | Not part of this toolset. Confirm whether it is imported or managed separately (Section 8) |
| Exams & Deadlines | `EXDL` | Dark red | Exams and non-movable external deadlines |
| Major Courses & Office Hours | `MJC` | Yellow | Lectures, labs, and office hours |
| Practice & Revision | `PTRV` | Red | Fixed practice sessions with others |
| Project Engagement | `PRJEG` | Blue | Project meetings and reviews with collaborators |
| Self-Study & Research | `SSR` | Green | Fixed study or research commitments with others |

Colors are for display only. Category is set by the calendar, and the code is set in the title (Section 4).

Kalenthe `category` values use the full category name from this table (see Section 4).

---

## 3. Category Rules

Use the calendar that matches the main purpose of a fixed-time event. If two apply, choose the one that describes why the time is blocked.

- `PSN`: Appointments and personal fixed-time commitments. No work content.
- `EXDL`: An exam, a submission, or any deadline set by someone else where the date cannot move.
- `MJC`: Scheduled course sessions and office hours.
- `PTRV`: A fixed practice session with others.
- `PRJEG`: Project meetings and reviews with collaborators.
- `SSR`: A fixed study or research commitment with others.

Self-directed work sessions, including those with a category, are planned in Kalenthe and do not go into these calendars.

If an event does not fit any category, do not create a new calendar. Record the item in gantrack first and decide the category at the next triage.

---

## 4. Event Title Format

```text
[CODE] Name
```

- `CODE` is the code from the table in Section 2. Use the same code as the calendar the event is in.
- `Name` matches the unique item name in gantrack, when the event comes from gantrack.
- The title must still make sense if the calendar name is hidden or the event is shared.

Kalenthe does not use codes. Its `category` column holds the full category name from Section 2. The Kalenthe `Tasks` category is not used for planned sessions; assign the category that matches the item's purpose. Removing that category is a separate change in Kalenthe.

Actual time is not recorded in an event. It goes to the Obsidian time log (policy Section 3.5).

---

## 5. Avoiding Duplicates Between Work Items and Events

| Situation | Where it lives |
| :--- | :--- |
| Work item with a deadline, no fixed time | gantrack only. Shown as a Gantt bar in Kalenthe |
| Work item with planned sessions | gantrack (the item) + Kalenthe sessions (15, 30, 45, or 60 min) |
| Non-movable external deadline or exam | Google Calendar `EXDL` event on the date (fixed-time record). The gantrack item keeps the same `Deadline` and appears as an open deadline in the Kalenthe UI |

Do not create a Calendar event that repeats a gantrack deadline unless it is an `EXDL` event.

---

## 6. Reading the Calendar

- Calendar shows fixed-time events only. Planned sessions are read in Kalenthe.
- Open `Exams & Deadlines` items from gantrack are read in Kalenthe as read-only deadlines (policy Section 3.1, step 3).
- Calendar is not used to decide priority. Priority is the gantrack `Urgency` (policy Section 3.1, step 1).

---

## 7. Hygiene

- Review fixed-time events weekly. Remove events that have passed without a record.
- Check each `EXDL` event against its gantrack `Deadline` once a week. A date changed in gantrack must be changed in the event.
- Do not put personal details of other people in event titles or descriptions (see gkeep.md Section 8).

---

## 8. Known Limits & Open Questions

- gantrack output does not create calendar events. Fixed-time events are entered manually.
- The codes in Section 2 are taken from the calendar names in the screen capture. Confirm that each code maps to a separate Google calendar and not to a label.
- Birthdays calendar is not defined by this spec.
- Resolved (2026-12-10): Open `EXDL` deadlines appear in the Kalenthe UI as read-only items from gantrack. Google Calendar keeps the `EXDL` event on the date.
- Open: Once Kalenthe shows the same dates, does Google Calendar still need to hold fixed-time events, or only the ones shared with others? Decide at the same review.

---

## 9. Change Log

- 1.2 (2026-12-10): Open EXDL deadlines from gantrack are shown in the Kalenthe UI as read-only items. Resolved the open question on EXDL in Kalenthe.
- 1.1 (2026-12-10): Removed the Tasks layer and Google Tasks dependency. Planned work sessions moved to Kalenthe. Google Calendar is limited to fixed-time events. Priority is the gantrack `Urgency`.
- 1.0 (2026-12-07): Initial specification covering calendar layers and codes, category rules, event title format, task and event duplication, and hygiene.
