# AGENTS.md

Guidance for AI coding agents working in this repo.

## Overview

Agent Skills repo. One skill today: `mui-v9-migrate`. Install consumers run:

```bash
npx skills add alvar-additio/agent-skills --skill mui-v9-migrate
```

## Layout

```
agent-skills/
├── skills/
│   └── mui-v9-migrate/
│       ├── SKILL.md            # required: metadata + workflow
│       └── references/         # optional: deep-dive docs
├── skills.json                 # registry config
├── package.json                # bun, prettier, skills-package-manager
└── README.md
```

Each skill = self-contained dir with `SKILL.md` (YAML frontmatter + Markdown body) per [agentskills spec](https://agentskills.io/specification).

## Add a new skill

1. `mkdir skills/<skill-name>`
2. Create `skills/<skill-name>/SKILL.md` with frontmatter:
   ```yaml
   ---
   name: <skill-name> # lowercase, hyphens, ≤64 chars, matches dir
   description: <when to use> # ≤1024 chars, include trigger keywords
   ---
   ```
3. Add entry to `skills.json` under `skills`:
   ```json
   "<skill-name>": "link:./skills/<skill-name>"
   ```
4. Optional: `references/` for offline cheatsheets, `scripts/` for codemods, `assets/` for templates.

## Tooling

- **Package manager**: bun.
- **Formatter**: prettier (`bun run format` / `bun run lint`).
- **Skill linker**: `skills-package-manager` (runs on `bun install` via `prepare`).

## Spec validation

```bash
npx -p @agentskills/skills-ref skills-ref validate ./skills/<skill-name>
```

## References

- [Agent Skills Spec](https://agentskills.io/specification)
- [skills.sh registry](https://skills.sh)
- [Anthropic skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
