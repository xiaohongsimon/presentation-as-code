# Presentation as Code

A methodology and Claude Code skill for creating high-quality, interactive HTML presentations through AI collaboration.

Born from a real project — a 5-module, 35+ slide interactive training for 40 legal professionals with zero coding background. After surviving Reveal.js failures, dark theme rejections, and multiple narrative rewrites, the hard-won lessons became this skill.

## Philosophy

**Story first. Design second. Interactivity third.**

Don't start with "what chart looks cool" — start with "what should the audience remember after they leave."

## What You Get

- **Standalone HTML slides** — no CDN, no build step, works offline, double-click to open
- **Modular architecture** — one file per module, shared CSS/JS, easy to reorder
- **Battle-tested design system** — CSS variables, component library, proven on real audiences
- **A "constitution"** — non-negotiable visual balance rules learned from painful feedback
- **Narrative framework** — urgency → demystification → tools → mastery → action

## Architecture

```
your-presentation/
  00-opening.html      # Each module = standalone HTML
  01-topic-a.html
  02-topic-b.html
  style.css            # Shared design system
  slides.js            # Shared navigation (scroll-snap + keyboard)
```

## Quick Start

### Install as Claude Code Skill

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/xiaohongsimon/presentation-as-code.git \
  ~/.claude/skills/presentation-as-code
```

That's it. Claude Code auto-discovers skills from `~/.claude/skills/`. Say "make a presentation about X" or "create slides for Y" and it activates.

### What's Inside

| File | Purpose |
|------|---------|
| `SKILL.md` | Main methodology — Claude reads this automatically |
| `constitution.md` | Non-negotiable design rules (visual balance, information density, etc.) |
| `design-system-reference.md` | Component snippets for quick reference (cards, charts, flows, mockups) |
| `README-zh.md` | Chinese documentation |

## The Five Phases

| Phase | What | Key Output |
|-------|------|-----------|
| 1. Narrative Architecture | Define audience, design story arc, one "remember this" per module | Module outline |
| 2. Design System | CSS variables, component library, typography, color semantics | style.css |
| 3. Content Construction | One section per slide, data visualization over text | Module HTML files |
| 4. Interactive Layer | Chart.js, SVG animations, phone/terminal mockups, live demos | Enhanced experience |
| 5. Stress Test | Offline test, keyboard nav, mobile, "grandma test" | Final version |

## Design Principles (from the Constitution)

1. **One idea per slide.** If there are 2+ layers of nesting, stop and cut.
2. **Visual balance is a hard constraint.** Two-column heights must match. Card text lines must align.
3. **Screenshots must be readable.** Phone screenshots >= 50vh. Landscape >= 80% width.
4. **White background by default (~80%).** Dark only at structural turning points.
5. **Oral supplement over cramming.** If it doesn't fit, say it out loud. Slides are prompts, not scripts.

## Narrative Template

```
Opening: Why you should care RIGHT NOW (data-driven urgency)
  ↓
Demystify: It's not that mysterious (everyday analogies)
  ↓
Tools: Weapons at your disposal (live demo > screenshots > text)
  ↓
Level Up: The mindset to master it (frameworks and methodology)
  ↓
Action: What I actually do (personal practice > abstract vision)
```

## Component Library

The design system includes ready-to-use components:

- **Card Grid** — information blocks with colored borders
- **Highlight Box** — key takeaway per slide (mandatory)
- **Bar Chart** — pure HTML/CSS horizontal bars with gradients
- **Flow Diagram** — sequential steps with arrows
- **Comparison** — side-by-side before/after
- **Phone Mockup** — CSS-only with fake status bar
- **Terminal Mockup** — dark background with colored syntax
- **Badge** — inline colored pills for labels

See `design-system-reference.md` for copy-paste snippets.

## Lessons Learned

| Mistake | Why It Failed | Fix |
|---------|--------------|-----|
| Reveal.js single file | CDN down = white screen, 71KB unmaintainable | Standalone HTML per module |
| Dark theme everywhere | Non-tech audience felt intimidated | White base + color accents |
| Text walls | Audience reads ahead, stops listening | Data viz + one takeaway per slide |
| "What is AI" opening | Boring and condescending | Start with "Why should YOU care" |
| Ending with "future trends" | Abstract, no action | End with "what I actually do" |
| Unbalanced line breaks | Ugly wrapping on projector | Manual `<br>` at semantic breakpoints |

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI or IDE extension
- No other dependencies — the skill is pure markdown, the output is pure HTML/CSS/JS

## License

MIT

## Contributing

Issues and PRs welcome. If you've used this methodology for a real presentation, I'd love to hear about it.
