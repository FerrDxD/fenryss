# Contributing to fenryss

Thanks for helping. This is a small repo with a few coupled surfaces: the portable
skill, its three references, the Inglis agent, the OpenCode installer, and install
manifests for other hosts. A change in one usually needs a matching change in
another.

## Before you start

- Node.js ≥ 16 for `bin/install.js`; Node.js ≥ 22.20 for `npx skills`.
- No dependencies, no build step, no network access at runtime.
- Work from a clone; keep `main` as the default branch.
- **Commit identity:** let the global git config apply
  (`FerrDxD <kaptengaming67@gmail.com>`). Do not set a repo-local `user.name` /
  `user.email`. This is not hypothetical: an early commit in this repo was made
  with an unlinked address, GitHub could not attribute it, and the commit had to
  be amended and force-pushed to restore the author.
- **Never edit a payload file through PowerShell.** `Get-Content` / `Set-Content`
  in Windows PowerShell 5.1 reads and writes non-ASCII as ANSI, which adds a BOM
  that breaks the installer's shebang and double-encodes em-dashes into `â€"`.
  Use a byte-safe copy (`Copy-Item`, or Python with `encoding="utf-8", newline=""`),
  then verify with Python — not with the console, which renders the same bytes
  as garbage.

## Where things live

| Path | Change it when |
|---|---|
| `skills/fenryss/SKILL.md` | The severity ladder, verdict gate, workflow, DoD. Source of truth. |
| `skills/fenryss/references/checks.md` | The check catalog and the bounds walker. |
| `skills/fenryss/references/handoff.md` | Report format, severity mapping, the FIX block. |
| `skills/fenryss/references/game-mode.md` | Game surfaces: contested vs live findings, GAPS. |
| `agents/inglis.md` | The OpenCode auditor agent profile (read-only). |
| `bin/install.js` | Installer behavior, its `SKILL_PAYLOAD` / `AGENT_PAYLOAD` lists. |
| `.claude-plugin/` | Claude Code marketplace + plugin manifests. |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin + marketplace manifests. |
| `plugin.json` | Root plugin manifest for other plugin hosts. |
| `package.json` | npm metadata, `files`, version. |
| `README.md` | User-facing install instructions. |

## Skill authoring rules

- `SKILL.md` must keep valid YAML frontmatter. `name` matches the folder name;
  `description` is 1–1024 characters and is a **pure trigger**: it starts with
  "Use when…" and never summarizes the skill's workflow, because an agent that
  reads a workflow summary follows it instead of reading the skill.
- If `description` spans lines, use a folded scalar (`>-`). An unquoted
  `description: ... messy: overlapping ...` is a YAML parse error and
  `npx skills add` skips the skill entirely.
- Keep the skill host-neutral. Host-specific packaging belongs in the manifests
  or installer, not in `SKILL.md`.
- Keep `SKILL.md` under ~500 lines. Move detail into `references/`, referenced by
  relative path from the skill root, one level deep.
- Follow the existing style: imperative steps, explicit inputs/outputs, hard
  rules and rationalizations, and an evidence-based verification section.
- The auditor's core discipline is **read-only**. Any change that widens what a
  review may touch is a change to `agents/inglis.md`'s deny list first, and it
  needs a reason in the PR body.
- When adding or removing a file under `skills/fenryss/`, update all three:
  `SKILL_PAYLOAD` in `bin/install.js`, `files` in `package.json`, and the
  repository layout block in `README.md`.

## Versioning

When skill content or install behavior changes, bump the version in lockstep:

- `package.json` → `version`
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
- `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`
- `plugin.json`
- `skills/fenryss/SKILL.md` → `metadata.version`

## Checks before opening a PR

```bash
npm test                                   # installer dry-run
node bin/install.js --verify --dest <temp> # installed files match the package
node bin/install.js --agent-only --dry-run # agent-only scope still works
npx skills add . --list                    # skill is discoverable by the skills CLI
npm pack --dry-run                         # manifests + skill are in the package
git diff --check                           # no whitespace errors
```

Also parse every JSON manifest, keep `SKILL.md` frontmatter valid, and confirm the
installer's payload list matches the files on disk. No generated files or secrets
(`node_modules/`, `.smoke*/`, `*.bak`, `skills-lock.json`, `.env`).

## Commits and PRs

- Use Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`,
  `test:`. One logical change per commit.
- Do not rewrite or force-push `main` without explicit approval.
- In the PR description, name the install surface affected (universal skills CLI,
  Codex, Gemini CLI, Claude Code, OpenCode) and the checks you ran.

## License

By contributing you agree that your changes are licensed under Apache 2.0. See
`LICENSE`.