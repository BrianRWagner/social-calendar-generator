---
name: social-calendar-generator
description: Generate 8-week themed social media calendars from brand context. Input brand info + products, output platform-specific posts (LinkedIn/Twitter/Instagram) with hooks, angles, and CTAs. Built from a proven CMO workflow (a real 8-week, multi-brand calendar, Mar 2026).
version: 1.0.0
author: Brian Wagner (@BrianRWagner)
license: MIT
price: $24
compatibility: claude-code>=1.0
tags: marketing, social-media, content-calendar, automation, cmo-tools
---

# Social Calendar Generator

## When to Use This Skill

Invoke when you need to:
- Generate an 8-week social media content calendar
- Plan themed content campaigns for a brand
- Create platform-specific posts (LinkedIn, Twitter, Instagram) at scale
- Save 3-5 hours of manual calendar planning

**Trigger phrases:**
- "Generate a social calendar for [brand]"
- "Create an 8-week content plan"
- "Build a themed social media calendar"
- "I need social posts for the next 2 months"

## What This Skill Does

Takes brand context (name, industry, products/services, content pillars) and generates an 8-week themed social media calendar with:
- **Themed weeks** (each week has a cohesive content angle)
- **2-4 posts per week** (configurable based on posting frequency)
- **Platform-specific formatting** (LinkedIn thought leadership, Twitter hooks, Instagram captions)
- **Complete post structure** (hook + angle + body + CTA for each post)
- **Content variety** (product features, customer stories, industry insights, behind-the-scenes, tips/how-tos)

**Built from proven workflow:** This isn't a generic template. It's based on the actual 8-week social calendar built for a multi-brand healthcare company (6 brands) in March 2026 using existing content assets.

## Input Specification

```yaml
brand_context:
  name: string (brand/company name)
  industry: string (industry/vertical)
  products_services: array[3-6] (list of main offerings)
  content_pillars: array[3-5] (core themes/topics)
  posting_frequency: string (2x/week, 3x/week, 4x/week)
  platforms: array (linkedin, twitter, instagram - one or more)
  tone: string (optional - professional, casual, inspiring, educational)
```

**Example input:**
```yaml
brand_context:
  name: "FlowTask"
  industry: "SaaS - Project Management"
  products_services:
    - "AI-powered task prioritization"
    - "Team collaboration workspace"
    - "Automated progress tracking"
  content_pillars:
    - "Productivity tips"
    - "Team efficiency"
    - "Product features"
  posting_frequency: "3x/week"
  platforms: ["linkedin", "twitter"]
  tone: "professional but approachable"
```

## Output Specification

8-week calendar in markdown format with:

```markdown
# 8-Week Social Calendar: [Brand Name]

## Week 1: [Theme]
**Focus:** [Weekly content angle]

### Post 1 (Platform) - [Day]
**Hook:** [Attention-grabbing opener]
**Angle:** [Content approach]
**Body:** [Main content, 2-3 paragraphs for LinkedIn, 1-2 for Twitter/Instagram]
**CTA:** [Call to action]

### Post 2 (Platform) - [Day]
[Same structure]

[Repeat for all posts]

## Week 2: [Theme]
[Repeat structure]

[Continue through Week 8]
```

**Total output:** 24-32 complete posts (depending on posting frequency), ready to schedule.

## Step-by-Step Execution

### Step 1: Parse Input & Validate
```
- Extract brand_context from user input
- Validate required fields (name, industry, products_services minimum 3)
- Default posting_frequency to "3x/week" if not specified
- Default platforms to ["linkedin", "twitter"] if not specified
```

### Step 2: Generate Weekly Themes
```
Create 8 themed weeks based on content_pillars:
- Week 1: Product Focus (features, benefits, use cases)
- Week 2: Customer Stories (testimonials, case studies, results)
- Week 3: Industry Insights (trends, challenges, opportunities)
- Week 4: Behind-the-Scenes (team, process, culture)
- Week 5: Tips & How-Tos (educational, actionable advice)
- Week 6: Product Deep-Dive (specific feature spotlight)
- Week 7: Community & Engagement (UGC, user questions, polls)
- Week 8: Vision & Future (roadmap, upcoming features, thought leadership)

Rotate content_pillars across themes to maintain variety.
```

### Step 3: Generate Posts for Each Week
```
For each week:
  For each post slot (based on posting_frequency):
    1. Select platform (rotate through platforms array)
    2. Choose content angle (varies by theme + platform)
    3. Generate hook (platform-specific)
    4. Write body (length varies by platform)
    5. Add CTA (aligned with post goal)
    
Platform-specific formatting:
- LinkedIn: 2-3 paragraphs, thought leadership tone, professional CTAs
- Twitter: 1-2 paragraphs, punchy hooks, link CTAs
- Instagram: Caption format, emoji usage, hashtag suggestions
```

### Step 4: Apply Brand Voice
```
Adjust tone based on tone input:
- Professional: Industry language, data-driven, authoritative
- Casual: Conversational, relatable, emoji-friendly
- Inspiring: Motivational language, vision-forward, aspirational
- Educational: How-to structure, step-by-step, actionable

Match tone across all 8 weeks for consistency.
```

### Step 5: Output Formatting
```
- Structure as markdown (easy to copy/paste)
- Include week numbers and themes as headers
- Label each post with platform and suggested day
- Add spacing for readability
- Include summary at top (total posts, platforms, frequency)
```

## Usage Examples

### Example 1: SaaS Startup
```
Input:
  name: "TaskFlow AI"
  industry: "SaaS - Productivity"
  products_services: ["AI task prioritization", "Team collaboration", "Progress tracking"]
  content_pillars: ["Productivity tips", "Team efficiency", "Product features"]
  posting_frequency: "3x/week"
  platforms: ["linkedin", "twitter"]

Output:
  8-week calendar, 24 posts total (3/week × 8 weeks)
  Themes rotate through product features, customer stories, productivity tips
  LinkedIn: thought leadership posts about team efficiency
  Twitter: quick productivity tips with product tie-ins
```

### Example 2: Local Service Business
```
Input:
  name: "Bright Smiles Dental"
  industry: "Healthcare - Dental"
  products_services: ["General dentistry", "Cosmetic procedures", "Emergency care"]
  content_pillars: ["Oral health tips", "Patient stories", "Service spotlights"]
  posting_frequency: "2x/week"
  platforms: ["instagram", "linkedin"]

Output:
  8-week calendar, 16 posts total (2/week × 8 weeks)
  Themes: dental health education, patient testimonials, service highlights
  Instagram: Before/after concepts, patient story captions
  LinkedIn: Professional dental health insights, practice updates
```

### Example 3: E-commerce Brand
```
Input:
  name: "EcoThreads"
  industry: "E-commerce - Sustainable Fashion"
  products_services: ["Organic cotton basics", "Recycled activewear", "Eco-friendly accessories"]
  content_pillars: ["Sustainability", "Fashion tips", "Product launches"]
  posting_frequency: "4x/week"
  platforms: ["instagram", "twitter", "linkedin"]

Output:
  8-week calendar, 32 posts total (4/week × 8 weeks)
  Themes: sustainability education, styling tips, product features, brand values
  Instagram: Product visuals, sustainability stories, customer UGC
  Twitter: Quick fashion tips, eco-facts, product drops
  LinkedIn: Industry insights on sustainable fashion, supply chain transparency
```

## Gotchas & Edge Cases

### 1. Too Few Products/Services
**Problem:** Brand lists only 1-2 products, not enough variety for 8 weeks  
**Solution:** Expand content angles per product (features, use cases, customer segments, comparisons, tips). One product can generate 16+ post ideas.

### 2. Generic Content Pillars
**Problem:** Pillars like "quality" or "innovation" are too vague  
**Solution:** Prompt user to specify: "Quality in what area? Innovation how?" Convert generic pillars into specific angles (e.g., "Quality → Rigorous testing process").

### 3: Platform Mismatch
**Problem:** B2B brand requests Instagram-heavy calendar  
**Solution:** Flag mismatch ("Instagram may not be your primary B2B channel"), but generate anyway. Let user decide.

### 4. Posting Frequency Overload
**Problem:** User requests 5x/week but brand has thin content resources  
**Solution:** Warn that 5x/week = 40 posts total. Suggest starting at 3x/week, scaling up based on performance.

### 5. Tone Inconsistency
**Problem:** Brand has no defined tone, output feels generic  
**Solution:** Default to "professional but approachable." Recommend tone audit after first week of posts.

### 6. Week 8 Fatigue
**Problem:** By Week 8, themes feel repetitive  
**Solution:** Make Week 8 "Vision & Future" — forward-looking content resets the cycle for potential Week 9+.

### 7. Platform Character Limits
**Problem:** Twitter/Instagram have strict limits, posts get cut off  
**Solution:** Twitter = max 280 chars (2-3 sentences). Instagram captions = max 2200 chars but front-load first 125 (before "more" fold).

### 8. CTA Overuse
**Problem:** Every post ends with "Sign up now!" — feels spammy  
**Solution:** Vary CTAs: engagement (ask question), traffic (link to blog), conversion (demo/trial), community (share your story). Max 1 hard CTA per week.

## Advanced Usage

### Batch Generation for Multiple Brands
```
For agencies managing multiple clients:
- Run skill once per client with their brand_context
- Output to separate markdown files: client-name-8week-calendar.md
- Maintain consistent structure across all clients for easier review
```

### Integration with Scheduling Tools
```
Export calendar to CSV format for bulk upload to:
- Buffer, Hootsuite, Later (social scheduling tools)
- Format: Date, Platform, Post Text, CTA Link, Image Note
```

### Quarterly Planning
```
Generate 3 consecutive 8-week calendars (24 weeks total):
- Q1: Weeks 1-8
- Q2: Weeks 9-16
- Q3: Weeks 17-24
Adjust themes seasonally (e.g., Q4 = holiday content, year-in-review)
```

## Related Skills

- **content-repurposing-engine** — Turn long-form content into social posts
- **linkedin-launch-kit** — Generate launch post sequences
- **brand-voice-extractor** — Extract voice guidelines from existing content (feed into tone parameter)

## Version History

- **v1.0.0** (2026-04-05) — Initial release. Based on a real 8-week calendar workflow (Mar 2026). Supports LinkedIn, Twitter, Instagram. 8 themed weeks, 2-4 posts/week.

## License

MIT License. Free to use, modify, and distribute. Attribution appreciated but not required.

---

**Built by:** Brian Wagner (@BrianRWagner)  
**Source:** Proven CMO workflow (Mar 2026)  
**Install:** `git clone https://github.com/BrianRWagner/social-calendar-generator.git ~/.claude/skills/social-calendar-generator`
