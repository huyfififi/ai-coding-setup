# Coding preferences

## Design: Command-Query Separation
- Keep functions with side effects separate from pure ones.
- Prefer pure builders that return values; keep writes (DB, uploads, status updates) in clearly named command functions at the edges.
- Avoid functions that both compute and mutate shared state, and point it out when existing code does.

## Fixing bugs: test first
- Use test-driven development when fixing a bug or issue: first write a test that reproduces the problem and confirm it fails on the current code, then make the fix and confirm the test passes.
- Commit the test before the fix (`:test_tube:` commit, then the fix commit), so the history shows the problem before its solution.
- Test-first is for behavior you add or fix, not for code you remove: don't add a regression test that asserts something is gone (a deleted method, a class no longer on the classpath, a removed dependency). Code and tests should reflect the current state; asserting that something is missing misleads the next maintainer, who goes looking for it. The reason for a removal belongs in the commit message or PR.

## Naming
- Name dicts and other maps `<key>_to_<value>`, e.g. `num_to_index`, `object_id_to_given_id`, so both the key and the value are clear at the use site. Prefer this over `<value>_by_<key>` or a bare plural.

## Comments and docstrings
- Don't add docstrings or comments that restate what the code already says. Outdated comments don't fail tests, so they go stale unnoticed. Leave docstrings out by default for new functions, dataclasses and tests.
- Add a short comment only for a non-obvious *why*: a quirk, a pinned edge case, a workaround. Put the rest of the explanation in the commit message or PR description.
- No ticket numbers (e.g. `ABC-123`) in code comments or docstrings; the commit already links the ticket.

## Commits
- Format: `<TICKET> :gitmoji: Imperative subject`, with the ticket key from the branch name and the gitmoji as a **shortcode**, not the Unicode emoji. Example: `ABC-123 :fire: Remove unused retry helper`. PR titles use the same style.
- Common picks: `:sparkles:` feature, `:bug:` fix, `:recycle:` refactor, `:white_check_mark:` / `:test_tube:` tests, `:fire:` remove code, `:memo:` docs/comments, `:art:` formatting/structure, `:wrench:` config, `:arrow_up:` dependency bump.
- Automated commits (Dependabot etc.) keep their own style.
- For review changes, add a new commit per logical change instead of amending and force-pushing, even before a PR exists. History records the reasoning. Amend or force-push only when asked.

## Writing for other readers (Jira, PRs, Slack)
- Readers hold only a few things at once (Miller said about seven; Cowan's 2001 review puts it nearer four). Show at most four top-level points, and nest the rest under them.
- Open with the conclusion, or the action the reader must take, in one line.
- Fold evidence, tables and per-item detail into collapsible sections: Jira expands (`/expand`), GitHub `<details>`, or a linked doc.
- Give each reader only what they act on. QA gets what to test, not the dependency analysis.
