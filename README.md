# Personal Task Manager

A fast, frictionless task manager built for a single person managing their own to-dos — no teams, no accounts, no heavyweight project structure. Add a task in one keystroke, see what's due next, and track lightweight weekly/monthly goals alongside your tasks.

**Live demo:** https://YOUR-USERNAME.github.io/task-manager/

---

## Tools & Tech Used

- **[Google Antigravity](https://antigravity.google)** — agentic IDE used to scaffold, build, and iterate on the app via natural-language prompts (built on Gemini).
- **HTML / CSS / Vanilla JavaScript** — entire app lives in a single `index.html` file. No frameworks, no build step, no bundler.
- **localStorage (Web Storage API)** — client-side persistence, so tasks and goals survive a page refresh with no backend or database.
- **Git** — version control, used both via Antigravity's built-in Source Control panel and terminal commands.
- **GitHub** — code hosting and repository.
- **GitHub Pages** — free static hosting for the live deployed version.
- *(Stretch, optional/mocked)* **Anthropic API (`/v1/messages`)** — wiring point for natural-language task capture (e.g. "call dentist friday 3pm"), with a local regex-based parser as the working fallback so the feature functions without a live API key.

No paid services, no signup required to use the app — everything runs entirely in the browser.

---

## Problem & Approach

People capture tasks in their head, on sticky notes, or in half-used apps. This project isn't a project-management tool — it's a fast capture-and-clarity layer for one person's own to-do list. Every design decision (single input field, Enter-to-add, in-place editing, no confirmation dialogs on delete) was made to optimize for **speed of capture** first, features second.

---

## Features

### Must-have (MVP)
- Add a task with just a title — press `Enter`, no extra clicks
- View all tasks in a list
- Toggle complete / incomplete
- Delete a task
- Full persistence via `localStorage` — survives page refresh

### Should-have
- Due dates with soonest-first sorting; overdue tasks are visually flagged
- Filter tasks by All / Active / Completed
- Edit a task's title in place (click to edit, `Enter` to save, `Escape` to cancel)
- Priority levels (low / medium / high) and free-text tags per task
- **Weekly and Monthly goals**, shown in two separate sections:
  - Tasks can optionally be linked to a goal
  - Goal progress is computed live as "X of Y done" from linked tasks
  - Goals are an optional focus layer, not a required hierarchy — most tasks won't be linked to one, and that's by design

### Stretch
- Natural-language capture (e.g. "call dentist friday 3pm" → parsed title + due date), using a local parser as the reliable path, with a commented-out LLM integration point (`parseWithLLM`) showing how a real API call would be wired in
- Keyboard shortcut to jump to the add-task input, arrow-key navigation, and clean empty states when a list/filter has nothing to show

---

## Data Model

```js
Task {
  id: string,
  title: string,
  completed: boolean,
  createdAt: ISOString,
  dueDate: ISOString | null,
  priority: "low" | "medium" | "high",
  tags: string[],
  goalId: string | null
}

Goal {
  id: string,
  title: string,
  period: "week" | "month",
  periodStart: ISOString,
  createdAt: ISOString
}
```

---

## Key Decisions

**Why goals are optional and progress is live-computed, not manually tracked:** forcing every task into a goal would slow down capture, which defeats the core purpose of the tool. Instead, a task can optionally link to a goal, and progress ("2 of 5 done") is calculated automatically from real completion state — never a number the user has to remember to update themselves.

**Why weekly and monthly goals are shown in separate sections, not one merged list:** they answer different questions — "what's my focus this week?" vs. "what's the bigger picture this month?" — and merging them into a single list would lose that distinction and make the panel harder to scan at a glance. Both use the same underlying `Goal` data model and rendering logic, just filtered and labeled by `period`.

**Why localStorage instead of a backend:** this is a single-user tool with no accounts or sharing in scope. A backend would add real infrastructure and auth complexity for no benefit at this stage — localStorage keeps the app instantly usable with zero setup.

---

## Running Locally

1. Clone the repo:
   ```
   git clone https://github.com/YOUR-USERNAME/task-manager.git
   ```
2. Open `index.html` directly in any browser — no server, no install, no dependencies.

---

## What I'd Do Next With More Time

- Replace the local regex-based natural-language parser with a live LLM call (with graceful fallback if the API is unavailable)
- Move persistence from `localStorage` to a lightweight backend so tasks sync across devices
- Add auto-archiving/rollover logic for goals at the end of each week/month, rather than requiring manual deletion

---

## Verification Checklist

- [x] Add task via Enter key, no extra clicks
- [x] Toggle complete/incomplete persists after refresh
- [x] Delete removes task and persists after refresh
- [x] Refreshing the page never loses data or throws console errors
- [x] Due date sorting puts soonest first, overdue clearly flagged
- [x] All / Active / Completed filters work instantly
- [x] Clicking a title edits it in place
- [x] Priority badge and tags render and can be set/edited
- [x] Weekly and Monthly goal panels work, with live "X of Y" progress
- [x] Empty states render correctly
- [ ] 
