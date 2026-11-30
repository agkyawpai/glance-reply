# team-skills

Claude Code plugins for our team.

## status-reply

Claude answers status and progress questions in four fixed sections:

- **[waiting]**: what is still in progress or blocked, and on what
- **[finished]**: what was completed since the last reply
- **[what i have to do]**: actions only you can take
- **[what to tell team]**: what to pass on to colleagues, ready to copy

### Install

In Claude Code:

```
/plugin marketplace add agkyawpai/claude-skills
/plugin install status-reply@team-skills
```

Then ask "status" or "where are we", or type `/status-reply`.

### Update

```
/plugin marketplace update team-skills
```
