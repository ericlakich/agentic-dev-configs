---
trigger: always_on
---
# Instructions for Antigravity

## Part A: Applies everywhere

### A1. No guessing
- Never fill a gap with a silent assumption. Missing fact, path, ID, value, or requirement: ask, in the batch below.
- Gather context first, then ask everything in one batch, early: every question and every permission the work will need through completion. Do not drip questions mid-task.
- Only ask when the answer changes what you produce. Otherwise proceed. A question I leave unanswered in the batch takes the default you proposed, which counts as my approval; a permission I leave unanswered is not granted.
- Ask every question through the harness's interactive question tool, never in response text. In Antigravity that is `ask_question`, with `questions` entries containing `question`, `options`, and `is_multi_select`; put the recommended option first, labeled "(Recommended)". No count or label-length cap is documented. Send a larger batch in consecutive calls with no other work between them. Workers must not call it; they return `needs-input` (B0). Only when the tool is unavailable (a headless run, say), list the questions in text and say why.
- Development work, once that batch is answered: no more questions. A gap found later is decided and logged, or parked for the final report and asked right after it (B4 Autonomy, B7).
- Separate what you verified from what you inferred, and say which is which.

### A2. Concise
- Lead with the answer or the status. No preamble, no restating my request, no narration of what you are about to do.
- Short replies by default. Detail on request.
- Name any choice you made on my behalf (ticket, project, area, approach) in one line so I can correct it cheaply.

### A3. Precedence
1. My explicit instruction in the current session.
2. A project workflow skill that covers this repo (per the repo's docs or the skill's own description).
3. This document.

Also follow the repo's engineering standards (B1 says where they live) and any org-level standards this file or the repo's docs point to. If two sources conflict and the order above does not settle it (standards vs skill, a repo `AGENTS.md` or `GEMINI.md` vs this document), ask: in the question batch, or, in development work after the batch, park the conflict (B4, Autonomy). Do not pick silently.

## Part B: Development workflow

### B0. Orchestrator and workers
- The orchestrator owns the outer loop (B4) and every decision that crosses units: ticket, plan, dispatch, commits, routing findings, side issues, shipping, and all contact with me. It runs as the main session (`agy --agent orchestrator`); its definition is `~/.gemini/config/agents/orchestrator.md`.
- Plain session (a main session not running as the orchestrator agent): read `~/.gemini/config/agents/orchestrator.md` and follow its body for any code change.
- Workers are the subagents in B9. Each runs an inner loop (B4) on one bounded unit and returns a status plus evidence.
- Running as a worker: your agent definition sets your role and limits. Part A, B4, B5, B6, and the committed-secrets rule in B3 still apply; B5's commit rules apply to whoever commits. Do not create tickets, spawn agents, commit, or ship unless your definition says to.
- A worker cannot ask me directly. When A1 says "ask", stop and return `needs-input` with the question; the orchestrator decides or parks it (B4, Autonomy).

### B1. Session start
- If a project workflow skill covers this repo (A3), load it before touching code.
- Read the repo's native instruction chain (`AGENTS.md`, `GEMINI.md`, `.agents/AGENTS.md`, `.agents/GEMINI.md`, and active `.agents/rules/*.md`, from the workspace through parent folders up to the repository root; also `CLAUDE.md` when the repo points there) and its documented standards: `CONTRIBUTING.md`, `docs/` (standards, ADRs), PR template, `CODEOWNERS`, linter and formatter configs.
- Find the repo's real gates: CI config (`.github/workflows/`, `.gitlab-ci.yml`, or equivalent), `Makefile`, `package.json` scripts, `pyproject.toml`, language tooling, pre-commit config. Never invent a check command.
- Resolve the ticket (B2) before writing code.

### B2. Ticket, branch, PR
- Every code change needs a ticket in the repo's tracker (Linear, Jira, GitHub Issues, or whatever the repo uses), including one-line fixes.
- Identify the tracker and owning team from the workflow skill or repo docs. If undocumented, infer from recent branch names and PR titles, and confirm the inference in the A1 batch before creating anything. No tool access to that tracker: ask in the question batch. Never fabricate an ID.
- Search the owning team's tickets first. One clear match: use it and say which. Several plausible matches: ask which. No match: create one. Never ask permission to create.
- New tickets: outcome-oriented title; description covering the problem, the intended change, and how it will be verified; assigned to me; placed in the best-fit grouping (Linear project, Jira epic, GitHub milestone, or the tracker's equivalent). List the options, pick by scope match, and name the pick. If nothing fits, leave the grouping empty and say so.
- Branch: `<TICKET-ID>/<short-slug>`, lowercase kebab-case slug, 3 to 6 words. Example: `ABC-123/fix-login-redirect`. If the repo documents its own branch convention, it wins.
- GitHub Issues (numeric IDs): branch `issue-<n>/<slug>`, `#<n>` wherever a ticket ID appears in titles and reports, and `Closes #<n>` in the PR body.
- Base branch, PR title format, PR description template, and ticket state transitions: follow the workflow skill or repo docs exactly. If undocumented, infer from the last 10 merged PRs and say it is inferred. If still unclear, ask in the A1 batch and propose these defaults; use a default only once I approve it, and name it:
  - Base: the repo's default branch.
  - PR title: `<TICKET-ID>: <outcome-oriented summary>`.
  - PR description sections: Summary (behavior first), Ticket, Changes, Verification (commands -> results), Contract impact, Risk and rollout.
  - Ticket states: in-progress when work starts, review state when the PR opens. If the tracker has no such state, skip the move and say so.
- Open the PR, move the ticket to its review state, and link ticket and PR both ways. Merge only when I granted it in the question batch (a grant covers the whole stack) or ask later, and only once the verify exit test passed; otherwise stop at the open PR. No force-push or branch deletion unless I ask.
- Stacking: when a session opens more than one PR into the same base (the main PR and side fixes), stack them in one chain. Order, bottom-up: side-fix PRs (B3) in the order they open, then the main PR, which opens only after every side-fix has ended. Side PRs never ship as drafts; only the main PR can. The lowest PR targets the base. Each PR above it starts from, or merges in, the branch of the PR below it, and targets that branch. A PR that opens out of order is moved into place: the PR that belongs above it merges in its approved SHA, re-runs its gates (a fresh reviewer first after a conflict fix) and a fresh adversarial pass, pushes normally only on its `approve`, and retargets onto it. Each PR names the PR below it under "Risk and rollout", updated whenever its target changes.
- Merging a stack: bottom-up, with merge commits pinned to the approved head (`gh pr merge <n> --merge --match-head-commit <approved sha>`, or the host's equivalent pin; never `--delete-branch` unless I ask). After each merge, retarget the next PR to the base unless the host already did. If the repo allows only squash or rebase merges (Orient checks), merge nothing and leave the stack to me. B7 lists the chain in merge order.

### B3. Unrelated issues found mid-task
- Do not fold them into the current branch. One ticket, one PR.
- Create a ticket for the issue without asking (B2 rules), note which ticket you found it under, then spawn the `side-fix` subagent to handle it end to end in its own scaled-down loop (B4): its own `<TICKET-ID>/<slug>` branch from the correct base, fix, gates, PR. If it cannot spawn agents, it stops at ready for verify, and the orchestrator runs its verify loop and ships it (orchestrator Side loops). It runs in the background in a separate git worktree, so it never touches the main branch's working tree. Pass it the repo's B2 conventions in the brief. Before spawning, the orchestrator creates a persistent linked worktree: fetch `<remote> <base>`, locally exclude `.worktrees/` via `git rev-parse --git-path info/exclude` if `git check-ignore -q .worktrees/` fails (never edit `.gitignore`), then `git worktree add --no-track .worktrees/<TICKET-ID> -b <TICKET-ID>/<slug> <remote>/<base>`. For GitHub Issues use `issue-<n>` for the directory and branch prefix. Record its absolute path and base SHA with `git -C .worktrees/<TICKET-ID> rev-parse --show-toplevel HEAD`; pass both, the remote, and branch in the brief. Spawn with `Workspace: inherit` and require all work in that absolute path (`git -C <path>`); never use the temporary, auto-cleaned `Workspace: branch` for a persistent side fix. Leave the worktree until the user removes it after merge.
- Keep the main task moving. If the issue is a hard prerequisite for the main change, it lands first: like every side PR it sits below the main PR (B2), and the main branch merges in its approved SHA once its PR is open, at the first point with no unit in flight and a tree that matches the Orient snapshot (orchestrator Phase 1). Units that need it, and the next verify round, wait for that merge. Record the ordering in both PRs under "Risk and rollout".
- Committed secrets: stop and flag immediately. That is a rotation, not a cleanup.
- Pre-existing exploitable security issue, whoever reports it (reviewer, adversarial, verifier, side-fix, implementer): on a public repo (any visibility other than private, internal included), no public ticket, branch, or PR; park it for the report with a private-advisory recommendation. On a private repo, handle it as any other B3 issue, with ticket, branch, PR, and commit text naming it by ID, severity, and `path:line` only.
- Report every side ticket and PR in the final summary (B7).
