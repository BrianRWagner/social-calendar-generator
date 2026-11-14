# Social Calendar Generator

**Generate 8-week themed social media calendars from brand context.**

Built from a proven CMO workflow (a real 8-week, multi-brand calendar, Mar 2026). Input brand info, get 24-32 platform-specific posts with hooks, angles, and CTAs.

## Quick Start

```bash
# Install (Claude Code)
git clone https://github.com/BrianRWagner/social-calendar-generator.git ~/.claude/skills/social-calendar-generator

# Use
"Generate a social calendar for [your brand]"
```

## What It Does

- **Input:** Brand name, industry, 3-6 products/services, content pillars, posting frequency
- **Output:** 8-week calendar with 24-32 complete posts (LinkedIn/Twitter/Instagram)
- **Time saved:** 3-5 hours/week (manual calendar planning)
- **Format:** Themed weeks, platform-specific posts, complete structure (hook + body + CTA)

## Example

```yaml
Input:
  brand: "TaskFlow AI"
  industry: "SaaS - Project Management"
  products: ["AI task prioritization", "Team collaboration", "Progress tracking"]
  pillars: ["Productivity tips", "Team efficiency", "Product features"]
  frequency: "3x/week"
  platforms: ["linkedin", "twitter"]

Output:
  8-week calendar, 24 posts total
  Themes: Product Focus, Customer Stories, Industry Insights, etc.
  LinkedIn: 2-3 paragraph thought leadership
  Twitter: Punchy 1-2 paragraph hooks
```

## Files

- `SKILL.md` — Full documentation (Claude Code / Cursor / Windsurf)
- `references/examples.md` — 3 complete example outputs
- `README.md` — This file

## Installation

### Claude Code
```bash
git clone https://github.com/BrianRWagner/social-calendar-generator.git ~/.claude/skills/social-calendar-generator
```

### Codex, ChatGPT (incl. Dots), Meta Muse, Grok
Upload or paste `SKILL.md` as the assistant's instructions (Codex: copy the folder into its skills directory, e.g. `~/.agents/skills/`).

### Cursor / Windsurf
```bash
# Clone or download, then add SKILL.md to your rules directory
```

## Usage

Invoke with:
- "Generate a social calendar for [brand name]"
- "Create an 8-week content plan for [company]"
- "Build a themed social media calendar"

Provide:
- Brand name and industry
- 3-6 products/services
- 3-5 content pillars
- Posting frequency (2x, 3x, or 4x per week)
- Platforms (linkedin, twitter, instagram)

## Requirements

- Claude Code (native), or any assistant that can follow SKILL.md as instructions: OpenAI Codex, ChatGPT (incl. Dots), Meta Muse, Grok, Cursor
- No API keys required
- No external dependencies

## Version

**v1.0.0** (2026-04-05)

## License

MIT License. Free to use, modify, distribute.

## Author

Brian Wagner ([@BrianRWagner](https://github.com/BrianRWagner))  
Built from: a real 8-week, multi-brand social calendar workflow (Mar 2026)

## Support

Issues? Questions? Open an issue on this repo: https://github.com/BrianRWagner/social-calendar-generator/issues
