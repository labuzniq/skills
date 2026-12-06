# skills

Agent skills, packaged as plugins for Claude Code, Codex and GitHub Copilot CLI.

| Plugin | Skill | What it does |
| --- | --- | --- |
| `lean-code` | `lean-code` | Write minimal, professional code: one source of truth for config, no unrequested fallbacks or logic, no redundant comments. |

## Install

### Claude Code

```
/plugin marketplace add labuzniq/skills
/plugin install lean-code@labuzniq-skills
```

### Codex

```
codex plugin marketplace add labuzniq/skills --ref main
codex plugin add lean-code@labuzniq-skills
```

### GitHub Copilot CLI

```
copilot plugin marketplace add labuzniq/skills
copilot plugin install lean-code@labuzniq-skills
```

## Layout

- `plugins/<plugin>/skills/<skill>/SKILL.md`: the skill.
- `plugins/<plugin>/.claude-plugin/plugin.json`: manifest for Claude Code and Copilot CLI.
- `plugins/<plugin>/.codex-plugin/plugin.json`: manifest for Codex.
- `.claude-plugin/marketplace.json`: catalog for Claude Code and Copilot CLI.
- `.agents/plugins/marketplace.json`: catalog for Codex.
