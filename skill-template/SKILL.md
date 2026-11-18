---
# The command you'll type: /skill-template. Use lowercase letters, digits and hyphens.
# Match the folder name so there's no confusion about which skill is which.
name: skill-template

# One sentence on what the skill does and when to use it. Claude reads this to decide
# whether the skill fits a request, so name the situations it's for.
description: Starter template. Replace this with what your skill does and when to use it.

# true = only runs when you type /skill-template. Claude never loads it on its own.
# Use true for skills with side effects (committing, deploying, sending) or ones you
# want full control over. Delete this line to let Claude pick the skill up automatically.
# Claude Code only: claude.ai uploads and the Skills API reject this field (see the README).
disable-model-invocation: true

# Optional: shown in autocomplete to hint at what to type after the command.
# Claude Code only, like disable-model-invocation above.
argument-hint: "[what to work on]"
---

# Skill name

One or two sentences on the goal. Say what "done" looks like.

## Input

The user typed: $ARGUMENTS

(Claude Code swaps the placeholder above for whatever you type after the command, so
`/skill-template the login screen` gives "The user typed: the login screen". Delete this
section if your skill takes no input.)

## Steps

1. First thing Claude should do. Be concrete: name the files, commands or checks.
2. Next step.
3. How to check the work before finishing.

## Rules

- Something Claude must always do.
- Something Claude must never do.

## Output

Describe the result you want back: a summary, a list of changes, a file, or a question
when something is unclear.
