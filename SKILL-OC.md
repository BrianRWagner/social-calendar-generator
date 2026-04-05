---
name: social-calendar-generator
version: 1.0.0
price: $24
---

# Social Calendar Generator

Generate 8-week themed social calendars. Input: brand context. Output: 24-32 platform-specific posts.

## Trigger
"Generate social calendar for [brand]" | "Create 8-week content plan"

## Input
```
brand: name, industry
products: 3-6 items
pillars: 3-5 themes
frequency: 2x, 3x, or 4x/week
platforms: linkedin, twitter, instagram
```

## Process
1. Parse input → validate (min 3 products)
2. Generate 8 weekly themes:
   - W1: Product Focus | W2: Customer Stories | W3: Industry Insights  
   - W4: Behind-Scenes | W5: Tips/How-Tos | W6: Feature Deep-Dive  
   - W7: Community | W8: Vision/Future
3. For each week → generate posts:
   - Rotate platforms
   - Match theme to content angle
   - Platform-specific format (LinkedIn = 2-3¶, Twitter = 1-2¶, Insta = caption)
   - Structure: Hook → Body → CTA
4. Apply brand tone (professional/casual/inspiring/educational)
5. Output markdown calendar

## Output
```markdown
# 8-Week Social Calendar: [Brand]

## Week 1: [Theme]
### Post 1 (LinkedIn) - Monday
Hook: [opener]
Body: [2-3 paragraphs]
CTA: [action]

[Repeat 24-32 posts total]
```

## Gotchas
- <3 products → expand angles per product
- Generic pillars → prompt for specifics
- 5x/week = 40 posts (warn if resource-thin)
- Twitter 280 chars, Instagram front-load 125 chars
- Vary CTAs (engagement/traffic/conversion/community, max 1 hard sell/week)

## Examples
SaaS (3x/week) → 24 posts, LinkedIn + Twitter, productivity themes  
Dental (2x/week) → 16 posts, Instagram + LinkedIn, health tips  
E-comm (4x/week) → 32 posts, all platforms, sustainability + fashion

---
**Install:** `openclaw skills install social-calendar-generator`
