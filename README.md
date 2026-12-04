# fenryss

A **read-only auditor** for FigCraft. It judges a design; it never repairs it.

What makes it worth installing: the audit tool (`design.audit`) cannot see overlap,
centering, or containment, and the agent that built a screen is the worst agent to
audit it. Fenryss runs the automated pass, then walks the tree itself, and hands back
a bounded report — verdict, findings, `CHECKED OK`, and a numbered `FIX` block the
builder can execute without re-reading the audit.

| File | Goes to | What it is |
|---|---|---|
| `skills/fenryss/SKILL.md` | `<config>/skills/fenryss/SKILL.md` | The skill: severity ladder, verdict gate, workflow, DoD |
| `skills/fenryss/references/checks.md` | `…/references/checks.md` | The check catalog and the bounds walker |
| `skills/fenryss/references/handoff.md` | `…/references/handoff.md` | Report format, severity mapping, the handoff block |
| `skills/fenryss/references/game-mode.md` | `…/references/game-mode.md` | Game surfaces: contested vs live findings, the GAPS list |
| `agents/inglis.md` | `<config>/agents/inglis.md` | The read-only auditor agent profile |

<p align="center">
  <img src="assets/fenryss-banner.jpg" alt="Fenryss - Read-only Design Auditor" width="100%">
</p>

## Install

### Any agent — the skill

```bash
npx skills add FerrDxD/fenryss             # install the skill
npx skills add FerrDxD/fenryss --list      # inspect before installing
```

Add `-a <agent>` to target one agent, or `-g` to install globally:

```bash
npx skills add FerrDxD/fenryss -a codex         # Codex       → .agents/skills/
npx skills add FerrDxD/fenryss -a gemini-cli    # Gemini CLI  → .agents/skills/
npx skills add FerrDxD/fenryss -a opencode      # OpenCode    → .agents/skills/
npx skills add FerrDxD/fenryss -a claude-code   # Claude Code → .claude/skills/
```

> **Heads up:** `npx skills add` installs the skill only. The `agents/inglis.md`
> auditor profile travels with the OpenCode bundled installer below and the Claude
> Code plugin route — on Codex, Gemini CLI, and Cursor you get the skill without
> Inglis.

### Inglis alone

```bash
npx . --agent-only          # or: node bin/install.js --agent-only
```

Installs `agents/inglis.md` only, with the same rules: refuses to overwrite (exit
`2`, then `--force` with a `.bak`), and `--verify` / `--uninstall` work on that scope.

### OpenCode — bundled installer

```bash
npx .                       # or: node bin/install.js
```

Installs the skill **and** the Inglis agent into an OpenCode config directory.
Flags: `--force`, `--verify`, `--uninstall`, `--agent-only`, `--dest <dir>`.

Destination: `$OPENCODE_CONFIG_DIR`, else `$XDG_CONFIG_HOME/opencode`, else
`~/.config/opencode` — the same layout on Windows and Unix. OpenCode picks skills up
live; a new agent may need `/reload`.

### Claude Code — native plugin

```
/plugin install fenryss@fenryss
```

`.claude-plugin/plugin.json` declares both the skill and the agent.

## Manual install

Copy `skills/fenryss/` into the skills directory your agent reads:

| Agent | Path |
|---|---|
| OpenCode | `~/.config/opencode/skills/fenryss/` |
| Codex | `~/.agents/skills/fenryss/` (or repo `.agents/skills/`) |
| Gemini CLI | `~/.gemini/skills/fenryss/` or `~/.agents/skills/fenryss/` (or workspace `.gemini/skills/`, `.agents/skills/`) |
| Claude Code | `~/.claude/skills/fenryss/` |

For any other agent, prefer `npx skills add` — it knows the right path.

## Requirements

- Node ≥ 22.20 for `npx skills`; Node ≥ 16 for the bundled installer.
- The skill installs without FigCraft, but auditing needs it: the FigCraft desktop
  app with its MCP server (127.0.0.1:7979 by default). Register the `figcraft` MCP
  server in your agent.
- Inglis is strictly read-only: `edit` and `shell` are denied, and the only FigCraft
  command ids it may call are `page.list`, `component.list`, `variable.list`,
  `style.list`, `node.find`, `design.audit`, `design.assert`, `select.layersAt`.

## What the skill contains

- **Read-only discipline** — the allowed command ids, the forbidden ones, and the rule
  that a dark mode is audited with `modes:{…}`, never by switching the document's mode.
- **Severity ladder and verdict gate** — severities are the auditor's, not the tool's
  rule severities; `text-on-text` overlap is `BLOCKER` with no exception.
- **The bounds walker** — the script that finds what `design.audit` cannot.
- **Game mode** — a locked direction licenses an object's own placement and never its
  contents; three rules are reported as `contested`, the run ends with a `GAPS` list.

## Repository layout

```
skills/fenryss/SKILL.md        the skill
skills/fenryss/references/     checks · handoff · game-mode
agents/inglis.md               the auditor agent (OpenCode + Claude Code plugin)
bin/install.js                 OpenCode installer (no dependencies)
plugin.json                    agent-plugin manifest
.claude-plugin/                Claude Code plugin + marketplace
.codex-plugin/                 Codex plugin manifest
.agents/plugins/               Codex marketplace registration
```

## Verify an install

```bash
node bin/install.js --verify
```

Prints `OK`/`DIFFERS`/`MISSING` per file with a short hash, and exits `1` if anything
is out of sync.

## License

Apache 2.0. See `LICENSE`.