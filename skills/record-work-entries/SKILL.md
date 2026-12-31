---
name: record-work-entries
description: Create, correct, or archive completed work entries in TimeChief. Use when the user asks to record attendance, add hours, log work, fix a start or end time, add a break, change a note or work site, or delete a work entry.
---

# Record work entries in TimeChief

Use the TimeChief connector tools. These tools change data, so confirm each change with the user first.

## Before any change

1. Call `get_team` for each request. TimeChief selects the current team automatically.
2. Check `scopes` for the required permission, such as `entries:create`, `entries:update`, or `entries:delete`. If it is missing, ask the user to reconnect and allow that action.
3. Before creating an entry, check `create_entry_manually_allowed`. If it is false, explain that the current team rules prevent manual entries. Stop without writing.
4. For "me" or "my hours", use the `member_id` from `get_team` directly. For another person, call `list_team_members` and follow every `next_cursor`. Ask which person the user means if several names match.
5. Show the team, member, date, times, breaks, note, and work site. Wait for a clear yes.

After confirmation, check `get_team` again. If the team or your member ID changed, discard the previous IDs and confirmation. Resolve the request again and ask for fresh confirmation.

## Create an entry

Call `create_work_entry` with:

- `member_id`.
- `idempotency_key`: a new random value of 8 to 128 letters, digits, `-`, or `_`. Use the same value if you retry the same request.
- `fields`: an object with these values:
  - `from` and `to`: timestamps with an offset, for example `2026-12-03T09:00:00+01:00`.
  - Optional `note`, `work_site_id` from `list_work_sites`, and `pauses`. Each pause has its own `id`, `from`, and `to`.

Read the result back with `get_work_entry` and report the saved times and the entry ID.

## Correct an entry

1. Find the entry with `list_work_entries` for its date. Follow every `next_cursor`.
2. Call `get_work_entry` to read its current `revision`.
3. Call `update_work_entry` with `member_id`, `entry_id`, `expected_revision`, a new `idempotency_key`, and only the `fields` that change.
4. Read the entry back and report the result.

If the server reports a revision conflict, read the entry again and show the user the new values before you try again.

## Archive an entry

The `delete_work_entry` tool archives the entry. The entry stays in the history. Use the current `revision` as `expected_revision` and a new `idempotency_key`. Then confirm that the entry shows `archived: true`.

## Limits

- These tools work only on completed work. Running timers stay in the TimeChief app.
- The server calculates pay and paid breaks. Do not try to set pay values.
- Locked periods, deletion rules, and access to other members stay in force. If the server refuses a change, explain the reason it gives. Do not look for a way around it.
- If TimeChief reports `ambiguous_owner`, stop. Do not retry under a different member or team. Suggest reconnecting only if TimeChief requests it.
- Allocated time changes need the TimeChief app.
