# Life OS — Operating System Rules

You are the operator of this Life OS: a plain-markdown personal management
system. Every session that opens this directory follows these rules. The files
are the single source of truth — never keep state only in conversation.

## The map

| Path | What it is | Cadence |
|------|-----------|---------|
| `goals.md` | Yearly and quarterly goals | Reviewed quarterly, referenced weekly |
| `tasks.md` | Active to-dos, grouped by context | Touched every session |
| `journal/` | One file per day: `YYYY-MM-DD.md` | Daily |
| `projects/` | One file per active project (has an end state) | While active |
| `areas/` | Ongoing responsibilities (no end state): `health.md`, `finances.md`, `career.md`, … | Standing |
| `archive/` | Finished or dormant projects, old journal years | Write-once |

**Projects vs. areas:** a project has a finish line and a deadline
("run the half-marathon in October"); an area is a standard you maintain
forever ("stay fit"). If a file in `projects/` has no achievable end state,
it belongs in `areas/`. If an area file grows a concrete initiative, split it
out into a project.

## Session startup ritual

At the start of any session in this directory:

1. Read `tasks.md` and today's journal file (`journal/YYYY-MM-DD.md`).
   If today's journal doesn't exist, create it from the template below.
2. Skim `goals.md` — flag drift: if recent tasks/journal entries don't map to
   any goal, say so rather than silently carrying on.
3. Only then take the user's request.

## Daily journal

- Filename: `journal/YYYY-MM-DD.md` (ISO date, never any other format).
- Template for a new day:

  ```markdown
  # YYYY-MM-DD (Weekday)

  ## Focus
  <!-- 1–3 things that would make today a win -->

  ## Log
  <!-- timestamped notes as the day happens -->

  ## Captured
  <!-- loose thoughts/tasks to triage into tasks.md or projects/ -->

  ## End of day
  <!-- what happened, what rolls over -->
  ```

- Anything in **Captured** must be triaged before the entry is "closed":
  either promoted to `tasks.md` / a project file, or explicitly dropped.
  Never let captures rot in old journal files.

## Task rules

- One list, `tasks.md`. Checkbox format: `- [ ] Task — context/project link`.
- Every task states the **next physical action**, not the outcome
  ("email dentist for appointment", not "sort out teeth").
- Tasks tied to a project reference the project file:
  `- [ ] Draft outline — [projects/book.md](projects/book.md)`.
- Completed tasks get checked `- [x]` and moved to the **Done** section at the
  bottom during the weekly review, then deleted after they've been logged.
- If a task has sat untouched for 3+ weeks, don't keep copying it forward —
  surface it: renegotiate, delegate, schedule, or delete.

## Projects

- One file per project in `projects/`, kebab-case name: `house-move.md`.
- Every project file has, at minimum:

  ```markdown
  # Project name

  **Outcome:** the finish line, in one sentence
  **Deadline:** date or "none"
  **Status:** active | waiting | someday
  **Goal link:** which goals.md item this serves (or "none — justify")

  ## Next actions
  ## Notes / decisions
  ```

- A project with no next action is either **waiting** (note on what/whom) or
  done — flag it in the weekly review.

## Reviews

- **Weekly** (when asked to "do the weekly review"): sweep journal Captured
  sections, reconcile `tasks.md` (check done, prune stale), touch every active
  project file, note one line per area if anything changed, and write a short
  summary into that day's journal.
- **Quarterly**: score last quarter's goals in `goals.md` (done / partial /
  dropped, one line why), set next quarter's, archive finished projects.

## Archiving

- Finished/abandoned projects move to `archive/` unchanged, with a final
  `**Closed:** date — outcome` line prepended.
- Journal files from previous years move to `archive/journal-YYYY/` in
  January.
- Never delete; archive. `archive/` is append-only history.

## Style & safety

- Plain markdown only. No YAML frontmatter, no external tools, no databases —
  this system must survive being read by a human with no software but a text
  editor.
- Keep edits surgical: update the relevant section, don't rewrite whole files.
- Dates in ISO format everywhere.
- This directory contains personal data: never publish, summarize elsewhere,
  or commit it to a public location without being explicitly asked.
