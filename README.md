# My Claude Code preferences

[`claude/CLAUDE.md`](claude/CLAUDE.md) is my personal instruction file for [Claude Code](https://docs.claude.com/en/docs/claude-code). Claude Code reads `~/.claude/CLAUDE.md` at the start of every session, in every project, so these rules describe how I like to work regardless of the codebase.

## How I use it

The file in this repo is the source of truth. My home directory links to it, with the existing file moved aside first because `ln -s` won't replace it:

```bash
mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
ln -s ~/ai-coding-setup/claude/CLAUDE.md ~/.claude/CLAUDE.md
```

The link stores the path as given, so it breaks if this repo is moved.

Project-specific conventions live in each project's own `CLAUDE.md`, not here.

## What's in it

- **Design:** Command-Query Separation; pure functions apart from side effects.
- **Fixing bugs:** test first; reproduce the bug with a failing test, then fix it.
- **Comments:** only for a non-obvious *why*; explanations go in commits.
- **Commits:** gitmoji shortcodes, and follow-up commits instead of amending.

## Feedback welcome

I'd love to hear from you, through an issue or a pull request:

- Is each rule clear enough for an AI to follow, or could it be misread?
- Is anything here too specific to me, or a rule you'd disagree with?
- What's in your own `CLAUDE.md` that you'd recommend?
- What would you cut? A short file is followed more reliably than a long one.
