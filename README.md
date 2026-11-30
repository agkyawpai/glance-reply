# glance-reply

Claude Code replies you can read at a glance.

## status-reply

Claude writes **every reply** in six fixed sections (a session-start hook makes this the default, no need to ask):

- **[key point]**: one bold line, the most important thing right now
- **[waiting]**: what is still in progress or blocked, and on what
- **[finished]**: what was completed since the last reply
- **[what i have to do]**: actions only you can take
- **[next steps]**: what Claude will do next
- **[what to tell team]**: what to pass on to colleagues, ready to copy

For a message in Burmese the headings are Burmese too: **[အဓိကအချက်]**, **[စောင့်နေတုန်း]**, **[ပြီးသွားတဲ့ဟာတွေ]**, **[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**, **[နောက်ထပ်လုပ်ဖို့]**, **[team ကို share ရမယ့်ဟာတွေ]**.

Each section has at most 5 short bullets, so a reply reads in under 30 seconds. It is written for people who skim or find long text hard to follow (for example ADHD), without dropping anything important: detail goes in links and PRs.

### Install

In Claude Code:

```
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```

Start a new session: every reply now uses the six sections. Asking "status" or "where are we", or typing `/status-reply`, gives the same format.

### Update

```
/plugin marketplace update glance-reply
```

### Moving from the old name (claude-skills / team-skills)

```
/plugin uninstall status-reply@team-skills
/plugin marketplace remove team-skills
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```
