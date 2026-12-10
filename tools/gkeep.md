# Google Keep Tool Specification

- Tool: Google Keep
- Pipeline Role: Capture Inbox (see [policy.md](../policy.md) Section 2 and 3.2)
- Version: 1.1
- Status: Draft

---

## 1. Role & Scope

Google Keep is the entry point for fleeting thoughts captured off-desk. It is not a planning tool, a knowledge base, or a record of work.

- Keep is not an SSOT. Every item in Keep is temporary and must be routed to its SSOT and then cleared (Section 6).
- Keep holds one raw capture per note. It does not hold decisions, specs, schedules, or task status.
- Keep stores no credentials, secrets, or personal data about other people. Use a password manager for credentials, gantrack for work items, and Obsidian for notes.

---

## 2. Allowed & Prohibited Content

| Allowed in Keep | Route Instead |
| :--- | :--- |
| Quick idea, question, or reminder-to-think | Obsidian + Git (if it becomes durable knowledge) |
| Something to do (action) | gantrack work item (set `Urgency` and `Deadline`) |
| A planned work session | Kalenthe |
| A fixed meeting or exam | Google Calendar |
| A link or reference to keep for later | Obsidian + Git (with source and date) |
| A raw, unprocessed thought from a meeting | Obsidian + Git after cleanup |

Prohibited in Keep:

- Project timelines, dependencies, or milestones (gantrack)
- Multi-step checklists that need tracking over days (Obsidian checklist, linked from a gantrack item)
- Technical notes, runbooks, debug logs, or code (Obsidian + Git, VSCode + Git)
- Credentials, tokens, account passwords, or any secret value
- Personal data or judgments about named colleagues, candidates, or students
- Anything that must be kept longer than the triage cycle without routing

---

## 3. Capture Rules

1. Capture first, format later. Speed is the priority. Add the template fields from Section 4 during triage, not during capture.
2. One idea per note. If a capture contains two actions, split it into two notes.
3. Write the title as a verb or noun phrase that is understandable without context, e.g., `Ask team about API rate limit` rather than `Rate limit`.
4. Put the minimum context needed to act later in the body: where it came from, and what the next step is.
5. Do not paste long content. Link to the source (URL or file path) instead.
6. Do not use Keep reminders for deadlines or meetings. Planned sessions belong in Kalenthe and fixed-time events in Google Calendar (policy Section 2). Keep reminders would duplicate them.

---

## 4. Note Template

Use this block for captures that are not a simple one-line thought.

```text
Title: [TYPE] Short phrase
Captured: YYYY-MM-DD HH:MM
Context: where or when this came up (meeting, commute, code review, ...)
Route To: gantrack | Kalenthe | Google Calendar | Obsidian | Discard
Next Step: one concrete action, or "none"
Source: URL or file path, or "none"
```

`TYPE` is one of:

| Type | Meaning | Usual Route |
| :--- | :--- | :--- |
| `[IDEA]` | Thought worth developing | Obsidian |
| `[TODO]` | Concrete action | gantrack work item |
| `[EVENT]` | Date, meeting, or deadline | Kalenthe (planned session) or Google Calendar (fixed event) |
| `[REF]` | Link or resource to keep | Obsidian |
| `[ASK]` | Question for someone else | gantrack work item |

Example:

```text
Title: [TODO] Ask team about API rate limit
Captured: 2026-12-07 08:40
Context: Standup, auth discussion
Route To: gantrack
Next Step: Send question in team channel before Thursday review
Source: none
```

---

## 5. Labels & Status Lifecycle

Labels are the only status mechanism. Colors have no meaning in this spec.

Labels (use these exact names):

- `inbox`: captured, not yet triaged. This is the default for new notes.
- `routed`: moved to its destination, awaiting clearance.
- `hold`: waiting on information or a decision. Review it at every triage.

Lifecycle:

```text
new capture -> [inbox] -> triage -> [routed] -> cleared (archived, then deleted)
                              \-> [hold] -> triage again
                              \-> Discard (deleted at triage, with reason noted in Obsidian if it matters)
```

Pins: pin at most 3 notes, and only for items that must be seen before the next triage.

---

## 6. Routing Procedure

When triaging a note:

1. Read the title and body. Use the type in the title as the default route.
2. Move the content to the destination:
   - Work items: add an item to gantrack with `Name`, `Urgency`, and `Deadline`. gantrack becomes the SSOT for its status.
   - Planned sessions: create the session in Kalenthe.
   - Fixed events: create the event in Google Calendar with the date and context.
   - Durable knowledge: write a short note in Obsidian and commit to Git. Include the original capture date.
   - Priority is decided by setting `Urgency` in gantrack (policy Section 3.1, step 1). Keep does not hold a priority field.
3. Add the route to the Keep note (`Route To` field) and apply the `routed` label.
4. Do not keep a second copy in Keep after the destination is confirmed. Clear it in the next hygiene pass (Section 7).

If the destination is unclear, apply `hold` and state the question in the body.

---

## 7. Triage & Hygiene Cadence

Proposed cadence (adjust after the first two weeks of use):

- Triage: once per day at a fixed time, plus a quick check before leaving the desk.
- Clearance: at the end of each week, archive all `routed` notes. Delete archived `routed` notes after 7 days.
- Hold review: every triage. A `hold` note older than 14 days is either routed, discarded, or converted to a gantrack work item with a decision date in its `Note`.

Clearance rule: Archive is the default clear action, so a routing mistake can be recovered. Do not use Trash as storage. Trash is not a retention method.

---

## 8. Privacy & Security Notes

- Keep is synced to a Google account. Treat every note as shareable with that account's sync and any device signed in to it.
- Do not share a note with another person unless the note is designed for them. Shared notes are collaboration surfaces and not SSOTs.
- Images and voice notes are allowed for capture only. Route the content and clear the media after routing.
- Information about individuals (performance, health, pay, or personal life) is not captured in Keep. If a capture reaches this boundary, route it to the appropriate owner instead.

---

## 9. Known Limits & Open Questions

- Keep bulk export (for example via Google Takeout) has not been checked against this spec. Confirm the export format and whether it preserves labels before relying on it for archiving.
- Do not assume a Keep note keeps a live link to its gantrack item, Kalenthe session, or Obsidian file. Record the destination name in the `Route To` field instead.
- Keep has no integration with gantrack or Kalenthe. All routing is manual.
- Confirm the Trash retention period in the current Keep version before finalizing Section 7.

---

## 10. Change Log

- 1.1 (2026-12-10): Replaced Google Tasks and matrxsen routes with gantrack (work items and Urgency) and Kalenthe (planned sessions). Google Calendar limited to fixed events.
- 1.0 (2026-12-07): Initial specification covering role, allowed content, capture rules, template, labels, routing, triage cadence, and privacy notes.
