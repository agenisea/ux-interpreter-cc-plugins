# Contributing to UX Interpreter Plugin

Thanks for your interest in contributing to the UX Interpreter plugin for Claude Code!

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Make your changes
4. Test with Claude Code locally

## Development Workflow

```bash
# Add the local marketplace for testing
/plugin marketplace add ./

# Install the plugin
/plugin install ux-interpreter@ux-interpreter-marketplace

# Test your changes
/ux-interpreter
```

## How to Contribute

### Reporting Bugs

- Check existing issues first to avoid duplicates
- Use a clear, descriptive title
- Include steps to reproduce the issue
- Describe expected vs actual behavior

### Suggesting Features

- Open an issue describing the feature
- Explain the use case and why it would be valuable
- Be open to discussion about implementation approaches

### Pull Requests

1. Create a branch from `main` for your changes
2. Make your changes with clear, focused commits
3. Test all commands and skills locally
4. Open a PR with a clear description of changes
5. Link any related issues

## Code Style

- Follow existing patterns in the codebase
- Keep commands, agents, and skills focused and single-purpose
- Use consistent YAML frontmatter structure
- Include `## Research First` sections in commands/skills
- Include `## Tone` sections for persona consistency

## Areas for Contribution

- **Token extraction**: Improve accuracy of typography, spacing, color detection
- **Export formats**: Add new output formats (Tokens Studio, Style Dictionary, etc.)
- **Prompt improvements**: Enhance system prompts for better output
- **Trigger phrases**: Improve skill activation descriptions
- **Documentation**: Examples, tutorials, use cases
- **Cost optimization**: Reduce token consumption while maintaining quality

## Plugin Structure

```
claude-code/plugins/ux-interpreter/
├── .claude-plugin/
│   └── plugin.json       # Plugin manifest
├── commands/             # Slash commands
├── agents/               # Subagent definitions
└── skills/               # Agent skills (SKILL.md)
```

## Prerequisites

UX Interpreter requires Playwright MCP. Make sure it's installed:

```bash
claude mcp add --scope user playwright npx '@playwright/mcp@latest'
```

## Questions?

Open an issue or reach out to the maintainers. We're happy to help!
