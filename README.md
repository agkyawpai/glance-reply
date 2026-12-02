# glance-reply

Claude Code replies you can read at a glance.

**English** | [မြန်မာ](README.my.md)

## status-reply

Claude writes **every reply** in up to six fixed sections (a session-start hook makes this the default, no need to ask). **[key point]** and **[what i have to do]** always show; the others appear only when they have something in them.

- **[key point]**: one bold line, the most important thing right now
- **[waiting]**: what is still in progress or blocked, and on what
- **[finished]**: what was completed since the last reply
- **[what i have to do]**: actions only you can take
- **[next steps]**: what Claude will do next
- **[what to tell team]**: what to pass on to colleagues, ready to copy

For a message in Burmese the headings are Burmese too: **[အဓိကအချက်]**, **[စောင့်နေတုန်း]**, **[ပြီးသွားတဲ့ဟာတွေ]**, **[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**, **[နောက်ထပ်လုပ်ဖို့]**, **[team ကို share ရမယ့်ဟာတွေ]**.

**Languages:** only English and Burmese (Myanmar) for now. Other languages get the English headings.

Any assumption or workaround Claude made always gets its own line ("Assumed: …" / "Workaround: …"), so a short reply never hides a guess.

Each section has at most 5 short bullets, so a reply reads in under 30 seconds. It is written for people who skim or find long text hard to follow (for example ADHD), without dropping anything important: detail goes in links and PRs.

### Before and after

Before (a typical reply):

> I looked into the failing build. It turns out the test suite was failing because the date helper was using the local timezone, so I changed it to use UTC and re-ran everything. All 412 tests pass now and I pushed the fix to the branch. While I was there I also noticed the README still mentions the old install command, so you might want to update that, and it may be worth letting the others know the build is green again since they were blocked on it. Next I'm planning to look at the slow login page.

After (with status-reply):

> **[key point]**
> **The build is green again; the team can merge.**
>
> **[finished]**
> - Fixed the failing tests: the date helper now uses UTC (412 passed).
>
> **[what i have to do]**
> - **Update** the old install command in README.
>
> **[next steps]**
> - Look at the slow login page.
>
> **[what to tell team]**
> - "Build is green again, you're unblocked."

### Install

In Claude Code:

```
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```

To use it in the session you are in, run `/reload-plugins`, then type `/status-reply:status-reply` once. A new session (or `/clear`) loads it automatically. From then on every reply uses the sections.

### Update

```
/plugin marketplace update glance-reply
```

### Turn off or remove

```
/plugin disable status-reply@glance-reply     # turn off, keep installed
/plugin enable status-reply@glance-reply      # turn back on
/plugin uninstall status-reply@glance-reply   # remove
```

### Moving from the old name (claude-skills / team-skills)

```
/plugin uninstall status-reply@team-skills
/plugin marketplace remove team-skills
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```

### Privacy

The plugin is only text: a skill file and a session-start hook that prints a local Markdown file (`hooks/reply-format.md`). It makes no network calls and collects nothing.

### License

MIT: free to use, change and share. See [LICENSE](LICENSE) and [CHANGELOG](CHANGELOG.md).
