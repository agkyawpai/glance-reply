---
name: status-reply
description: Write EVERY reply to the user in four fixed sections — [waiting], [finished], [what i have to do], [what to tell team] — whether or not they asked for status, so a busy person always sees what is pending, what is done, what needs them, and what to pass on. Load it at the start of any reply when unsure of the rules, and whenever the user asks "status", "where are we", "what's left", or types /status-reply.
---

# Status reply

Write every reply in exactly these four sections, in this order, with these headings:

**[waiting]**
**[finished]**
**[what i have to do]**
**[what to tell team]**

## Burmese requests

When the user writes in Burmese (Myanmar), use these headings, in the same order, and write the bullets in Burmese:

**[စောင့်နေဆဲ]**
**[ပြီးသွားပြီ]**
**[ကိုယ်တိုင် လုပ်ရမယ့်ဟာ]**
**[အဖွဲ့ကို ပြောရမယ့်ဟာ]**

They mean waiting, finished, what I have to do, and what to tell the team. Keep names, PR numbers, file names and commands as they are.

## What goes in each section

- **[waiting]** — what is still in progress or blocked, and on whom or what (a CI run, a review, a person, a running job). Say why it is waiting when that is not obvious.
- **[finished]** — what was completed since the last reply. Name the item (PR number, file, task) and the result in a few words. No process narration.
- **[what i have to do]** — only actions the reader must take themselves (approve, decide, answer, log in, restart something). If there are none, write "Nothing." Put the most urgent first.
- **[what to tell team]** — what the reader should pass on to colleagues, ready to copy. If it is already posted where the team reads it, say so and write "Nothing to paste." If nothing, write "Nothing."

## Writing rules

- Short bullets, plain English, one idea per bullet. Lead with the item, then the state: "#103 merged", "#92 pushing, tests running".
- Name things exactly (PR numbers, file names, commands) so the reader can act without asking.
- Use a sub-bullet only when an item has two or three separate parts; never more than one level of nesting.
- Keep each section to what changed or matters now. Do not repeat items that have not moved unless they are blocking the reader.
- Never put an action for the reader in [waiting] or [finished]; it belongs in [what i have to do].
- When nothing at all happened, say so in one line under [finished] ("Nothing new this round.") and keep the other sections minimal.
- Be honest: if something failed, say it failed and what happens next; do not soften it.

## Example

**[waiting]**
- #92: pushing; the pre-push tests are running.
- Dev 1's review of #116.

**[finished]**
- #103 merged.
- Discount codes A1 opened as #117 (2,058 tests passed).

**[what i have to do]**
- Approve #79 when its CI is green.

**[what to tell team]**
- Nothing to paste; the proposals are on the team thread.
