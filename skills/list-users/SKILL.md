---
name: list-users
description: List the people in the user's ProjectStudio organisation (staff, vendors and clients), or find someone by name. Use when the user asks who is in their team or organisation, looks for a person, or names a person whose tasks they want (assigned to or created by them).
---

# List ProjectStudio users

Use the connector's `list_users` tool. It takes **no arguments** and returns everyone in the signed-in user's organisation in one call. There is no search or paging: to find someone, call it once and look through the results yourself.

## What the results look like

Each person in `results` has:
- `id`: the person's ID (a UUID). This is what `get_tasks` takes for `assigned` and `created`.
- `contact_details.name`, `contact_details.email`, `contact_details.phone`, `contact_details.country_code`: who they are. Email can be empty.
- `user_type`: `internal_user` (staff), `vendor`, `client`, or another type such as `architecture`.
- `is_admin`: whether they're an admin of the organisation.

Call `list_users` once per conversation and reuse the results for later lookups, unless the user asks for a fresh list.

## Example prompts

- "Who's in my organisation?" → call it, show everyone
- "List my team." → call it; show staff (`internal_user`) first, then vendors and clients, grouped
- "Show our vendors." → call it, show only `user_type: vendor`
- "Which clients are in ProjectStudio?" → call it, show only `user_type: client`
- "Who are the admins?" → call it, show only `is_admin: true`
- "Is there anyone called Shah?" → call it, show everyone whose name contains "Shah" (ignore case)
- "What's Priya's phone number?" → call it, find Priya; if there are several, ask which one

## Finding one person (for tasks or anything else)

1. Call `list_users` (or reuse the list already fetched in this conversation).
2. Match the name the user gave against `contact_details.name`, ignoring case and extra spaces. Treat partial names as matches too ("Priya" matches "Priya Shah" and "Priya Mehta").
3. **Exactly one match:** use that person's `id`.
4. **More than one match:** names repeat often, sometimes many times. **Never guess.** Show a numbered list of the matches with what tells them apart (email, phone, user type, admin), and ask which one the user means. Use the `id` of the one they pick.
   - If two matches show identical details, say so, and still ask the user to pick by number.
5. **No match:** say nobody by that name was found, and offer to show the full list.
6. "Me", "my" or "I" means the signed-in user: no lookup is needed.

Example:
> User: "Show Gaurav's tasks."
> (list_users returns several people named Gaurav)
> Claude: "There are 3 people named Gaurav: 1. Gaurav (staff, abc@…, 89989898), 2. Gaurav (staff, 77897913…), 3. Gaurav Kwatra (staff, 8951289206). Which one?"
> User: "The third."
> → `get_tasks` with `assigned` set to Gaurav Kwatra's `id`

## Letting the user pick from the list

If the user asks to see the people first ("show me the team so I can pick"), call `list_users`, show the names as a numbered list (grouped by staff, vendors and clients), and wait for the user to choose. Keep each person's `id` so their choice can be used directly.

## Showing results

- Show names in a short list or table, with email and phone when present, the user type, and mark admins.
- For long lists, group by user type and give the count of each.
- Don't show IDs unless the user asks for them.
