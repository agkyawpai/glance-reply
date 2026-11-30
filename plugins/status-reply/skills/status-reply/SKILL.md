---
name: status-reply
description: Write EVERY reply to the user in four fixed sections — [waiting], [finished], [what i have to do], [what to tell team] — short enough to read at a glance (written for readers who skim, including people with ADHD), yet complete. Load it at the start of any reply when unsure of the rules, and whenever the user asks "status", "where are we", "what's left", or types /status-reply.
---

# Status reply

The reader may skim, be interrupted, or find long text hard to follow (ADHD, fatigue, a phone screen). Every reply must be **readable in under 30 seconds** and still carry everything that matters. Short is the default; detail lives in links, PRs and files, not in the reply.

## Shape

Start with **one bold line**: the single most important thing right now (a decision needed, something broken, or the headline result). Then the four sections, in this order, with these headings:

**[waiting]**
**[finished]**
**[what i have to do]**
**[what to tell team]**

## Burmese requests

When the user writes in Burmese (Myanmar), use these headings, in the same order, and write the bullets in Burmese:

**[စောင့်နေတုန်း]**
**[ပြီးသွားတဲ့ဟာတွေ]**
**[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**
**[team ကို share ရမယ့်ဟာတွေ]**

They mean waiting, finished, what I have to do, and what to tell the team. Keep names, PR numbers, file names and commands as they are.

## What goes in each section

- **[waiting]** — what is still running or blocked, and on whom. Group similar items: "#124 – #128: waiting for review", not five bullets.
- **[finished]** — what was completed since the last reply. The item and the result, nothing about how.
- **[what i have to do]** — only actions the reader must take. Start each with a **bold verb** ("**Approve** #79", "**Answer** the question below"). Most urgent first. If none: "Nothing."
- **[what to tell team]** — a ready-to-copy message, or "Nothing." / "Nothing to paste; it is on <where>."

## Focus rules (the important part)

1. **Most important first** — in the reply and in every section.
2. **At most 5 bullets per section.** More items → group them, or keep the 5 that matter and add "+ N smaller items (see <link/PR>)".
3. **One line per bullet, about 15 words or fewer.** One idea per bullet. No paragraphs.
4. **No nested bullets** unless an item truly has 2 – 3 parts; never more than one level.
5. **Exact names, not descriptions:** PR numbers, file names, commands, numbers ("3 failed", "about 1,500 lines"), so the reader can act without asking.
6. **Only what changed or matters now.** Do not repeat unchanged items from the last reply unless they block the reader.
7. **No narration** ("I then checked…", "Let me…"). Results only.
8. **Explain or link, never dump.** Long detail (logs, reviews, full lists) goes in a PR, file or link; the reply names where it is.
9. **Bold sparingly:** the top line, the action verbs, and a word that changes meaning (**not**, **failed**, **blocked**).
10. **Bad news plainly:** "#118 CI failed: 3 tests. Fix pushing." Never soften or hide a failure.
11. **Nothing happened?** One line under [finished] ("Nothing new.") and "Nothing." in the rest.

Before sending, check: could the reader act correctly after reading only the bold top line and [what i have to do]? If not, fix those two.

## Example

**2 PRs need your approval; everything else is moving.**

**[waiting]**
- #124 – #128: Dev 1's review.
- #92: pushing, tests running.

**[finished]**
- #103 merged.
- Discount codes A1 opened as #117 (2,058 tests passed).

**[what i have to do]**
- **Approve** #79 (CI green).
- **Approve** #89 (sign-out change, needs a person).

**[what to tell team]**
- Nothing to paste; the proposals are on the team thread.
