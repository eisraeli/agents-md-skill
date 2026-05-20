# agents-md

An agent skill that helps teams create and review AGENTS.md files -- the per-repo instruction file for AI coding agents.

## What it does

Two modes:

- **Create** -- Explores your codebase, asks targeted questions, and scaffolds an AGENTS.md with the right sections. Also creates thin pointer files (`CLAUDE.md`, `.cursorrules`, etc.) for multi-agent compatibility.
- **Review** -- Audits an existing AGENTS.md against five research-backed criteria (completeness, signal-to-noise, actionability, boundaries, length) and reports what to fix.

## Why

Research shows that well-written AGENTS.md files reduce agent runtime by ~29% and token usage by ~17% (Lulla et al., ICSE 2026). But most teams struggle with how to write one. Files end up too sparse, too verbose, or full of information agents can already discover from the code. Worse, without a shared baseline, every team invents their own format -- making it harder to align, review, or maintain consistency across an organization. The sooner you standardize, the fewer incompatible flavors you have to clean up later.

This skill provides that baseline: a research-backed structure, concrete section guidance, and a catalog of anti-patterns to avoid.

## Install

Copy this directory into your Cursor skills folder:

```bash
# Personal (available in all projects)
cp -r . ~/.cursor/skills/agents-md/

# Or project-level (shared via repo)
cp -r . <your-repo>/.cursor/skills/agents-md/
```

Also works with Claude Code (`~/.claude/skills/agents-md/`).

## Usage

In Cursor or Claude Code, say:

- "Create an AGENTS.md for this repo"
- "Review my AGENTS.md"
- "Audit AGENTS.md for anti-patterns"

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main instructions -- Create and Review workflows |
| `template.md` | Section catalog with guidance and examples (4 core + 4 extended) |
| `anti-patterns.md` | 15 common mistakes with before/after examples |
| `good-example.md` | Redacted reference showing a mature AGENTS.md |

## Key principles

- **Only Layer 2 content.** AGENTS.md contains non-obvious, human-written instructions. Don't duplicate what agents can read from the code (Layer 1) or what belongs in an architecture repo (Layer 3).
- **40-80 lines.** Shorter files outperform longer ones. Use BOOKMARKS.md for overflow.
- **Commands first.** Agents reference build/test/lint commands most frequently.
- **Always / Ask first / Never.** Three-tier boundaries replace vague security sections.
- **Scaffold, not finished product.** Generated output is a starting point. Human review is mandatory.

## Research references

- Lulla et al. (2026). "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents." ICSE JAWs.
- ETH Zurich / DeepMind (2026). "Evaluating AGENTS.md: When Context Files Hurt More Than Help."
- GitHub Blog (2025). "How to write a great agents.md: Lessons from over 2,500 repositories."
- fullsend-ai/fullsend. "Codebase Context" -- layered context model.

## License

MIT
