---
name: quality
description: Run the code-style, ui-smells, writing-style, and ste skills on the current changes, one subagent after the other.
---

# Quality

Compare the changes with each style skill. Each skill gets its own subagent. The subagents run one after the other. Do not run them at the same time. Each subagent edits the files that the next subagent reads.

## Scope

- If the user gives arguments, examine those files or paths.
- If there are no arguments, examine the uncommitted changes: `git diff HEAD` and the untracked files.

Get the file list one time, before you start the first subagent. Give the same list to each subagent.

## Order

1. `code-style`
2. `ui-smells`
3. `writing-style`
4. `ste`

`ste` runs last because on grammar it wins over `writing-style`.

## Each step

Start one subagent with the Agent tool. Wait for its result. Then start the next subagent. Put the skill name and the file list into this prompt, then use it:

```
Load the `<skill>` skill with the Skill tool. Then examine these files with it:

<file list>

Examine only the changed lines, not the full file. Fix each violation in place.
Do not change behavior. Do not change lines that the skill does not cover.
Reply with one line for each file: `path: what changed.` If nothing changed, reply `No changes.`
```

If a subagent fails, stop. Do not start the next subagent. Tell the user which skill failed and why.

## Report

After the last subagent stops, show one block for each skill, in run order. Each block contains the result lines of its subagent. Do not commit.
