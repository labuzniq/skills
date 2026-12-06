# skills

Agent skills, packaged as plugins for Claude Code, Codex and GitHub Copilot CLI.

All skills ship in one plugin, `labuzniq-skills`.

| Skill | What it does |
| --- | --- |
| `lean-code` | Write minimal, professional code: one source of truth for config, no unrequested fallbacks or logic, no redundant comments. |

## Install

### Claude Code

```
/plugin marketplace add labuzniq/skills
/plugin install labuzniq-skills@labuzniq
```

### Codex

```
codex plugin marketplace add labuzniq/skills --ref main
codex plugin add labuzniq-skills@labuzniq
```

### GitHub Copilot CLI

```
copilot plugin marketplace add labuzniq/skills
copilot plugin install labuzniq-skills@labuzniq
```

## Layout

- `plugins/labuzniq-skills/skills/<skill>/SKILL.md`: one folder per skill.
- `plugins/labuzniq-skills/.claude-plugin/plugin.json`: manifest for Claude Code and Copilot CLI.
- `plugins/labuzniq-skills/.codex-plugin/plugin.json`: manifest for Codex.
- `.claude-plugin/marketplace.json`: catalog for Claude Code and Copilot CLI.
- `.agents/plugins/marketplace.json`: catalog for Codex.
