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

## Feedback welcome
