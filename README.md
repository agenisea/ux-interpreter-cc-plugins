# UX Interpreter

**Extract design tokens from any website using Playwright MCP vision workflows.**

Navigate like a human. See like a designer. Output build-ready tokens.

## The Problem

Replicating a design system from an existing website requires manually inspecting elements, guessing at type scales, and reverse-engineering spacing systems. This is tedious, imprecise, and misses the *why* behind design decisions.

## The Solution

UX Interpreter uses Playwright MCP to navigate websites like a human, capture screenshots at strategic moments, and interpret visual design through Claude's vision capabilities. It outputs quantitative design blueprints with confidence scores and decision traces—not false precision.

- **3-Pass Capture Protocol** — Structure, components, and interactions
- **Token Ranges with Confidence** — Honest about what vision can determine
- **Content Semantics** — Site type, voice/tone, visual-verbal alignment
- **Strategy Inference** — Why designs work, not just what they contain
- **Multiple Export Formats** — JSON, CSS Variables, Tailwind, Figma Tokens

## Quick Start

```bash
# Add the marketplace
/plugin marketplace add agenisea/ux-interpreter-cc-plugins

# Install the plugin
/plugin install ux-interpreter@ux-interpreter-marketplace
```

### Prerequisite: Playwright MCP

UX Interpreter requires Playwright MCP for browser automation:

```bash
# Add globally (recommended)
claude mcp add --scope user playwright npx '@playwright/mcp@latest'
```

Verify installation:
```bash
/mcp
# Should show "playwright" in the list
```

## Costs

### What's Free

| Component | Cost | Notes |
|-----------|------|-------|
| **Playwright** | Free | Open source, Apache 2.0 license |
| **Playwright MCP** | Free | Open source integration |
| **UX Interpreter Plugin** | Free | MIT license |

### What Costs Money

| Component | Cost | Notes |
|-----------|------|-------|
| **Claude API Tokens** | Usage-based | Screenshots sent to Claude Vision |

**UX Interpreter is token-intensive** because it:
1. Captures multiple screenshots (3-pass protocol = 5-10+ screenshots per site)
2. Sends images to Claude Vision (each screenshot ≈ 1,000-2,000+ tokens)
3. Performs detailed analysis on each screenshot

### Estimated Token Consumption

| Analysis Type | Screenshots | Estimated Tokens |
|---------------|-------------|------------------|
| Single site (basic) | 5-8 | 10,000 - 20,000 |
| Single site (thorough) | 10-15 | 20,000 - 40,000 |
| Competitive (3 sites) | 20-30 | 50,000 - 100,000 |
| Competitive (5 sites) | 35-50 | 80,000 - 150,000 |

### Cost Optimization Tips

1. **Focus extraction** — Request specific tokens only
   - `"Extract only typography from example.com"` (fewer screenshots)

2. **Skip interaction pass** — For simple analysis
   - `"Analyze example.com structure and colors, skip hover states"`

3. **Single viewport** — Skip responsive analysis if not needed
   - `"Analyze example.com at desktop only"`

## Commands

| Command | Description |
|---------|-------------|
| `/ux-interpreter` | Extract design tokens from a website URL |

## Skills (Auto-Triggered)

Skills are automatically invoked by Claude based on trigger phrases:

| Skill | Trigger Phrases | Purpose |
|-------|-----------------|---------|
| **ux-interpreter** | "ux-interpreter", "extract design tokens from [url]", "analyze design system of [url]", "design tokens from [url]", "competitive design analysis" | Design token extraction |

## Usage Examples

### Single Site Analysis

```
/ux-interpreter

Analyze https://stellar-tasks.app for design tokens
```

**Outputs:**
- Typography scale and fonts
- Color palette with roles
- Spacing system
- Layout grid
- Strategy analysis
- Decision traces

### Competitive Analysis

```
/ux-interpreter

Compare design systems: glorious-payments.com, nimbus-deploy.io, clarity-docs.so
```

**Outputs:**
- Pattern overlap matrix
- Composite tokens (consensus)
- Divergence analysis
- Differentiation opportunities

### Specific Extraction

```
> Extract only the typography system from codeforge.dev

> What spacing scale does windstyle-ui.dev use?

> Analyze the color palette of pixelcraft.design
```

### Export Formats

```
> Analyze glorious-payments.com and export as CSS variables

> Extract tokens from stellar-tasks.app in Figma format

> Generate Tailwind config from nimbus-deploy.io design system
```

## Output Formats

| Format | Use Case |
|--------|----------|
| **JSON** | Full blueprint with metadata |
| **CSS Variables** | Ready-to-use custom properties |
| **Tailwind** | theme.extend configuration |
| **Figma Tokens** | Import to Figma |
| **Markdown** | Human-readable report |

## How It Works

### 3-Pass Capture Protocol

| Pass | Focus | What's Captured |
|------|-------|-----------------|
| **1. Structure** | Page architecture | Full page @ 1440px, section boundaries |
| **2. Components** | UI elements | Each section's components, states |
| **3. Interactions** | Dynamic behavior | Hover states, responsive (768px, 375px) |

### Decision Traces

Every extracted token includes evidence:

```json
{
  "observed": "H1 appears ~3x body size, H2 ~2.25x body",
  "measured": "Ratios: 1.33, 2.25, 3.0 between levels",
  "inferred": "Clustering around 1.25 multiplier",
  "blueprint_rule": { "scale_ratio": 1.25, "confidence": 0.82 }
}
```

## Accuracy & Limitations

UX Interpreter uses **Claude Opus 4.5** vision capabilities to interpret design systems. We validated output against actual source code to establish expected accuracy:

| Category | Accuracy | Notes |
|----------|----------|-------|
| **Colors (structure)** | 85-90% | Hex values ±10-15% |
| **Typography (scale)** | 80-85% | Hierarchy and ratios |
| **Font family** | ~60% | Improved with classification approach |
| **Spacing** | 75-80% | Values in ranges |
| **Components** | 80-85% | Patterns, not exact CSS |
| **Content Strategy** | 90-95% | Highest accuracy |
| **Overall** | ~78% | |

### What This Means

- **High confidence**: Color palettes, typography scales, component patterns, content strategy
- **Lower confidence**: Exact font names, precise hex values, pixel measurements
- **Mitigation**: We output ranges with confidence scores, not false precision

## Philosophy

### Human-First Interpretation

- **Ranges over false precision** — Honest about what vision can and cannot determine
- **Systems over pixels** — Extract the underlying logic, not just measurements
- **Strategy over specs** — Explain *why* designs work, not just *what* they contain
- **Evidence over assumption** — Every token traces back to visual evidence

### What UX-Interpreter IS

- **Visual Language Interpreter** — See screenshots, not HTML
- **Quantitative Analyst** — Output ranges with confidence scores
- **Strategy Inferrer** — Explain why designs work

### What UX-Interpreter is NOT

- **Web Scraper** — We don't parse HTML/CSS
- **Design Auditor** — We don't grade or critique
- **Brand Copier** — We extract systems, not identities

## Ethics

- Extract **systems**, not brands
- Output **ranges** with confidence scores
- **Respect** robots.txt
- **No** form submission or auth bypass
- Screenshots are **temporary**

## Security & Trust Model

- **No external dependencies** — All functionality is self-contained
- **No data collection** — Your prompts and outputs stay local
- **No network calls** — Except for Playwright (browser) and Claude API
- **Open source** — Full transparency, audit the code yourself

## Requirements

- Claude Code 1.0 or later
- Playwright MCP server

## License

MIT License — see [LICENSE](LICENSE) for details.

## Links

- [Repository](https://github.com/agenisea/ux-interpreter-cc-plugins)
- [Issues](https://github.com/agenisea/ux-interpreter-cc-plugins/issues)

---

Built by [Agenisea™](https://agenisea.ai) 🪼
