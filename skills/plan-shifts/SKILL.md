---
name: plan-shifts
description: Read and plan shifts in TimeChief. Use when the user asks who works when, wants to see a shift plan, or asks to add, move, reassign, offer for replacement, cancel, or repeat shifts.
---

# Plan shifts in TimeChief

Use the TimeChief connector tools. Shift changes can send notifications to employees, so confirm each change with the user first.

Call `get_team` for each request. TimeChief selects the current team automatically. For "my shifts", use the returned `member_id`. If the team changed, refresh all member, work site, schedule, and shift IDs.

## Shift records

- A **shift schedule** groups shifts. Read schedules with `list_shift_schedules` and `get_shift_schedule`.
- A **scheduled shift** is one planned shift for one member. Read them with `list_scheduled_shifts`.
- A **recurring shift** is a rule that repeats daily, weekly, or monthly. Read the rules with `list_recurring_shifts`.

The server does not expand recurring rules into dates. To answer "who works on Friday", read both the scheduled shifts and the recurring rules for each member. Then calculate the dates from `recurrence`, `recurrenceInterval`, `recurrenceDaysOfWeek`, `recurrenceDayOfMonth`, `monthlyRecurrenceType`, `recurrenceFrom`, `recurrenceTo`, and `recurrenceExcludedDates`.

Follow every `next_cursor` on each list until `has_more` is false. Find other members with `list_team_members`.

## Times

Shift times are local calendar values, such as `2026-12-05T08:00:00`. You can also use UTC values that end in `Z`. Keep the format that the record already uses when you edit it.

## Before any change

1. Check that `shift_writes` in `capabilities` is true. Check `scopes` for the specific change. Only administrators and supervisors can change shifts.
2. Show the team, affected members, times, and proposed change. Wait for a clear yes.
3. Check `get_team` again after confirmation. If the team or your member ID changed, discard the previous IDs and confirmation. Resolve the request again and ask for fresh confirmation.
4. Use a new random `idempotency_key` for each change. Use the same value if you retry the same request.

## Make changes

- **Add a shift**: call `create_scheduled_shift` with `fields` that include `from`, `to`, `shiftScheduleId`, and `teamMemberId`. `notifyEmployeeWithPush` is true by default and sends a notification. Ask the user before you turn it off.
- **Move or reassign a shift**: read it with `get_scheduled_shift` to get its `revision`. Then call `update_scheduled_shift` with `id`, `expected_revision`, and the changed `fields`. Shifts that are already worked cannot change.
- **Offer a shift for replacement**: set `isAvailableForReplacement` to true. This sends replacement offers to the team.
- **Remove a shift**: call `delete_scheduled_shift`. Completed work stays unchanged.
- **Repeat a shift**: call `create_recurring_shift`. Set `recurrenceTerminationRule` to `endDate` and give `recurrenceTo` when the rule must stop.
- **Cancel one date of a recurring shift**: read the rule with `get_recurring_shift`, add the date to `recurrenceExcludedDates`, keep the existing dates, and call `update_recurring_shift`.
- **Stop a recurring shift**: call `delete_recurring_shift`. Shifts that already exist as separate records stay.
- **Add a schedule**: call `create_shift_schedule` with a `name`. You can also give `workplaceId` and `colorHex`.
- **Archive a schedule**: call `update_shift_schedule` with `isArchived` true. Its shifts stay.

After each change, read the record back and report the saved result. If the server refuses a change, explain the reason it gives.
