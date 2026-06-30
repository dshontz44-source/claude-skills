# claude-skills

My personal [Claude Code](https://code.claude.com) skills, packaged as a plugin
marketplace so they install on **any** surface — desktop CLI, the web app, and
the **mobile app** — instead of living only in one machine's `~/.claude/skills/`.

## Plugins

| Plugin        | Skills | What it covers |
|---------------|--------|----------------|
| `scientific`  | 11     | literature-review, citation-management, paper-lookup, biopython, neurokit2, pydicom, histolab, clinical-reports, scientific-critical-thinking, scientific-schematics, markitdown |
| `pinescript`  | 7      | pine-developer, pine-debugger, pine-backtester, pine-optimizer, pine-visualizer, pine-publisher, pine-manager |

## Install (run inside any Claude Code session)

```text
/plugin marketplace add dshontz44-source/claude-skills
/plugin install scientific@claude-skills
/plugin install pinescript@claude-skills
```

Then `/reload-plugins` (or restart the session) and the skills are available.

## On the mobile app

1. Open the Claude app and start a Claude Code session.
2. Run the three commands above.
3. The skills now load in that session and future ones on that surface.

## Provenance & licensing

Each skill keeps the license and authorship declared in its own `SKILL.md`
(e.g. several scientific skills are MIT, authored by their original creators).
This repo is an aggregation for personal cross-device use.
