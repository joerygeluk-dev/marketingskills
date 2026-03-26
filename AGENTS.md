# CLAUDE.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). Skills install to `.agents/skills/` (the cross-agent standard). This repo also serves as a **Claude Code plugin marketplace** via `.claude-plugin/marketplace.json`.

- **Name**: Marketing Skills
- **GitHub**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Creator**: Corey Haines
- **License**: MIT
- **Current version**: 1.2.0 (all skills, as of 2026-03-14)

## Repository Structure

```
marketingskills/
├── .claude-plugin/
│   └── marketplace.json       # Claude Code plugin marketplace manifest
├── skills/                    # 33 Agent Skills (see list below)
│   └── skill-name/
│       ├── SKILL.md           # Required — main instructions (<500 lines)
│       ├── references/        # Optional — detailed docs loaded on demand
│       ├── scripts/           # Optional — executable code
│       ├── assets/            # Optional — templates, data files
│       └── evals/
│           └── evals.json     # Automated quality evals (197 total)
├── tools/
│   ├── clis/                  # 61 zero-dependency Node.js CLI tools (Node 18+)
│   ├── composio/              # Composio integration layer (quick start + toolkit mapping)
│   ├── integrations/          # 71 API integration guides per tool
│   └── REGISTRY.md            # Tool index with capabilities
├── AGENTS.md                  # Guidelines for non-Claude AI agents (mirrors this file)
├── CLAUDE.md                  # This file — Claude-specific agent instructions
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── VERSIONS.md                # Skill version history for update checks
├── validate-skills.sh         # Local validation script (bash)
└── validate-skills-official.sh # Validation using official skills-ref Python lib
```

## All 33 Skills

### Conversion Optimization
| Skill | Description |
|-------|-------------|
| `page-cro` | Any marketing page (homepage, landing, pricing, feature, blog) |
| `signup-flow-cro` | Registration, account creation, trial activation flows |
| `onboarding-cro` | Post-signup activation, first-run, time-to-value |
| `form-cro` | Lead capture, contact forms (non-signup) |
| `popup-cro` | Modals, overlays, slide-ins, banners |
| `paywall-upgrade-cro` | In-app paywalls, upgrade screens, upsell modals, feature gates |

### Content & Copy
| Skill | Description |
|-------|-------------|
| `copywriting` | Marketing page copy — homepage, landing pages, product pages |
| `copy-editing` | Edit and polish existing copy |
| `cold-email` | B2B cold outreach emails and follow-up sequences |
| `email-sequence` | Automated email flows, drip campaigns, lifecycle emails |
| `social-content` | LinkedIn, Twitter/X, Instagram, TikTok content creation |

### SEO & Discovery
| Skill | Description |
|-------|-------------|
| `seo-audit` | Technical and on-page SEO diagnosis |
| `ai-seo` | AI search optimization (AEO, GEO, LLMO, AI Overviews) |
| `programmatic-seo` | Scaled page generation from templates and data |
| `site-architecture` | Page hierarchy, navigation, URL structure, internal linking |
| `competitor-alternatives` | Comparison and alternative pages for SEO |
| `schema-markup` | Structured data and rich results |
| `content-strategy` | Content planning, topic selection, editorial strategy |

### Paid & Distribution
| Skill | Description |
|-------|-------------|
| `paid-ads` | Google, Meta, LinkedIn, Twitter/X, TikTok ad campaigns |
| `ad-creative` | Bulk ad creative generation and performance-based iteration |

### Measurement & Testing
| Skill | Description |
|-------|-------------|
| `analytics-tracking` | GA4, GTM, Mixpanel, Segment event tracking setup |
| `ab-test-setup` | Experiment design, hypothesis, sample size, stat sig |

### Retention & Growth
| Skill | Description |
|-------|-------------|
| `churn-prevention` | Cancel flows, save offers, dunning, payment recovery |
| `free-tool-strategy` | Marketing tools and calculators for SEO / lead gen |
| `referral-program` | Referral and affiliate programs, word-of-mouth |
| `lead-magnets` | Lead magnet strategy, format selection, conversion optimization |

### Strategy & Monetization
| Skill | Description |
|-------|-------------|
| `marketing-ideas` | 140+ SaaS marketing ideas by category |
| `marketing-psychology` | Mental models, behavioral science applied to marketing |
| `launch-strategy` | Product launches, feature announcements, release plans |
| `pricing-strategy` | Pricing, packaging, and monetization strategy |

### Sales & RevOps
| Skill | Description |
|-------|-------------|
| `revops` | Lead lifecycle, scoring, routing, pipeline management, CRM automation |
| `sales-enablement` | Sales decks, one-pagers, objection handling, demo scripts |

### Foundation
| Skill | Description |
|-------|-------------|
| `product-marketing-context` | Core context file: product, audience, positioning (read by all other skills) |

## Build / Lint / Test Commands

**Skills** are content-only (no build step). Validate with:

```bash
# Local bash validator (checks name, description, line count)
./validate-skills.sh

# Official skills-ref validator (Python, clones from GitHub on first run)
./validate-skills-official.sh
```

Manual checks:
- YAML frontmatter is valid
- `name` field matches directory name exactly
- `name` is 1-64 chars, lowercase alphanumeric and hyphens only
- `description` is 1-1024 characters with trigger phrases
- `SKILL.md` is under 500 lines

**CLI tools** (`tools/clis/*.js`) are zero-dependency Node.js scripts (Node 18+). Verify with:

```bash
node --check tools/clis/<name>.js       # Syntax check
node tools/clis/<name>.js               # Show usage (no args = help)
node tools/clis/<name>.js <cmd> --dry-run  # Preview request without sending
```

**Evals** (`skills/<name>/evals/evals.json`): 197 evals across all 33 skills. Each eval has `id`, `prompt`, `expected_output`, `assertions[]`, and optional `files[]`. No automated runner is included in this repo — evals are consumed by external CI or testing harnesses.

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it. Include trigger phrases.
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs — use for `version`, `author`, etc.              |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

**Valid**: `page-cro`, `email-sequence`, `ab-test-setup`
**Invalid**: `Page-CRO`, `-page`, `page--cro`

### Skill Version Tracking

Skill versions live in `metadata.version` inside the frontmatter, e.g.:

```yaml
metadata:
  version: 1.2.0
```

Do **not** put `version:` at the top level — `validate-skills.sh` flags this as an error.

### Evals Format

```json
{
  "skill_name": "skill-name",
  "evals": [
    {
      "id": 1,
      "prompt": "...",
      "expected_output": "...",
      "assertions": ["..."],
      "files": []
    }
  ]
}
```

## Writing Style Guidelines

### Structure

- Keep `SKILL.md` under 500 lines (move details to `references/`)
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Use bullet points and numbered lists liberally
- Short paragraphs (2-4 sentences max)

### Tone

- Direct and instructional
- Second person ("You are a conversion rate optimization expert")
- Professional but approachable

### Formatting

- Bold (`**text**`) for key terms
- Code blocks for examples and templates
- Tables for reference data
- No excessive emojis

### Clarity Principles

- Clarity over cleverness
- Specific over vague
- Active voice over passive
- One idea per section

### Description Field Best Practices

The `description` is critical for skill discovery. Include:
1. What the skill does
2. When to use it (trigger phrases)
3. Related skills for scope boundaries

```yaml
description: When the user wants to optimize conversions on any marketing page. Use when the user says "CRO," "conversion rate optimization," "this page isn't converting." For signup flows, see signup-flow-cro.
```

## Skill Dependency Pattern

Every skill reads `product-marketing-context` first:

```
Check for .agents/product-marketing-context.md
  (fallback: .claude/product-marketing-context.md for older setups)
→ Use that context before asking the user any questions
```

Skills also cross-reference each other. Key relationships:
- `copywriting` ↔ `page-cro` ↔ `ab-test-setup`
- `revops` ↔ `sales-enablement` ↔ `cold-email`
- `seo-audit` ↔ `schema-markup` ↔ `ai-seo`

## Claude Code Plugin

This repo serves as a plugin marketplace. The manifest at `.claude-plugin/marketplace.json` lists all skills for installation via:

```bash
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

## Git Workflow

### Branch Naming

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Documentation: `docs/description`

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat: add skill-name skill`
- `fix: improve clarity in page-cro`
- `docs: update README`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] `evals/evals.json` exists with at least one eval
- [ ] `VERSIONS.md` updated with the new skill and version
- [ ] `README.md` skills table updated (between `<!-- SKILLS:START -->` and `<!-- SKILLS:END -->`)
- [ ] `.claude-plugin/marketplace.json` updated if adding a new skill
- [ ] No sensitive data or credentials

## Tool Integrations

61 zero-dependency CLI tools in `tools/clis/` and 71 integration guides in `tools/integrations/`.

### MCP-Enabled Tools (native MCP servers)
`ga4`, `stripe`, `mailchimp`, `google-ads`, `resend`, `zapier`, `zoominfo`, `clay`, `supermetrics`, `coupler`, `outreach`, `crossbeam`, `composio`

### Composio (OAuth-heavy tools without native MCP)
HubSpot, Salesforce, Meta Ads, LinkedIn Ads, Google Sheets, Slack, Notion, and more.
- Setup: `tools/integrations/composio.md`
- Full toolkit mapping: `tools/composio/marketing-tools.md`

### Tool Discovery
```
tools/
├── REGISTRY.md              # Index of all tools with capabilities
├── clis/                    # 61 Node.js CLI scripts
├── composio/
│   ├── README.md            # Quick start guide
│   └── marketing-tools.md   # Full Composio toolkit mapping
└── integrations/            # 71 detailed API integration guides
```

### Skill → Tool Mapping Examples
- `referral-program` → rewardful, tolt, dub-co, mention-me
- `analytics-tracking` → ga4, mixpanel, segment
- `email-sequence` → customer-io, mailchimp, resend
- `paid-ads` → google-ads, meta-ads, linkedin-ads

## Checking for Updates

When using any skill from this repository:

1. **Once per session**, on first skill use, check for updates:
   - Fetch `VERSIONS.md` from GitHub: `https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md`
   - Compare versions against local skill files

2. **Only prompt if meaningful**:
   - 2 or more skills have updates, OR
   - Any skill has a major version bump (e.g., 1.x to 2.x)

3. **Non-blocking notification** at end of response:
   ```
   ---
   Skills update available: X marketing skills have updates.
   Say "update skills" to update automatically, or run `git pull` in your marketingskills folder.
   ```

4. **If user says "update skills"**:
   - Run `git pull` in the marketingskills directory
   - Confirm what was updated

## Skill Categories

See `README.md` for the current list of skills organized by category. When adding new skills, follow the naming patterns of existing skills in that category.
