---
name: check-work-hours
description: Read recorded work hours in TimeChief. Use when the user asks who worked, when someone worked, how many hours a person or team recorded, or for a timesheet summary for a day, week, or month.
---

# Check work hours in TimeChief

Use the TimeChief connector tools. Read data only. Do not change entries in this skill.

## Find the team and the member

1. Call `get_team` for each request. TimeChief selects the current team automatically. If the team changed, discard previous member IDs, work site IDs, and cursors.
2. For "me" or "my hours", use the `member_id` from `get_team` directly. Use `get_profile` only for questions about the connected account.
3. For other people or team totals, call `list_team_members`. Follow every `next_cursor` until `has_more` is false.
4. Match named people by `display_name`. Ask which person the user means if several names match. Use `get_team_member` to check a member's role or supervisor links.

Employees can see only the members that the app lets them see. If the person is not in the list, say that the connected account cannot see them. Do not guess an ID.

## Read the entries

1. Convert the requested period to timestamps with an offset, for example `2026-12-01T00:00:00+01:00`. Use the user's time zone when it is known. Otherwise use UTC and say so.
2. Call `list_work_entries` with `member_id` and a `query` that has `from` and `to`.
3. Follow every `next_cursor`, also when a page is empty. Stop only when `has_more` is false.
4. The date filter uses overlap. An entry that starts before the period and ends inside it is in the result. Count only the part that is inside the period when the user asks for hours in that period.

Archived entries are not included unless you set `include_archived` to true. Do not include them in totals.

## Calculate and report

- Worked time is `to` minus `from`, minus each pause in `pauses`.
- Entries with `time_type` `total` record a duration, not exact clock times. Report them as a duration.
- Give totals per day and for the full period. Round to minutes.
- List the intervals when the user asks when someone worked.
- Use `list_work_sites` to show work site names for `work_site_id` values when they are useful.

Report what TimeChief recorded. Do not say that someone was absent or late from missing entries. The team can record work in other ways.
