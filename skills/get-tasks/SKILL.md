---
name: get-tasks
description: Find and list the organisation's tasks in ProjectStudio (tasks, follow-ups, hindrances, snags, issues and requests), filtered by assignee, creator, project, priority, stage, type, overdue status, due dates or search text. Use when the user asks about their tasks, to-dos, follow-ups, snags, issues, requests or anything due or overdue.
---

# Get ProjectStudio tasks

Use the connector's `get_tasks` tool. Filters can be combined freely. Leave out any filter the user didn't ask for, except the project: **always settle the project first** (see below).

## Always ask for the project first

Before calling `get_tasks`, make sure you know which project the user means.

1. **The user named a project** ("tasks for the Sample villa"): call `list_projects` with `search` set to the name.
   - One match → use its ID as `project`.
   - Several matches → show only those matches and ask which one.
   - No match → say so and ask them to check the name.
2. **The user said all projects** ("tasks across all projects", "every project", "the whole organisation"): leave `project` out.
3. **The user didn't say:** don't call `get_tasks` or `list_projects` yet. Ask: "Which project? Tell me its name, or say all projects." Don't show a list of projects: an organisation can have thousands. Then follow 1 or 2 with their answer.

Keep the other filters the user gave (for example "my overdue tasks") and apply them once the project is chosen. Once a project (or "All projects") has been chosen in the conversation, reuse it for follow-up questions ("next page", "now only high priority") until the user names a different one. Don't ask again.

## Filters

| Filter | Values | Use when the user says |
|---|---|---|
| `search` | any text; matches any task field (title, description and others) | "tasks about tiles", "tasks mentioning marble" |
| `page`, `page_size` | page from 1; size 1–100 (default 15) | "show 5 tasks", "next page", "show more" |
| `assigned` | `"me"` or a person's `id` (UUID) from `list_users`, never a name | "my tasks", "assigned to me", "Alex's tasks", "tasks given to Jamie" |
| `created` | `"me"` or a person's `id` (UUID) from `list_users`, never a name | "tasks I created", "tasks Jamie raised", "tasks created by Alex" |
| `project` | project ID from `list_projects` | "tasks for the Sample villa" |
| `priority` | `high`, `medium`, `low` | "urgent" or "important" → `high` |
| `stage` | `created`, `in_progress`, `hold`, `completed`, `discarded`, `approved`, `rejected` | "open"/"new" → `created`; "ongoing" → `in_progress`; "on hold"/"paused" → `hold`; "done"/"closed" → `completed`; "cancelled" → `discarded` |
| `task_type` | `task`, `followup`, `hindrance`, `snag`, `issue`, `request` | "follow-ups" → `followup`; "blockers" → `hindrance`; "defects"/"punch list" → `snag` |
| `overdue` | `true` | "overdue", "late", "past due" → `true`. Otherwise leave it out (`false` is treated the same as leaving it out). |
| `due_date_from`, `due_date_to` | `YYYY-MM-DD` | "due this week", "due before Friday", "due in January" |

## How to fill them in

- **"Me", "my", "I":** use `"me"` for `assigned` or `created`. Don't call `whoami` just to get an ID.
- **A project by name:** call `list_projects` with `search` set to the name first, then pass that project's ID as `project`. If several projects match, ask the user which one.
- **Another person (assignee or creator):** `assigned` and `created` take an ID, never a name. Get it in one of two ways:
  - **The user gives a name:** call `list_users` (it takes no arguments and returns everyone), then match the name against the name in each person's `contact_details`, ignoring case. Partial names count ("Alex" matches "Alex Doe" and "Alex Roe").
    - Exactly one match → use that person's `id` (not anything under `contact_details`).
    - More than one match → names repeat often, sometimes many times. **Stop and ask** which person they mean: show a numbered list of the matches with what tells them apart (email, phone, user type, admin). Call `get_tasks` only after they pick, with the `id` of the person they picked. Never guess.
    - No match → say nobody by that name was found, and offer to show the full list.
  - **The user wants to pick from a list:** call `list_users`, show the names as a numbered list, wait for them to choose, then use the chosen person's `id`.
  - People can be staff, vendors or clients; any of them can be an assignee or creator.
  - If the person was already looked up earlier in the conversation, reuse that ID.
  - Look up the assignee and the creator separately when both are named.
- **Dates:** turn relative dates into exact dates using today's date.
  - "today" → from and to are both today.
  - "this week" → Monday to Sunday of the current week.
  - "due by Friday" → only `due_date_to`.
  - "due after the 20th" → only `due_date_from`.
  - `due_date_from` must not be later than `due_date_to`.
- **"Show more" / "next page":** repeat the last call with the same filters and `page` + 1.

## Stage and request rules

Request tasks have their own stages:

| Stage | Request tasks | All other task types |
|---|---|---|
| `created`, `hold`, `discarded` | Yes | Yes |
| `approved`, `rejected` | Yes | **No** |
| `in_progress`, `completed` | **No** | Yes |

- "Approved" or "rejected" always means request tasks. Set `task_type` to `request` (the tool also does this when `task_type` is left out).
- Never combine `task_type: "request"` with `in_progress` or `completed`. If the user asks for "completed requests", explain that requests are approved or rejected instead of completed, and offer approved requests.
- Never combine `approved` or `rejected` with any other task type. If the user asks for "approved snags", explain that only requests can be approved and offer approved requests or completed snags.

## Example prompts

Examples that don't name a project assume the project (or "All projects") has already been chosen. If it hasn't, ask first as described above.

**Basic and paging**
- "Show my ProjectStudio tasks." → no project named: ask for the project's name or "all projects" → `assigned: "me"` plus their answer
- "Show all tasks in the organisation." → all projects: no `project`, no other filters
- "My tasks across all projects." → `assigned: "me"`, no `project`
- User: "What's overdue?" → Claude: "Which project? Tell me its name, or say all projects." → user: "Example flat" → `list_projects` (search "Example flat") → `project: <id>`, `overdue: true`
- "Show 5 tasks." → `page_size: 5`
- "Next page." → same filters, `page: 2`
- "Find tasks about false ceiling." → `search: "false ceiling"`

**People**
- "Tasks I created." → `created: "me"`
- "Tasks I created that are assigned to me." → `created: "me"`, `assigned: "me"`
- "Show Alex's tasks." → `list_users` → find "Alex" → one match: `assigned: <Alex's id>`; several: ask which Alex first
- "Tasks created by Jamie Roe." → `list_users` → find "Jamie Roe" → `created: <Jamie's id>`
- "Tasks I assigned to Alex." → `list_users` → find "Alex" → `created: "me"`, `assigned: <Alex's id>`
- "Tasks Jamie created for Alex." → one `list_users` call, find both → `created: <Jamie's id>`, `assigned: <Alex's id>`
- "Show me the team so I can pick whose tasks to see." → `list_users` → numbered list → user picks → `assigned: <chosen id>`
- "Tasks assigned to Robin." when nobody is called Robin → say nobody matches and offer the full list
- "Tasks for our vendor Example Tiles." → `list_users` → find the vendor → `assigned: <its id>`

**Asking when a name is ambiguous**
- User: "Overdue tasks for Alex." → `list_users` has Alex Doe and Alex Roe → ask: "I found two people named Alex: 1. Alex Doe (staff, phone ending 01), 2. Alex Roe (vendor, phone ending 02). Which one?" → user: "Doe" → `assigned: <Alex Doe's id>`, `overdue: true`
- User: "Tasks created by Sam." → `list_users` has several people named Sam → show all of them numbered with their phone or email and ask which → use the chosen `id`
- Two matches with identical email and phone → say they look the same, still ask the user to pick by number

**Project**
- "Tasks for the Sample villa project." → `list_projects` (search "Sample villa") → `project: <id>`
- "My high priority tasks on the Example flat." → `project: <id>`, `assigned: "me"`, `priority: "high"`

**Priority, stage and type**
- "Urgent tasks." → `priority: "high"`
- "Tasks in progress." → `stage: "in_progress"`
- "What's on hold?" → `stage: "hold"`
- "Completed snags." → `task_type: "snag"`, `stage: "completed"`
- "Open issues." → `task_type: "issue"`, `stage: "created"`
- "Show my follow-ups." → `task_type: "followup"`, `assigned: "me"`
- "Any hindrances on site?" → `task_type: "hindrance"`
- "Pending requests." → `task_type: "request"`, `stage: "created"`
- "Approved requests." → `task_type: "request"`, `stage: "approved"`
- "Rejected requests this month." → `task_type: "request"`, `stage: "rejected"`, month's date range
- "Discarded requests." → `task_type: "request"`, `stage: "discarded"`

**Overdue and due dates**
- "What's overdue?" → `overdue: true`
- "My overdue tasks." → `assigned: "me"`, `overdue: true`
- "Tasks that aren't overdue." → the tool can't filter for this; explain and offer all tasks or tasks due from today (`due_date_from: <today>`)
- "Tasks due today." → both dates today
- "Tasks due this week." → this week's Monday and Sunday
- "Tasks due before 31 December." → `due_date_to: "<year>-12-31"`
- "Tasks due between 16 and 19 December." → `due_date_from` and `due_date_to`

**Many filters at once**
- "High priority snags Jamie raised for Alex on the Sample villa, still open." → find Jamie and Alex in one `list_users` call and the project with `list_projects` → `created`, `assigned`, `project`, `priority: "high"`, `task_type: "snag"`, `stage: "created"`
- "My overdue high priority snags on the Sample villa, due this week." → `assigned: "me"`, `overdue: true`, `priority: "high"`, `task_type: "snag"`, `project: <id>`, this week's dates
- "Medium priority tasks I created for the Example flat that are still open, due 16–19 December, mentioning 'Hi'." → `created: "me"`, `priority: "medium"`, `stage: "created"`, `project: <id>`, both dates, `search: "Hi"`

**Asks that break the rules (explain, then offer an alternative)**
- "Completed requests." → requests can't be completed; offer approved requests.
- "Requests in progress." → requests can't be in progress; offer pending (`created`) or on-hold requests.
- "Approved snags." → only requests can be approved; offer completed snags.

## Showing results

- **Show every task the tool returns. Don't filter the results yourself** unless the user asks you to. `search` matches any field, so a task can be a correct match even if the search text isn't in its title or anywhere you can see. Never drop it or call it irrelevant.
  - "Find tasks about tiles." → `search: "tiles"` → show all results, including ones without "tiles" in the title.
  - "Only the ones with tiles in the title." → the user asked to narrow, so now show only those, and say that this covers only the pages fetched so far.
- Show tasks as a short list or table: title, project, assignee, priority, stage, type and due date, when available.
- Say which filters were used, and how many tasks there are in total if the response gives a count.
- If there are more pages, offer to show the next page.
- If nothing matches, say so and suggest loosening a filter.
