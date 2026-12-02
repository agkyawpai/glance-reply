# Changelog

All versions are of the `status-reply` plugin.

## 1.6.0 — 2026-12-02

- New rule: any assumption, guess, skipped step or workaround always gets its own line ("Assumed: …" / "Workaround: …"), so a short reply never makes a guess look like a fix (thanks to a Reddit comment).

## 1.5.0 — 2026-11-30

- Empty sections are left out. [key point] and [what i have to do] always show, so short answers stay short (thanks to a Reddit comment).

## 1.4.0 — 2026-11-30

- New **[key point]** section first: one bold line, the most important thing.
- New **[next steps]** section: what Claude will do next.
- Repo renamed from `claude-skills` to `glance-reply`; marketplace renamed from `team-skills` to `glance-reply`.
- MIT license; README in Myanmar too.

## 1.3.2 — 2026-11-30

- New Burmese headings.

## 1.3.1 — 2026-11-30

- The session-start reminder carries the focus rules too.

## 1.3.0 — 2026-11-30

- Focus rules for readers who skim (including ADHD): bold top line, at most 5 bullets per section, about 15 words per bullet.

## 1.2.0 — 2026-11-30

- Burmese headings for Burmese messages.

## 1.1.0 — 2026-11-30

- Every reply uses the format (session-start hook), not only status questions.

## 1.0.0 — 2026-11-30

- First version: four-section status replies.
