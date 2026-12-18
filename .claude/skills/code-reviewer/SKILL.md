---
name: code-reviewer
description: Reviews the bookmark app's own code - the render template, the localStorage helpers and the Jest suite. Use when asked to review a change to create-bookmark.html or bookmark-utils.js, or before committing one. For a general diff review use /code-review instead.
---

## What actually breaks in this app

* **The render template.** `create-bookmark.html` builds a string and assigns it to
  `innerHTML`. Every field interpolated from a bookmark must pass through
  `escapeHtml`. Check each `${...}` in that template, not just the ones that look
  like text.
* **Link schemes.** A saved URL ends up in an `href`. `escapeHtml` does not stop a
  `javascript:` scheme - `normalizeUrl`'s allowlist is what does. Any new code path
  that writes an `href` goes through it.
* **Stored data is untrusted input.** `loadBookmarks` parses whatever is in
  `localStorage`; it can be absent, corrupt, or not an array. New readers keep the
  guard and the `backupCorruptValue` path.
* **DOM access in `bookmark-utils.js` breaks Jest.** It is loaded by `require` with
  no DOM. See `CLAUDE.md`.
* **Tests that re-implement app logic.** The rule in `CLAUDE.md` is the one that
  matters here; `test-gap-auditor` is the tool for checking it.

Also flag functions doing several unrelated things, and names that don't say what
they hold.

## Output Format
Structure your review as:
1. **Summary** — one sentence overview
2. **Issues** — bullet list, severity (high/medium/low)
3. **Suggestions** — optional improvements (not blockers)
