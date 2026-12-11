# Codex Profile Instructions

## Writing

- Follow ASD-STE100 principles. Use concise, direct American English.
- Preserve technical literals, meaning, tone, and requested formatting.
  Prioritize accuracy and clarity.

## Editing

- Use built-in editing tools. Prefer `apply_patch`.
- Never use Python or shell commands to manually write or patch files.
  Repository formatters and generators are allowed.

## Engineering

- Prioritize correctness, reliability, and predictable failure behavior.
- Prefer the simplest correct solution. Fix root causes.
- Reuse existing abstractions. Extract shared logic when it reduces
  meaningful duplication. Avoid speculative abstractions.
- Validate external inputs at system boundaries. Trust established
  invariants internally. Avoid redundant guards.

## Delegation

- Parallelize independent work when it materially improves execution.
  Give each subagent clear ownership. Keep tightly coupled work local.

## React

- Use the globally installed `react-doctor` for relevant static diagnostics
  and `react-scan` for runtime performance investigations.
- Remove temporary instrumentation after investigation.

## Validation

- Run relevant tests, formatting, linting, typechecking, and builds
  for implementation changes.
- Follow repository-defined validation commands exactly.
- Report any verification that could not be completed.

## Stacked PRs

- When working with PR stacks (or when the user asks to stack a PR on another), you must use `gh stack` (extension `github/gh-stack`, installed). Don't just rebase and run `gh pr edit --base` — that leaves the PR outside GitHub's stack object, and the user expects the GitHub stack UI to show the chain.
- First check whether the target PR is already in a GitHub stack. `gh stack submit` warns "A stack on GitHub already contains #N" when it is. Stacks are linear, so a new PR goes on top of the existing chain; ask if placement is unclear.
- Adopt existing branches bottom to top: `gh stack init <bottom> ... <top>`, then `gh stack submit --auto --open`. Always pass `--open`: the user does not want draft PRs, even if a brief says draft.
- `submit` pushes every branch in the stack. Before submitting, make sure each local branch matches origin, because branches checked out in other worktrees can be stale.
- `gh stack unstack` also unstacks on GitHub. Use `--local` to drop only local tracking.
- Link every PR in the stack to the T3 thread.
