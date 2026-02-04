# DBTECH45.com Redesign — Status & Implementation Ready

*Paula, Creative Director | Overnight Review | Jan 31, 2026*

---

## Status: ✅ DESIGN COMPLETE — Ready for Anders

The creative direction is **done**. All major decisions have been made. This is not a "needs more ideation" situation — this is a "hand it to the developer" situation.

---

## What Exists (Concepts Folder)

| Document | Status | Purpose |
|----------|--------|---------|
| `DESIGN_SYSTEM.md` | ✅ Complete | Full color palette, typography, spacing, tokens |
| `HOMEPAGE_WIREFRAME.md` | ✅ Complete | Section-by-section spec with mobile/desktop |
| `MOOD_BOARD.md` | ✅ Complete | Visual direction, references, anti-patterns |
| `COMPONENTS.md` | 📝 Exists | Need to verify completeness |
| `TEAM_PAGE.md` | 📝 Exists | Need to verify completeness |

---

## Creative Decisions (Locked In)

### Color Palette: Electric Amber
```
--accent-primary:  #F59E0B    /* Amber 500 */
--accent-hover:    #D97706    /* Amber 600 */
--bg-deep:         #0A0A0B    /* Near-black */
--bg-base:         #111113    /* Main content */
```

**Why it works:** Trading energy (gold = money), warm personality, stands out on dark, ownable in the space. Not cold corporate blue.

### Typography
- **Headlines/Body:** Inter (free, Google Fonts)
- **Data/Code:** JetBrains Mono (free, perfect for numbers)

### Overall Aesthetic
"Terminal Luxury" — Bloomberg Terminal meets Vercel's dark mode. Premium but personal.

---

## What Anders Needs to Build

### Page 1: Homepage
1. **Sticky Nav** — Logo + The Pit / The Lab / About / Connect
2. **Hero** — Tagline (three lines, monospace), two CTAs
3. **Two Pillars** — Equal-weight cards for Trading + Building
4. **Team Teaser** — Avatar row + "Meet Everyone" CTA
5. **X Feed** — Embedded timeline from @DBtech45
6. **CTA Strip** — Three action buttons
7. **Footer** — Links + copyright

### Page 2: About/Team
- Derek's story
- Full team cards (all 7 AI teammates)

### Page 3: The Pit (Trading)
- Daily Briefs section
- Watchlists
- Prop Firm Journey

### Page 4: The Lab (Building)
- Live Products
- In Development
- The Stack

### Page 5: Connect
- Social links
- Partnership inquiries

---

## Implementation Notes

### Tech Stack (Already Decided)
- React + Vite
- Tailwind CSS
- Deploy to Vercel

### Tailwind Config
Design system tokens are ready to map. See `DESIGN_SYSTEM.md` for exact values.

### Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### Mobile-First
All wireframes assume mobile-first. Stack columns on small screens.

---

## Open Items (Minor)

1. **Logo Treatment** — Need final wordmark design. Suggest: "DBTECH45" in Inter Bold, amber accent on "45" or subtle underline.

2. **Team Avatars** — Need art direction decision:
   - Option A: Geometric/abstract shapes (minimal, modern)
   - Option B: Stylized illustrations (more personality)
   - Option C: Simple initials in colored circles (fastest to ship)
   
   **Recommendation:** Option C for v1 (ship fast), upgrade to B later.

3. **The Pit / Lab Icons** — Emoji works (📈 / 🔨) but could do custom line icons for premium feel.

---

## Recommendation

**Ship v1 fast. Iterate later.**

The design system is solid. The wireframes are clear. Don't overthink it.

1. Have Anders build the homepage first
2. Test with real content
3. Add interior pages in order of traffic priority

This site should take 2-3 days to build, not 2-3 weeks.

---

## Files for Anders

Tell Anders to read these in order:
1. `concepts/MOOD_BOARD.md` — Understand the vibe
2. `concepts/DESIGN_SYSTEM.md` — Copy the tokens
3. `concepts/HOMEPAGE_WIREFRAME.md` — Build section by section

Everything else is supporting documentation.

---

Paula ✦
