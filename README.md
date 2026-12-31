# TimeChief for Claude

TimeChief is a time tracking and shift scheduling app for teams. This plugin connects Claude to your TimeChief account. Claude can then answer questions about recorded work hours, record and correct completed work entries, and plan shifts.

## Connect

When you first use the plugin, Claude asks you to connect TimeChief. Sign in with your TimeChief account and choose the permissions that Claude can use. Read access is selected by default. Entry changes and shift changes are separate permissions.

New connections follow your current TimeChief team automatically, even if you change employers. If you have a personal team and an employer, TimeChief uses your employer's team.

An older connection stays with the team you approved. Reconnect once to use automatic team selection. You can review and disconnect older connections under Settings → AI integrations in TimeChief.

## Use it

Ask questions in normal language. For example:

- "Did George work yesterday?"
- "Show my recorded hours for this week."
- "Record my work yesterday from 09:00 to 17:00."
- "Move Anna's Friday shift to start at 10:00."

The plugin includes three skills:

- **check-work-hours** finds team members and reads their recorded work for a date range.
- **record-work-entries** creates, corrects, and archives completed work entries.
- **plan-shifts** reads and changes shift schedules, one-off shifts, and recurring shifts.

Claude asks for your confirmation before it changes data.

## Access and permissions

TimeChief checks your current role and permissions on every request. Employees can record their own completed work when their employer allows manual entries. Locked periods, deletion rules, and supervisor assignments stay in force. Only administrators and supervisors can change shifts. Running timers and pay settings stay in the TimeChief app.

## Data

The plugin sends your requests to the TimeChief server at `agentapi-653gnngcqq-uc.a.run.app`. It reads names, roles, work entries, work sites, and shifts that you can access. It does not read pay rates or private contact details. The plugin itself stores no data. The [TimeChief privacy policy](https://www.timesheetapp.co/privacy_policy.html) describes how TimeChief handles your data.

## Support

Contact TimeChief at [www.timechief.com/contact](https://www.timechief.com/contact) or `hello@timechief.com`.
