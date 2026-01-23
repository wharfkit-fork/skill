# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **skill definition repository** for Claude Code. It contains documentation that teaches Claude how to work with the WharfKit SDK for Antelope blockchain development.

The skill is invoked via `/wharf` or automatically when Claude detects WharfKit-related work.

## Repository Structure

```
wharf/
├── SKILL.md              # Skill entry point with package overview and quick reference
└── references/           # Detailed topic-specific documentation
    ├── SESSION.md        # SessionKit login/transact/wallet plugins
    ├── CONTRACT.md       # ContractKit table queries/actions/CLI codegen
    ├── ANTELOPE.md       # Core types (Name, Asset, Struct, APIClient)
    ├── PATTERNS.md       # State management patterns, best practices
    ├── SIGNING-REQUEST.md # ESR protocol for signing requests
    └── RESOURCES.md      # PowerUp/RAM/REX resource management
```

## How Skill Files Work

- **SKILL.md**: Contains YAML frontmatter (`name`, `description`) that defines when the skill triggers. The description is used for semantic matching.
- **Reference files**: Loaded on-demand based on task requirements. SKILL.md includes a "Reference Files" section directing which file to load for specific topics.

## Editing Guidelines

When modifying skill content:

- Keep code examples minimal and focused - Claude can extrapolate from patterns
- Use actual WharfKit API signatures - Claude will use these for code generation
- Include common gotchas and non-obvious behaviors (e.g., `max - current_used` for available resources)
- Reference the correct `@wharfkit/*` package for each feature
- Update the "Reference Files" section in SKILL.md if adding new reference documents
