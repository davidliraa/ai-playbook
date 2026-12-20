# ai-playbook

Reusable, provider-agnostic AI skills and workflows for content, research and Git automation.

Skills are plain Markdown (`SKILL.md` with a short front matter), so any assistant that can read a repository can follow them. `AGENTS.md` holds the general rules that apply to every skill.

## Layout

```
AGENTS.md                      general rules (model routing, confirmations, continuity file)
skills/<category>/<skill>/SKILL.md
  workflow/update-content      clarify, apply, validate, ask before commit, keep a continuity file
  efficiency/model-routing     which model does which kind of task, to save tokens
```

## Installing as a plugin (all projects, any machine)

```
/plugin marketplace add davidliraa/ai-playbook
/plugin install ai-playbook@ai-playbook
```

## Always-on model routing

When installed as a plugin, a `SessionStart` hook adds the short model-routing rule to every Claude Code session (also after context compaction), so it applies to every request without anyone asking for the skill. The hook only runs `cat` on `hooks/model-routing-rule.md`. In the chat apps (claude.ai), plugins and hooks do not apply: paste the block from `skills/efficiency/model-routing/SKILL.md` into your personal preferences.

## Installing a skill manually

This repository contains only Markdown, with no scripts or executables on purpose. The one exception is a single-line hook (`hooks/hooks.json`) that only prints `hooks/model-routing-rule.md` at session start, so the model-routing rule is always on when installed as a plugin; it does nothing else, and copying a skill folder manually does not install it. To use a skill, copy its folder (the one that holds `SKILL.md`) into the skills folder of your tool. For Claude Code this is `~/.claude/skills/` for all projects, or `.claude/skills/` inside one project. Read each `SKILL.md` before copying it.

## Using a skill

Point your assistant at this repository (or copy a skill folder) and ask it to follow `skills/<category>/<skill>/SKILL.md`. Project-specific details belong in a config file inside your own project, never in this public repository.

## Credits and references

Skills by other authors are not copied here. When a skill or idea from someone else is actually used, it is credited by name with a link in this section.

## License

MIT, see `LICENSE`.
