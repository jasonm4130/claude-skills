# claude-skills

![CI](https://github.com/jasonm4130/claude-skills/actions/workflows/ci.yml/badge.svg)

A Claude Code plugin **marketplace** hosting multiple independent plugins.
Add the marketplace once, then install the plugins you want.

## Scope

This repo ships **capability**: skills, guards, workflows and agents that anyone can
install. Every plugin is self-contained — a shipped file citing a path outside its own
payload is a test failure, not a style preference
(`scripts/repo-consistency.test.mjs`).

The machine-level half — `settings.json`, which plugins are enabled, MCP registration,
`CLAUDE.md`, lifecycle hooks — lives in
**[jasonm4130/dotfiles](https://github.com/jasonm4130/dotfiles)**, managed with chezmoi.

The test: *could a stranger install this and have it work?* If yes it belongs here. If it
references one machine's paths, prose calibration, or state, it belongs in dotfiles.

## Install

```
/plugin marketplace add jasonm4130/claude-skills
```

| Plugin | Description | Requirements | Install command |
|---|---|---|---|
| `codex-review` | Cross-provider plan/design review via OpenAI Codex (GPT-6 Sol) plus a blind Opus reviewer | Node 18+ · [Codex CLI](https://github.com/openai/codex) | `/plugin install codex-review@jasonm4130-claude-skills` |
| `domain-modeling` | Ubiquitous-language `CONTEXT.md` glossary — challenge, sharpen, and pin down domain terms; offers one once per repo that lacks it | Node 18+ | `/plugin install domain-modeling@jasonm4130-claude-skills` |
| `gates` | Bundle: installs the four `gates-*` units below in one step. Ships no hooks of its own | – | `/plugin install gates@jasonm4130-claude-skills` |
| `gates-config` | PostToolUse JSON-config guard: reports a `settings.json` / `.mcp.json` syntax error as soon as a write leaves one | macOS | `/plugin install gates-config@jasonm4130-claude-skills` |
| `gates-docs` | Docs-drift commit gate and a non-blocking docs-consolidation nudge (`/docs-consolidate`) | Node 18+ | `/plugin install gates-docs@jasonm4130-claude-skills` |
| `gates-models` | Workflow and Agent model-tiering gates: no fan-out or dispatch without a deliberate model | Node 18+ off macOS | `/plugin install gates-models@jasonm4130-claude-skills` |
| `gates-signing` | Nudge to ask for a 1Password unlock when git signing or an SSH push fails on a locked agent | Node 18+ | `/plugin install gates-signing@jasonm4130-claude-skills` |
| `handoff` | On-demand `/handoff` resume doc, auto-loaded next session | Node 18+ | `/plugin install handoff@jasonm4130-claude-skills` |
| `pstack` | Vendored subset of Lauren Tan's pstack (MIT): `/no-comments` with its Comment Sicko agent, plus `unslop`, `correct`, `how` and `why` | – | `/plugin install pstack@jasonm4130-claude-skills` |
| `session-retro` | Capture layer for a weekly failure review: one redacted, input-free line per tool outcome and session | Node 18+ | `/plugin install session-retro@jasonm4130-claude-skills` |
| `ship-gate` | Turn-end nudge to review + push unshipped commits | Node 18+ | `/plugin install ship-gate@jasonm4130-claude-skills` |
| `writing-artifacts` | Positive writing system for durable artifacts (READMEs, ADRs, docs, runbooks), plus a `readme` skill whose checker catches broken paths, links, anchors, commands and badges | Node 18+ for the README checker | `/plugin install writing-artifacts@jasonm4130-claude-skills` |

Full details per plugin: see `plugins/<name>/README.md`.

> **Node.js note:** Node 18+ on `PATH` is needed by every plugin above marked `Node 18+`.
> Most register a hook (`hooks/hooks.json`) that shells out to `node` directly, and
> `codex-review`'s skill runs a `.mjs` script the same way via Bash — none of that is covered
> by Claude Code's own bundled runtime (the native installer does not bring Node — install
> via Homebrew, WinGet, or your distro's package manager). `codex-review` additionally needs
> the Codex CLI, authenticated. The `engines` field some `plugin.json` manifests carry is
> informational only — `claude plugin validate` confirms Claude Code does not read or
> enforce it, so it is not a substitute for this table.

## More

- **[Developing](docs/developing.md)** — repo layout, tests, local install, releasing
- **[Renamed and removed plugins](docs/migrations.md)** — where an old plugin went
- **[harness-review/](harness-review/README.md)** — versioned failure matchers for the weekly Claude Code failure review; not a plugin
- **[plugins/gates-config/go/](plugins/gates-config/go/README.md)** — the compiled guard binary and why it is committed

## License

MIT — see `LICENSE`.

## Acknowledgements

The retired `codebase-design` plugin (removed 2026-08-26, see [Renamed and removed plugins](docs/migrations.md)) was adapted from Matt Pocock's [`skills`](https://github.com/mattpocock/skills) (MIT).

The retired `adversarial-agents` plugin (removed 2026-08-03 after zero invocations in ten weeks — `codex-review` occupies the same niche cross-family) was prompted by Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me), and drew its panel-of-personas + severity-promotion pattern from Alireza Rezvani's [adversarial-reviewer](https://github.com/alirezarezvani/claude-skills) and zscole's [adversarial-spec](https://github.com/zscole/adversarial-spec).
