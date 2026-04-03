# Marketing Agent Skills

A collection of 25 AI agent skills for marketing tasks, built for Claude Code and similar AI coding assistants.

## Repository Structure

```
skills/                     # All skill directories
  <skill-name>/
    SKILL.md                # Skill definition and instructions
    references/             # Supporting reference files for the skill
README.md                   # Project overview and installation guide
package.json                # Dependencies (pptxgenjs for presentation export)
```

## Skill Format

Each skill lives in `skills/<skill-name>/SKILL.md` with a YAML frontmatter block:

```yaml
---
name: skill-name
description: "Trigger conditions and use cases"
metadata:
  version: x.x.x
---
```

The description field is critical — it's how Claude decides when to invoke the skill automatically.

## Available Skills

| Category | Skills |
|----------|--------|
| Strategy & Positioning | `product-positioning`, `product-messaging`, `product-launch-gtm`, `marketing-advantages` |
| Content & Copy | `ad-creative`, `landing-page`, `saas-landing-pages`, `press-release`, `copy-anatomy`, `ai-humanizer` |
| Research & Segmentation | `icp-persona`, `customer-segments`, `case-study-builder` |
| Growth & Experimentation | `experimentation`, `marketing-product-ideas`, `performance-marketing`, `lifecycle-marketing-campaigns`, `product-onboarding-activation` |
| Automation & Technical | `n8n-automation`, `openclaw`, `clay-gtm-outbound`, `remotion`, `vibe-coding` |
| Meta Skills | `agent-skill-builder`, `skill-to-prompt` |

## Installation

Skills are installed by copying them to `~/.claude/skills/`:

```bash
cp -r skills/* ~/.claude/skills/
```

## Adding or Editing Skills

- Keep `SKILL.md` frontmatter accurate — the `description` field controls auto-invocation
- Place supporting templates, frameworks, or reference docs in the skill's `references/` folder
- Follow the existing pattern: context gathering → execution → output formatting
- Skills may reference `.claude/product-marketing-context.md` for shared product context across sessions

## Common Tasks

**Add a new skill:**
1. Create `skills/<skill-name>/SKILL.md` following the frontmatter format above
2. Add supporting files in `skills/<skill-name>/references/` if needed
3. Add an entry to the skills table in `README.md`

**Update a skill:**
- Edit `skills/<skill-name>/SKILL.md` directly
- Bump the `metadata.version` in the frontmatter

**Test a skill:**
- Install to `~/.claude/skills/` and invoke via `/skill-name` in Claude Code
