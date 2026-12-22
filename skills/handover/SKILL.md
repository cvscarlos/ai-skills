---
name: handover
description: Use when asked to hand over work, save session state, transfer context or findings between sessions, combine parallel investigations, switch agents or providers, move work to another checkout or machine, or preserve enough context to resume after a long pause or session cleanup.
---

# Agent Handover

Write a standalone Markdown note that gives the receiving agent enough context to continue without the original chat. A handover preserves context, not the transcript or the working files.

## 1. Match the handover to the task

- **Resume work:** capture the objective, current state, decisions and their rationale, what didn't work, and the next concrete action. Include the branch or revision and the location of any uncommitted work when relevant.
- **Transfer context between sessions:** focus on decisions, verified findings, and open questions the receiving session needs. If combining multiple sessions, label findings by source and flag disagreements or overlap to reconcile. Transferring context does not imply merging branches or changing code.
- **Pause or archive:** assume the source session may be gone. Put enough evidence and rationale in the note to resume without it; session references are optional pointers. If the note or work exists only in an ignored directory, temporary worktree, or local checkout, identify what won't travel or survive cleanup and tell the user what needs preserving separately.

## 2. Gather relevant state without changing the work

For code work, use `git status --short`, `git branch --show-current`, and `git rev-parse --short HEAD` to identify the checkout and revision. Use `git diff --stat` and `git diff --cached --stat` when relevant; name the important untracked files too. If a PR is part of the task, record its link and base. For a context-only handover, skip Git and PR details that don't help the recipient.

Do not commit, stash, push, merge, or move working files just to create a handover. Record where local changes live and whether the recipient can access them. A note that lists uncommitted edits does not back them up.

## 3. Write a new, uniquely named file

Use the repository's ignored `tmp/` directory, or the location the user specifies. Default to `tmp/HANDOVER-<short-topic>-<UTC-timestamp>.md` (for example, `tmp/HANDOVER-import-retry-20261216T153000Z.md`). Use a short kebab-case topic that distinguishes the work, not just the project or branch name. Create the file without overwriting an existing one. If the name is taken, append `-2`, `-3`, and so on before `.md`, and use the first free name.

Include the parts of the template that matter. Keep verified facts distinct from hypotheses; don't infer that tests passed or that a decision was agreed. Include non-obvious commands or constraints the recipient needs, but point to existing docs for routine setup. Omit credentials and raw sensitive data.

## Template

```markdown
# Handover: <topic>

> **Date:** <UTC date>
> **Source:** <checkout and branch/revision, PR, or session label, where relevant>

## Objective

<What the receiving session is picking up and why.>

## State and evidence

- <What is done, in progress, or blocked; relevant files, commits, or verification results.>
- <Local changes or files the receiving session needs separately.>

## Decisions and gotchas

- <Decision and rationale; verified findings with pointers to evidence.>
- <Failed approaches and why they were dropped; disagreements or assumptions still to verify.>

## Next steps

1. <First concrete action, including what to read or verify before proceeding.>

## Resume dependencies

- <Anything the reader needs that the note does not preserve, or that may disappear before they resume.>
```

Return the exact saved path and a ready-to-paste continuation, such as `Read /path/to/repo/tmp/HANDOVER-import-retry-20261216T153000Z.md and continue from Next steps.` Call out any files or work the note does not preserve.
