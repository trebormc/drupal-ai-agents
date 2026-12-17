---
description: Cross-harness delegation — when the main conversation hands a task to another AI harness (OpenCode, Claude Code, Codex) with ai-delegate, how to brief it, and how to trust the result
---

# Cross-Harness Delegation

This rule is for the main conversation only. A subagent or a delegated session never
delegates again (`ai-delegate` refuses with exit 4).

Your own subagents keep your context small but run on your harness and its models.
`ai-delegate` sends one task to the harness `.env.agents` names for that role. That
harness can be cheaper, faster or local, or it can bring a different model family for
an independent review. It starts with an empty context, and only its final report
comes back to you.

## Is it configured

Read the settings once per session:

```bash
grep HARNESS /agents-data/delegation.env
```

No file, or every role `self`: delegation is off. Use your own subagents as
usual and skip the rest of this rule.

| Role | Setting | Use it for |
|---|---|---|
| `delegate` | `AI_DELEGATE_HARNESS` / `AI_DELEGATE_TIER` | Routine work you have already analysed: explore an area and summarise it, apply a written plan, generate tests from a spec, mechanical refactors |
| `review` | `AI_REVIEW_HARNESS` / `AI_REVIEW_TIER` | Independent read-only review of a finished change, or a second opinion when you doubt your own conclusion |
| `visual` | `AI_VISUAL_HARNESS` / `AI_VISUAL_TIER` | Second opinion on screenshots: layout, legibility, interaction problems. Save the screenshots under the project root first: it is the only path both containers share |

A role set to `self` means no cross-harness delegation for it: use your own subagent
(`code-explorer`, the specialists, `code-review`, `visual-analyzer`) as usual. The
command exits 3 in that case, and 5 when the target harness is not reachable. Both
mean you fall back to your own subagent, not that the task failed.

## When to delegate

- **Do** delegate work that is heavy to read or to produce but light to brief. Examples:
  sweeping a large area to summarise it, implementing a plan that already names the
  files and the change, or reviewing a diff.
- **Do** send the final review of a significant change to `review` when it is not
  `self`. Give it the diff and the requirement, never your conclusion. A reviewer
  handed your hypothesis tends to confirm it.
- **Do not** delegate a one-line edit, a command, or reading one known file. A
  delegated session starts cold: no cache, no history. Do not delegate a task that
  needs the conversation's context either; writing that context into the brief
  costs more than doing the task.
- **Do not** delegate the decision itself. The analysis that decides *what* to do
  stays with you; the delegate executes or reports.

## The brief

The delegated session knows only the brief. Write it to a file and pass it:

```bash
cat > /tmp/brief.md <<'EOF'
GOAL: <one line: what done looks like>
CONTEXT: <paths, the relevant decision already taken, constraints>
SCOPE: <files it may touch; what it must not touch>
VERIFY: <the command whose output proves it worked>
RETURN: <what you need in the report to take the next decision>
EOF
ai-delegate --role delegate --brief /tmp/brief.md
```

The command prints one header line (harness, model, exit code, log path) and the
`## REPORT` block: STATUS, SUMMARY, FILES, EVIDENCE, QUESTIONS. The full transcript
stays in the log file; open it only when the report is not enough.

## Trusting the result

- Cheaper models are wrong with the same confidence as right. Run the VERIFY command
  yourself before you build on a `done`, and read the changed ranges it lists.
- `partial`, `blocked`, a missing REPORT block or a non-zero exit is not done. Read
  the log tail, then retry with a narrower brief or do it yourself. Do not resend the
  same brief.
- One writer per tree: never run a `delegate` that edits files in parallel with your
  own edits or another delegate's. Read-only roles (`review`, `visual`) may run in
  parallel with anything.
- Say in your summary which steps ran on which harness, so the user can tell where
  each result came from.
