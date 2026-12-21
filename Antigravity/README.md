# Antigravity

Native configuration for [Antigravity](https://antigravity.google/docs/subagents/) (`agy`), ported from canonical `Claude/`. Install into `~/.gemini/config/` subdirectories; this is separate from Gemini CLI's `~/.gemini/agents/` and `GEMINI.md`.

## Contents

| File | Installs to | Purpose |
|---|---|---|
| `rules/dev-workflow-core.md` | `~/.gemini/config/rules/dev-workflow-core.md` | Always-on Part A and B0–B3 |
| `rules/dev-workflow-loops.md` | `~/.gemini/config/rules/dev-workflow-loops.md` | Always-on B4–B9 and native tool mechanics |
| `agents/orchestrator.md` | `~/.gemini/config/agents/orchestrator.md` | Main agent, owns the outer loop |
| `agents/{explorer,implementer,reviewer,verifier,adversarial,side-fix}.md` | Matching files under `~/.gemini/config/agents/` | Six bounded workers |
| `skills/pr-review/SKILL.md` | `~/.gemini/config/skills/pr-review/SKILL.md` | Independent GitHub PR review |

Both rules have `trigger: always_on`. [Rules](https://antigravity.google/docs/rules/) have a 24,000-byte limit per file, including expanded includes, and a 20,000-token total active rules budget. The canonical file is split immediately before B4, with no includes. These rule limits do not document an agent-size limit; the orchestrator stays whole.

## Install

Run from the repo root. This script links individual rules and agents and one skill folder. It refuses existing destinations (including dangling symlinks), so it cannot overwrite another configuration or link inside an existing directory.

```bash
bash <<'INSTALL'
set -eu
source_dir="$PWD/Antigravity"
config_dir="$HOME/.gemini/config"
test -f "$source_dir/rules/dev-workflow-core.md"
for kind in rules agents; do
  mkdir -p "$config_dir/$kind"
  for source_path in "$source_dir/$kind/"*.md; do
    dest="$config_dir/$kind/${source_path##*/}"
    if [ -e "$dest" ] || [ -L "$dest" ]; then
      echo "Already exists; review and move outside the config tree first: $dest" >&2
      exit 1
    fi
  done
done
mkdir -p "$config_dir/skills"
dest="$config_dir/skills/pr-review"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  echo "Already exists; review and move outside the config tree first: $dest" >&2
  exit 1
fi
for kind in rules agents; do
  for source_path in "$source_dir/$kind/"*.md; do
    ln -s "$source_path" "$config_dir/$kind/${source_path##*/}"
  done
done
ln -s "$source_dir/skills/pr-review" "$config_dir/skills/pr-review"
INSTALL
```

Back up existing files outside the config tree before installing. In particular, a `.bak` skill directory inside `skills/` could load a duplicate. Do not replace or symlink all of `~/.gemini/config`, and do not install this variant into shared `~/.agents/skills/`. [Skills](https://antigravity.google/docs/skills/) use native `SKILL.md` files in the dedicated global or project skills directory.

Symlink discovery has not been runtime-tested. If links do not load, replace only these links with copies of their targets. Restart and confirm both rules and all seven agents appear before relying on the workflow. Symlinks point into this public repo: agent edits through them change this working tree; check `git status` before committing and keep private configuration elsewhere.

## Run the orchestrator

```bash
agy --agent orchestrator
```

The CLI flag is verified with installed `agy --help`. The orchestrator has `mainAgent: true`, `subagent: false`; workers have the inverse. A plain session follows B0 and reads the orchestrator body for development work. Retain default components and safety guidance; these definitions do not set `excludeDefaultComponents`.

## How it works

Both global rules apply together. The orchestrator runs intake → orient → plan → build → verify → ship → report. Workers follow B4's bounded loops and return `Status:` with evidence. The one question batch uses `ask_question` (`questions` entries with `question`, `options`, `is_multi_select`). Budgets remain 3 fix rounds and 7 adversarial rounds, with fresh evaluators; the main PR is ready only on the orchestrator's own adversarial approval. B2's ticket, stack, pinned-head merge and permission rules, B3's public-security parking, and all workflow-control checks remain intact.

[Subagents](https://antigravity.google/docs/subagents/) are Markdown with YAML frontmatter. `invoke_subagent` receives `Subagents` entries with `Prompt`, `Role`, `TypeName`, and `Workspace` (`inherit`, `branch`, `share`). `TypeName` selects the worker. Spawns have fresh context and run in the background. `send_message` (`Recipient`, `Message`) resumes an IDLE worker with its context; killed workers cannot resume. Nesting is supported up to 10; only orchestrator and side-fix's limited evaluators may spawn under B9. Give each worker both rule bodies when automatic rule loading is unconfirmed.

For side fixes, the orchestrator creates B3's persistent `.worktrees/<TICKET-ID>` linked worktree, passes its absolute path, remote, branch, and base SHA, and uses `Workspace: inherit`. Every worker command must target that path. Native `Workspace: branch` creates a temporary worktree removed when the worker is killed, so it cannot satisfy B3's retention rule. Side-fix may run its own verify loop; if spawning is blocked, it returns ready for verify and the orchestrator verifies and ships. Even with its own approval it waits for the orchestrator's independent adversarial approval before pushing.

## Differences from Claude

| Mechanic | Adaptation |
|---|---|
| Global instructions | Two native always-on rules, split before B4 |
| Agent format | `mainAgent`/`subagent` booleans; `commandExecutionPolicy: sandbox`; no Claude isolation/background fields |
| Read-only agents | Documented tools `read_file`, `run_command`, `search_web`, `send_message`; no `write_file` or `edit_file` |
| Writable roles | Inherit default tools so tracker/MCP tools remain available; spawn and edit scope are prompt-enforced |
| Spawn/resume | `invoke_subagent` / `send_message`; no Claude Agent or SendMessage calls |
| Models | `inherit` normally; reviewer and adversarial configured `pro`; supported tiers are `inherit`, `flash`, `pro` |
| Local settings exception | No documented equivalent of Claude's permission-written `settings.local.json`; no exception from workflow-control checks |

Tool names are documented in [Hooks](https://antigravity.google/docs/hooks/). Removing edit tools does not make a shell read-only: `run_command` can write. Shell scope, spawn allowlists, worktree targeting, budgets and no-product-edits rules are prompt-enforced. `sandbox` is the native command policy, not proof of read-only enforcement.

## Known gaps

- Official docs verify the format and tools; end-to-end agent loading, symlink loading, inherited rules in workers and tracker/MCP availability have not been runtime-tested. Confirm them locally before unattended use.
- Per-spawn model selection is unverified: the documented spawn arguments have no model field. Use agent frontmatter and per-repo overrides; do not invent `Model` or `modelTier`. Strong evaluators use `pro`, while bounded workers may use a configured `flash` override when their exit test permits it. Record the actual configured tier in the ledger.
- No documented hard per-agent spawn allowlist is used. Default tools on writable roles retain tool access; their restrictions are instructions. Tool approval prompts remain separate from workflow permission grants.
- A killed side-fix cannot resume. Keep its persistent worktree and report the block; never fresh-spawn a side-fix over an existing worktree under B4.

## Per-repo overrides

Project configuration uses `.agents/rules/`, `.agents/agents/`, and `.agents/skills/`; a same-name project agent overrides its global definition ([subagents](https://antigravity.google/docs/subagents/)). Keep both rule halves active and account for all other active rules in the total budget. Shared `.agents/skills/` can be discovered by other tools, so prefer the dedicated global skills installation above for this tool-specific variant.

Preserve worker report contracts (`Status:`, finding IDs, adversarial verdict, verifier `Scope:` and `FLAKY`). A changed definition of an agent the loop spawns requires a draft PR under Phase 4, even when approved. Repo overrides and user-named models win over defaults; change tiers through documented frontmatter, not an undocumented spawn argument.
