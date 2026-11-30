# team-skills

Claude Code plugins for our team.

## status-reply

Claude writes **every reply** in four fixed sections (a session-start hook makes this the default, no need to ask):

- **[waiting]**: what is still in progress or blocked, and on what
- **[finished]**: what was completed since the last reply
- **[what i have to do]**: actions only you can take
- **[what to tell team]**: what to pass on to colleagues, ready to copy

For a message in Burmese the headings are Burmese too: **[စောင့်နေတုန်း]**, **[ပြီးသွားတဲ့ဟာတွေ]**, **[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**, **[team ကို share ရမယ့်ဟာတွေ]**.

Every reply starts with one bold line (the most important thing), then the four sections with at most 5 short bullets each, so it reads in under 30 seconds. It is written for people who skim or find long text hard to follow (for example ADHD), without dropping anything important: detail goes in links and PRs.

### Install

In Claude Code:

```
/plugin marketplace add agkyawpai/claude-skills
/plugin install status-reply@team-skills
```

Start a new session: every reply now uses the four sections. Asking "status" or "where are we", or typing `/status-reply`, gives the same format.

### Update

```
/plugin marketplace update team-skills
```
