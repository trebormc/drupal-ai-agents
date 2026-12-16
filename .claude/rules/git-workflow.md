---
description: Git workflow rules — git write access is controlled by configurable flags
---

# Git Workflow

Git write access is **configurable per environment** through two flags in
`.env.agents` (`GIT_ALLOW_COMMIT` and `GIT_ALLOW_OPERATIONS`); both default to
nothing allowed. The section below reflects the policy currently in effect in
this environment — it is generated at sync time, so treat it as authoritative.

${GIT_POLICY}

## Always

- Present a clear summary of all file changes and list the modified files.
- Suggest clear commit messages in Conventional Commits format, always in English,
  referencing Beads task IDs (e.g. `"feat(mymodule): add feature X (bd-a1b2)"`) —
  generate them with the **commit-message** skill.
- Never rewrite or destroy remote history: no force-push and no remote-branch
  deletion, whatever the flags allow.
- When a git write is blocked, do not try to work around it — present the
  changes and let the user run the command manually.
- The Bash guard in `.claude/settings.json` matches substrings anywhere in the command,
  heredoc bodies included: a prompt or script whose text says "git commit" or ends in
  `rm -rf ` is blocked, and every step of that command chain is lost with it. Write such
  files with the Write tool and keep deletions out of the chain.
