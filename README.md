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

## Using a skill

Point your assistant at this repository (or copy a skill folder) and ask it to follow `skills/<category>/<skill>/SKILL.md`. Project-specific details belong in a config file inside your own project, never in this public repository.

## Credits and references

Skills by other authors are not copied here. When a skill or idea from someone else is actually used, it is credited by name with a link in this section.

## License

MIT, see `LICENSE`.
