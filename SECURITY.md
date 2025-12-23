# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this plugin, please report it responsibly:

1. **Do not** open a public issue
2. Email the maintainers directly or use GitHub's private vulnerability reporting feature
3. Include a detailed description of the vulnerability
4. Provide steps to reproduce if possible

We will respond within 48 hours and work with you to understand and address the issue.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| Latest  | Yes                |

## Security Considerations

### Plugin Architecture

This plugin is designed with security in mind:

- **No external dependencies** — All functionality is self-contained within Claude Code
- **No data collection** — Your prompts and outputs stay local to your Claude Code session
- **No persistent storage** — Screenshots are temporary and not saved
- **Open source** — Full transparency for security audits

### Network Activity

UX Interpreter makes two types of network calls:

1. **Playwright MCP** — Navigates to user-specified URLs to capture screenshots
2. **Claude API** — Sends screenshots for vision analysis (handled by Claude Code)

The plugin itself makes no additional network requests.

### Data Handling

This plugin:

- Does not store any user data
- Does not log prompts or outputs
- Does not transmit data to external services beyond the above
- Operates entirely within Claude Code's security model
- Screenshots are temporary and discarded after analysis

### Website Access

UX Interpreter navigates to websites specified by the user:

- **Respects robots.txt** — Will not access disallowed paths
- **No form submission** — Does not submit forms or authenticate
- **No auth bypass** — Does not attempt to circumvent login walls
- **Read-only** — Only captures screenshots, no modifications

## Best Practices for Users

1. **Only analyze public websites** — Don't analyze sites you don't have permission to access
2. **Review token costs** — Be aware of Claude API token consumption
3. **Keep Claude Code updated** — Security improvements are delivered through Claude Code updates
4. **Report issues** — Help us improve by reporting any security concerns

## Ethical Guidelines

UX Interpreter is designed for:

- Learning from public design systems
- Competitive analysis of publicly available sites
- Extracting design patterns (not brand identities)

It should **not** be used for:

- Accessing private or authenticated content
- Copying complete brand identities
- Scraping content for republication
- Circumventing access controls
