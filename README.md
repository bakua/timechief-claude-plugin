# TimeChief for Claude

TimeChief is a time tracking and shift scheduling app for teams. This plugin connects Claude to your TimeChief account. Claude can then answer questions about recorded work hours, record and correct completed work entries, and plan shifts.

## Connect

1. Add the TimeChief plugin in Claude.
2. Connect the TimeChief connector when Claude asks.
3. Sign in with your TimeChief account and choose a team.
4. Choose the permissions that Claude can use. Read access is selected by default. Entry changes and shift changes are separate permissions.

You can review and revoke the connection at any time in the TimeChief app under Settings → AI integrations.

## Install in Claude Code

Run these commands in Claude Code:

```
/plugin marketplace add bakua/timechief-claude-plugin
/plugin install timechief@timechief
```

Then run `/mcp`, select `timechief`, and sign in.

## Use it

Ask questions in normal language. For example:

- "Did George work yesterday?"
- "Show my recorded hours for this week."
- "Add a work entry for yesterday from 09:00 to 17:00."
- "Move Anna's Friday shift to start at 10:00."

The plugin includes three skills:

- **check-work-hours** finds team members and reads their recorded work for a date range.
- **record-work-entries** creates, corrects, and archives completed work entries.
- **plan-shifts** reads and changes shift schedules, one-off shifts, and recurring shifts.

Claude asks for your confirmation before it changes data.

## Access and permissions

Access follows your role and your team's rules in TimeChief. Employees see only what the app lets them see. Locked periods, deletion rules, and supervisor assignments stay in force. Only administrators and supervisors can change shifts. Running timers and pay settings stay in the TimeChief app.

## Data

The plugin sends your requests to the TimeChief server at `agentapi-653gnngcqq-uc.a.run.app`. It reads and writes only the team that you choose when you connect. It reads names, roles, work entries, work sites, and shifts. It does not read pay rates or private contact details. The plugin itself stores no data. The [TimeChief privacy policy](https://www.timesheetapp.co/privacy_policy.html) describes how TimeChief handles your data.

## Support

Contact TimeChief at [www.timechief.com/contact](https://www.timechief.com/contact) or `hello@timechief.com`.
