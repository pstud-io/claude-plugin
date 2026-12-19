---
name: create-task
description: Create a task in a ProjectStudio project (task, follow-up, hindrance, snag, issue or request) with an assignee, due date, priority and CC. Use when the user asks to add, create, raise, log or assign a task, snag, issue, follow-up, hindrance or request, or to give someone something to do in ProjectStudio.
---

# Create a ProjectStudio task

Use the connector's `create_task` tool. It writes to the user's ProjectStudio account, so only use it when the user asks for a task to be created.

## What you need from the user

Three things must come from the user. If any are missing, ask for **all the missing ones in one question**, and don't call `create_task` until you have them.

| Field | If the user didn't say |
|---|---|
| `project` | Ask which project. |
| `assigned` | Ask who to assign it to. |
| `title` | Ask for a title. If they tell you to choose ("you decide", "add one yourself"), write a short one from the context. |

"Create a task to order the kitchen tiles" already gives the title: "Order the kitchen tiles".

## What has a default

Don't ask about these. Use the default unless the user mentions them.

| Field | Default | Use when the user says |
|---|---|---|
| `description` | empty | They give a description, or context about the work. Use what they said; don't invent details. |
| `due_date` | today | "by Friday", "on the 31st" → the exact date as `YYYY-MM-DD` |
| `due_time` | the time now | "at 4:30 pm" → `16:30`, in the user's own local time. Don't convert it to UTC. |
| `task_type` | `task` | "snag"/"defect" → `snag`; "issue" → `issue`; "follow-up" → `followup`; "request" → `request`; "hindrance"/"blocker" → `hindrance` |
| `priority` | `medium` | "urgent"/"important" → `high`; "low priority"/"whenever" → `low` |
| `cc` | nobody | "cc Jamie and Alex", "keep Jamie in the loop" → a list of their IDs |

The status is always set to ongoing. If the user asks for another status, say new tasks always start as ongoing.

## Finding the project

Every task belongs to exactly one project. "All projects" isn't possible here: if the user says it, explain and ask for one project.

1. Call `list_projects` with `search` set to the name the user gave.
2. One match → use its ID as `project`.
3. Several matches → show only those and ask which one. Don't choose for the user, even if one name is closer, unless it matches exactly what they typed.
4. No match → say so and ask them to check the name.

If the user didn't name a project, ask for its name. Don't show a list of projects: an organisation can have thousands. If a single project was already chosen earlier in this conversation, use it and say which one.

## Finding people (assignee and CC)

`assigned` and `cc` take IDs, never names.

1. "Me", "myself" → `"me"`. No lookup needed.
2. Otherwise call `list_users` once (it takes no arguments and returns everyone) and match each name against the name in each person's `contact_details`, ignoring case. Partial names count.
3. Exactly one match → use that person's `id` (not anything under `contact_details`).
4. More than one match → **stop and ask.** Show a numbered list with what tells them apart (email, phone, user type, admin). Never guess. If several names are unclear, ask about all of them in one message.
5. No match → say so and offer to show the full list. Don't create the task without someone the user asked for.

Staff, vendors and clients can all be assigned or put in CC.

## Example prompts

- "Create a task on the Sample villa for Alex Doe: order the kitchen tiles." → look up both → `project`, `assigned`, `title: "Order the kitchen tiles"`
- "Add a task." → "Which project is it for, who should I assign it to, and what's the title?"
- "Add a task for me on the Example flat." → `assigned: "me"`; ask only for the title
- "Remind Jamie to call the electrician tomorrow at 11 am, Example flat." → `title: "Call the electrician"`, tomorrow's date, `due_time: "11:00"`
- "Log an urgent snag on the Sample villa: cracked tile in the master bathroom. Assign it to Jamie and cc Alex and me." → `task_type: "snag"`, `priority: "high"`, `title: "Cracked tile in the master bathroom"`, `assigned: <Jamie's id>`, `cc: [<Alex's id>, "me"]`
- "Raise a request with the client on the Example flat to approve the 2D drawings, you pick the title." → `task_type: "request"`, title from the context; ask which client if it's unclear
- "Assign it to Sam." when several people are called Sam → numbered list, ask which one
- "Create this task in all projects." → explain a task belongs to one project, ask which

**Several tasks at once** ("add these five tasks to the Example flat"): settle everything that's missing for all of them first, then call `create_task` once for each.

## After creating

- Confirm in a line or two: title, project, assignee, type, priority, due date and time, and CC if any. Mention any defaults you used, so the user can spot something wrong.
- The `due_date` in the result is the user's local time, even though it ends in `Z`: `19:24:00.000Z` means 7:24 pm for them. Don't convert it or warn about UTC.
- Never call `create_task` again for a task that was created. If the tool says the task **may already have been created**, don't retry: check with `get_tasks` (same project, `search` set to the title) and tell the user what you found.
- Tasks can't be edited or deleted from here, and attachments, custom fields and checkpoints can't be added yet. If the user asks for those, say they can do it in the ProjectStudio app.
