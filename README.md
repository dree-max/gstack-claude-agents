# gstack-claude-agents

Claude Code sub-agent definitions based on the gstack AI engineering workflow skill library.

## Overview

This repo contains 26 sub-agents organized by category, converted from the gstack skill library into standalone Claude Code agent definitions.

## Categories

### plan-review (5 agents)
- `plan-ceo-review` - CEO-level product strategy review
- `plan-eng-review` - Architecture, data flow, and edge cases
- `plan-design-review` - Design dimension scoring
- `plan-devex-review` - Developer experience gaps
- `autoplan` - Automated planning workflow

### development (7 agents)
- `ship` - Ship and deploy with tests and PR
- `review` - Pre-landing PR review
- `investigate` - Systematic debugging
- `qa` - Open browser, find bugs, fix them
- `qa-only` - QA report only (no code changes)
- `office-hours` - Product idea reframing
- `health` - Code quality health check

### design (4 agents)
- `design-consultation` - Build complete design systems
- `design-review` - Design audit with fix loop
- `design-shotgun` - Rapid design iteration
- `design-html` - HTML/CSS implementation from designs

### operations (6 agents)
- `retro` - Weekly team retrospectives
- `document-release` - Update docs after shipping
- `careful` - Safety guardrails for destructive commands
- `guard` - Full safety mode (careful + freeze)
- `freeze` - Lock edits to specific directories
- `unfreeze` - Remove edit restrictions

### collaboration (3 agents)
- `codex` - OpenAI Codex integration for second opinions
- `pair-agent` - Share browser with remote AI agents
- `conductor` - Orchestrate multiple agents on complex tasks

### utilities (4 agents)
- `make-pdf` - Generate publication-quality PDFs from markdown
- `learn` - Manage and search project learnings
- `open-gstack-browser` - Launch AI-controlled Chromium browser

## Usage

These agents are designed to be used with Claude Code. Copy the agent files to your `.claude/agents/` directory or reference them directly in your Claude Code configuration.

Each agent follows the standard format:
- YAML frontmatter with name, description, model, color, tools
- Markdown body as the system prompt
- `<example>` blocks in description for triggering conditions

## License

MIT