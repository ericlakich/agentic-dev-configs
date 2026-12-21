# agentic-dev-configs

User-level configuration for AI coding agents, one directory per tool. Each directory carries the same development workflow, an orchestrator, the same six worker subagents, and the same skills, written in that tool's native format. Where a tool lacks a capability the workflow relies on, the port adapts the mechanics and keeps the rules.

## Layout

| Directory | Tool | Global instructions | Subagents | Skills |
|---|---|---|---|---|
| [`Claude/`](Claude/) | Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/agents/*.md` | `~/.claude/skills/` |
| [`Codex/`](Codex/) | OpenAI Codex | `~/.codex/AGENTS.md` (orchestrator: `~/.codex/orchestrator.md`) | `~/.codex/agents/*.toml` | `~/.codex/skills/` |
| [`Cursor/`](Cursor/) | Cursor | Settings → Customize → Rules | `~/.cursor/agents/*.md` | `~/.cursor/skills/` |
| [`Gemini/`](Gemini/) | Gemini CLI | `~/.gemini/GEMINI.md` | `~/.gemini/agents/*.md` | `~/.gemini/skills/` |
| [`Copilot/`](Copilot/) | GitHub Copilot CLI | `~/.copilot/copilot-instructions.md` (orchestrator Autonomy and Side loops: `~/.copilot/orchestrator-reference.md`) | `~/.copilot/agents/*.agent.md` | `~/.copilot/skills/` |
| [`Antigravity/`](Antigravity/) | Antigravity (`agy`) | `~/.gemini/config/rules/*.md` | `~/.gemini/config/agents/*.md` | `~/.gemini/config/skills/` |
| [`OpenCode/`](OpenCode/) | OpenCode | `~/.config/opencode/AGENTS.md` | `~/.config/opencode/agents/*.md` | `~/.config/opencode/skills/` |

`Claude/README.md` explains the workflow in full. Each port's README has install steps, a table of differences from Claude, and known gaps. Install only the tools you use.

## The workflow

The global instructions file has two parts.

**Part A** applies to every task: never guess (gather context, then ask questions and permissions in one early batch, through the tool's interactive question tool, with text only as a fallback when it is unavailable), keep replies short, separate verified from inferred, and follow a fixed precedence (your instruction in the session, then a project workflow skill, then the global file).

**Part B** is the development workflow. Every change gets a ticket, a `<TICKET-ID>/<slug>` branch, and a PR. The work runs as agentic loops: gather context, act, check against ground truth (command output, test results, or a verdict from an agent that did not write the code), and decide. A loop repeats until its exit test passes, its budget runs out, progress stalls, or it needs your input.

| Agent | Role | Edits |
|---|---|---|
| `orchestrator` | Runs as the main session and owns the outer loop: ticket, plan, dispatch, commits, finding routing, ship, report | No product code; git state, ticket and PR text |
| `explorer` | Read-only research: file map, call chains, the repo's real gates and conventions | No |
| `implementer` | Builds one scoped unit, tests first; leaves the diff for the orchestrator to commit | In-scope files only |
| `reviewer` | Fresh-context adversarial review of a diff against the ticket and standards | No |
| `verifier` | Runs build, tests, lint, and type check exactly as CI does; reports raw results | No |
| `adversarial` | The last stage of every verify loop: attacks the finished change for security loopholes and exploitable issues; nothing ships as ready without its approval | No |
| `side-fix` | Takes an unrelated issue found mid-task to its own ticket, branch, and PR without touching the main working tree | Yes |

- **Outer loop.** The orchestrator runs intake, orient, plan, build, verify, ship, and report, and handles all contact with you. It gathers context first, asks one batch of questions and permission requests at plan time, then runs to the report without asking.
- **Inner loops.** Each worker runs its own loop on one bounded unit. Its report starts `Status: <done|partial|blocked|needs-input> after <n> passes: <reason>`. Workers never ask you anything; they return `needs-input`, and the orchestrator decides or parks it.
- **Verify.** An evaluator loop: each round, a fresh `reviewer` and a `verifier` check the full diff, and findings go back to an implementer as fix briefs. At most 3 fix rounds. Once they pass, a fresh `adversarial` agent attacks the change for exploitable issues, and its findings go back the same way. Its first pass is exhaustive; each later pass re-checks the prior findings and attacks only what changed since the previous one. Nothing ships as ready without its approval: from its first pass, every round counts against its own budget of 7, and when that runs out the main PR ships as a draft. PR text, ticket text, branch names, and commit messages cite its findings by ID, severity, and `path:line` only.
- **Workflow and security gates.** Workflow-control paths (each AI tool's folder, its agent files and MCP config, and instruction files such as `CLAUDE.md` and `AGENTS.md`) and git's own config and hooks are checked, best effort and after the fact (not a sandbox), each time an implementer returns and before every review; the question batch lists the ones the plan will touch so you can approve them up front. Unapproved and incidental: a fix brief removes the change (a file the session created is deleted, a tracked file that was clean before the session restored; a file already untracked, ignored, or changed before the session is never deleted, overwritten, or restored, and a change to it is parked). Unapproved but needed: parked, and the main PR ships as a draft. An approved change to hooks, settings, MCP config, skills, commands, or a spawned agent's definition also makes it a draft; only approved plain instruction-file changes proceed. Permission rules added to your local settings file are listed in the report for you to review, and a change to your user-level config files, or to the main checkout when the work runs in a separate worktree, is parked. A pre-existing security issue on a public repo is parked for the report with a private-advisory recommendation, never filed publicly.
- **Limits.** Every loop has a budget and a stall rule: stop when the same check fails the same way after two different fixes, or when a pass adds no new evidence. After the question batch, a gap with a safe, reversible option is decided and logged. When none exists, a budget runs out, or progress stalls, the orchestrator parks the affected work, finishes the rest, lists it in the final report's Parked section, and asks it right after the report. Only a committed secret interrupts.
- **Ledger.** The orchestrator tracks units, fix rounds, open findings, side tickets, PRs, decisions, and parked questions in a ledger. It re-posts the ledger at every phase change except into the report, and rebuilds from it after a context reset.
- **Stacked PRs.** When a session opens more than one PR into the same base, they form one stack: each PR targets the branch of the one below it. Side fixes sit below the main PR, which opens only after every side-fix has ended. Every stack merge gets a verifier and a fresh adversarial pass before the PR moves. Stacks merge bottom-up with merge commits, and only when you granted merge.
- **Model choice.** Where a tool lets the orchestrator pick a subagent's model per spawn, it picks the most cost-efficient model that can still meet the unit's exit test: a cheaper tier for bounded, checkable work, the strongest for reviewers, the adversarial agent, and hard units. Every result still passes the same checks.
- **Final report.** Short sections in a fixed order (what changed, verification, merge order, findings, decisions made for you, recommendations, follow-ups, parked), each under 250 words where possible. Parked items are asked right after it.

`Claude/README.md` has the phase diagram and each worker's loop; B4 of the global file has the full contract.

Hard rails hold for every agent: no secrets, no `--no-verify`, no skipped tests, no force-push or history rewrites, and no production changes without an explicit go-ahead.

The workflow assumes the agent can reach the repo's ticket tracker (through an MCP server or CLI) and the git host's CLI for PRs. Without tracker access, B2 asks in the question batch.

## Skills

| Skill | What it does | Tier | Owner | Review by |
|---|---|---|---|---|
| `pr-review` | Reviews a GitHub PR by number or URL: fetches it with git hooks off and reads it from the object store (no checkout), finds its ticket, reads CI, runs the `reviewer` subagent, confirms the serious findings, and reports in chat. Never runs the PR's code unless asked. Posts to GitHub only when asked, after you approve the exact text. | Personal | Eric Lakich | 2027-04-07 |

Every tool gets its own copy in `<Tool>/skills/pr-review/`. The steps, rules, and report format are identical. Only two spots differ: the line naming the tool's global instructions file, and the "Tool notes" section at the end.

Install each copy into its own tool's skills directory (see the tool's README), one skill folder at a time. Two things to know:

- Don't put any variant in `~/.agents/skills/`. Codex, Cursor, Gemini, Copilot, and OpenCode all read it, and Gemini prefers it over its own directory, so one tool's variant would load in the others.
- Cursor also reads `~/.claude/skills/` and `~/.codex/skills/`, and OpenCode also reads `~/.claude/skills/`. With several tools installed, those two can see more than one `pr-review`. The copies differ only in those two spots.

## How the tools differ

Section numbers, rules, agent roles, loop contracts, and report formats match across directories. Where a tool lacks a capability, the orchestrator's form, B0, B3, B4's resume, verify-budget, and adversarial-budget lines, B9, and side-fix's hand-off change:

| Capability | Claude | Codex | Cursor | Gemini | Copilot | OpenCode | Antigravity |
|---|---|---|---|---|---|---|---|
| Edit tools removed from read-only agents | Yes | No (prompt only) | Partly (`readonly` on explorer, reviewer, and adversarial) | Yes | Yes | Yes (`permission`) | Yes for edit tools; shell restrictions prompt-only |
| side-fix runs in the background | Yes | Yes (spawns never block) | Yes | No | Yes, per spawn | Opt-in, experimental | Yes |
| Per-agent worktree | Yes | No | Yes, requested per spawn (worktree or cloud copy) | No | No | No | Temporary native branch workspace; persistent linked worktree for side-fix |
| A subagent can spawn subagents | Yes | V1 no, V2 yes (the port keeps spawning to the orchestrator) | One level below main | No | Yes | No by default (`subagent_depth` defaults to 1); the port does not rely on nesting | Yes (limit 10) |
| Orchestrator form | Main-thread agent (`claude --agent orchestrator`) | `Codex/orchestrator.md` (`~/.codex/orchestrator.md`), read by the main session per B0 | Part C of the global file | Part C of the global file | Agent file (`copilot --agent orchestrator`) | `mode: primary` agent (`opencode --agent orchestrator`) | Main agent (`agy --agent orchestrator`) |
| Hard spawn allowlist on the orchestrator | Opt-in, orchestrator only: `tools` line; drops unlisted MCP tools | No (instructions only) | No (instructions only) | Opt-in, session-wide: `agents.overrides.<name>.enabled: false` | Opt-in, session-wide: `subagents.disabledSubagents` | Yes (`permission.task`) | No (instructions only) |
| Resume a worker with its context | Yes (`SendMessage`) | Yes (V1 `send_input`, V2 `followup_task`) | Yes (agent ID) | No (re-spawn) | Finished worker: not documented, re-spawn; `write_agent` messages a running one | Yes (`task_id`) | Yes, IDLE via `send_message`; killed cannot resume |
| Pick a subagent's model per spawn | Yes (Agent tool `model`) | Yes (`spawn_agent` `model`, an exact slug; a role file's `model` wins) | Partly: the parent can name a model at launch (parameter and precedence unverified) | No (agent file or `agents.overrides`) | No (agent file or `/subagents`) | No (agent file, else the caller's model) | Unverified per spawn; configured `inherit`/`flash`/`pro` tiers |

Five fallbacks cover the gaps:

- **No per-agent worktree (Codex, Gemini, Copilot, OpenCode):** the orchestrator creates `.worktrees/<TICKET-ID>` inside the repo, excluded through `.git/info/exclude` and never `.gitignore`, and passes side-fix the path and base SHA. side-fix confirms it is in that worktree before changing anything. Gates that don't read git excludes, such as some lint and test globs, can pick up those files while the worktree exists.
- **side-fix can't spawn (Codex, Gemini, OpenCode):** side-fix stops at "ready for verify". The orchestrator runs side-fix's verify loop against the worktree (a fresh `reviewer` and a `verifier` each round, at most 3 fix rounds, then the adversarial pass, at most 7 rounds), sends findings back to side-fix, and ships the side PR itself.
- **Spawn blocked at runtime (any tool):** side-fix stops at "ready for verify" with its worktree path, branch, and HEAD; the orchestrator runs its verify loop and ships it, as above.
- **No main-thread agent (Codex, Cursor, Gemini):** the orchestrator procedure is Part C of the global file (Cursor, Gemini), or `~/.codex/orchestrator.md` (Codex), which B0 tells the main session to read; it applies only to the main session, and workers ignore it.
- **No documented resume (Gemini; Copilot after a worker finishes):** re-spawn with the prior report and findings.

## Keeping the ports in sync

`Claude/` is the canonical version. Change it first, then carry the same change into each port.

The ports keep Claude's section numbers (A1 to A3, B0 to B9) and wording, so a diff shows only the tool-specific adaptations. From the repo root, compare Part A and Part B of each global file (Codex's `AGENTS.md` has no `## Part C` heading, so its range runs to the end of the file, which is fine):

```bash
for f in Codex/AGENTS.md Cursor/user-rules.md Gemini/GEMINI.md Copilot/copilot-instructions.md OpenCode/AGENTS.md; do
  echo "== $f"; diff <(sed -n '/^## Part A/,/^## Part C/p' Claude/CLAUDE.md) <(sed -n '/^## Part A/,/^## Part C/p' "$f")
done
```

Expect hunks only here:

- A1: the line that names the tool's interactive question tool and its limits.
- A3, B1, and B8: instruction file names and the instruction chain.
- B0: the line that says where the orchestrator runs and is defined, and the plain-session line. Codex also changes the worker line.
- B3: the side-fix bullet.
- B4: the "Resume vs fresh" line, the "Outer loop" pointer line, and, where side-fix can't spawn (Codex, Gemini, OpenCode), the verify-budget and adversarial-budget lines.
- B7: the local-settings bullet, dropped in ports whose tool writes no repo-level settings file (Codex, Cursor, Copilot, OpenCode).
- B9: the intro line, the tool notes, in some ports the `orchestrator` and `side-fix` rows, and, where side-fix can't spawn or can't pick a model (Codex, Copilot, Gemini, OpenCode), the Model choice intro line. In Part C ports (Cursor, Gemini), the last hunk combines B9's changes with the `## Part C` heading.

Then compare the orchestrator. Part C ports (Cursor, Gemini) hold it at the end of the global file; Codex holds it in `Codex/orchestrator.md`, which keeps the Part C heading structure; Copilot and OpenCode have an agent file. Copilot keeps its Autonomy and Side loops sections verbatim in `Copilot/orchestrator-reference.md`, so its diff puts them back in place of the agent file's pointer:

```bash
for f in Codex/orchestrator.md Cursor/user-rules.md Gemini/GEMINI.md; do
  echo "== $f"; diff <(sed '1,/^---$/d' Claude/agents/orchestrator.md) <(sed -n '/^## Part C/,$p' "$f")
done
echo "== Copilot/agents/orchestrator.agent.md + Copilot/orchestrator-reference.md"
diff <(sed '1,/^---$/d' Claude/agents/orchestrator.md) <(sed '1,/^---$/d' Copilot/agents/orchestrator.agent.md | sed '/^## Autonomy/,$d'; sed -n '/^## Autonomy/,$p' Copilot/orchestrator-reference.md)
echo "== OpenCode/agents/orchestrator.md"; diff Claude/agents/orchestrator.md OpenCode/agents/orchestrator.md
```

Every hunk should be a tool mechanic:

- Agent-file ports: the frontmatter.
- Part C ports and `Codex/orchestrator.md`: the `## Part C` heading, a line limiting Part C to the main session, and every heading one level down.
- Every port: the intro line (it names the global file), the Operating rules lines on the default prompt and on spawning and resuming, Side loops, the Orient lines that name the user-level config paths (Codex's also name `orchestrator.md`, Copilot's `orchestrator-reference.md`), the Phase 4 lines that name the tool's own folder, instruction files, and local settings file, and the Phase 2 and Phase 6 lines that name the interactive question tool. Most ports also change the background-workers line; where a worker can't be resumed, the resume lines in Phases 3 and 4 change too. Where the brief has no `Target` line (Codex, Gemini, OpenCode), the Phase 4 adversarial spawn line changes too.

Diff the workers and skills file by file the same way, for example `diff Claude/skills/pr-review/SKILL.md Gemini/skills/pr-review/SKILL.md`.

Antigravity splits the rules before B4. Rejoin them in order, dropping only YAML frontmatter (no wrapper heading is added):

```bash
# Use awk to skip the opening YAML document, retaining the entire body.
body() { awk 'BEGIN { n=0 } /^---$/ && n<2 { n++; next } n>=2 { print }' "$1"; }
diff Claude/CLAUDE.md <(body Antigravity/rules/dev-workflow-core.md; body Antigravity/rules/dev-workflow-loops.md)
diff <(body Claude/agents/orchestrator.md) <(body Antigravity/agents/orchestrator.md)
for role in explorer implementer reviewer verifier adversarial side-fix; do
  diff "Claude/agents/$role.md" "Antigravity/agents/$role.md"
done
diff Claude/skills/pr-review/SKILL.md Antigravity/skills/pr-review/SKILL.md
wc -c Antigravity/rules/*.md
```

Expect only native mechanics: tool/global-path names, question schema, A3's native conflict example, B1's native instruction chain, B8's rule limits and explicit reference loading, B3's persistent linked-worktree setup, B4's IDLE resume, B9's configured tiers and tool notes, agent YAML and spawn/workspace instructions, and removal of Claude's local-settings exception in B7/Phase 4. The final native-mechanics paragraph belongs to B9. The PR skill differs only in the global-rules reference and Tool notes. Read every hunk; `diff` exit 1 means differences to inspect, not a failed build. Rule files must each remain below 24,000 bytes, including expanded includes; agents have no documented equivalent cap.

## Adding a tool

1. From the tool's official docs, find: the global instructions path, the subagent and skills directories and file formats, the supported frontmatter fields, and whether it supports tool restriction, background runs, per-agent worktrees, and nested subagents. Also find whether the main session can run as a custom agent, whether a subagent can be resumed with its context, and whether spawns can be restricted per agent.
2. Create `<Tool>/` with the instructions file, the agent definitions, the skills, and a README with the same sections as the existing ports (Contents, Install, Run the orchestrator, How it works, Differences from Claude, Known gaps, Per-repo overrides). Ship seven agents (the orchestrator and the six workers) if the main session can run as a custom agent; otherwise ship the six workers and put the orchestrator in Part C of the global file, or in a separate file the global file's B0 tells the main session to read when Part C would break the tool's length limit (as Codex does).
3. Change only what the tool's mechanics force. Use the fallbacks above where the tool lacks isolation, nesting, a main-thread agent, or resume.
4. Add the tool to the Layout and capability tables and to both sync commands here.

## Length limits

Checked against docs and source in December 2026:

- Claude Code: `CLAUDE.md` under 200 lines (soft; the memory docs' target, and startup warns over the recommended length).
- Codex: the docs count the global `AGENTS.md` toward `project_doc_max_bytes` (32 KiB default), although codex-rs reads it in full. The port keeps it under 32 KiB and moves Part C to `Codex/orchestrator.md`.
- Copilot: a custom agent prompt is at most 30,000 characters (hard; custom agents configuration docs). The port keeps the orchestrator under it by moving Autonomy and Side loops verbatim to `Copilot/orchestrator-reference.md`, which the agent reads at session start.
- OpenCode: an instruction file over 512 KiB is skipped (source).
- Cursor: keep rule files under 500 lines (best practice).
- Gemini CLI: none documented.
- Antigravity: 24,000 bytes per rule including expanded includes; 20,000 tokens total active rules. The port splits before B4, with no includes. No matching agent-size limit is documented ([rules](https://antigravity.google/docs/rules/)).

## Notes

- The question batch covers workflow permissions (merge, deploys, new dependencies), not each tool's own approval prompts. For an unattended run, pre-allow the commands the workflow uses (`git`, `gh`, your tracker's tools) in the tool's permission settings.
- This repo is public. Never commit auth files, API keys, or a copy of a tool's home directory. With symlinked installs, anything a tool writes into a linked directory lands in this working tree, so check `git status` before committing.
- The tool facts behind each port were checked against official docs and source in October 2026; the length-limit and interactive question tool facts were checked in December 2026. These tools change quickly. If an agent or skill stops loading, check the port's Known gaps and the tool's current docs first.
