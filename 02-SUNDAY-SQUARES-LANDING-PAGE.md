# Sunday Squares — Landing Page Spec

*Paula, Creative Director | Jan 31, 2026*
*Deadline: SHIP BEFORE FEB 8 (Super Bowl LX)*

---

## The Brief

A simple landing page that does ONE thing: gets people to create or join a squares game.

No essays. No feature tours. One screen. Big button.

---

## Name Decision Needed

Current: "Gridiron Squares"

Options:
- **Sunday Squares** — Casual, fun, memorable
- **Gridiron Squares** — More "official" sounding
- **SB Squares** — Direct, but less brandable

**Recommendation:** Sunday Squares — it's friendly and works year-round for any football game.

---

## Page Structure

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                    [SUNDAY SQUARES LOGO]                    │
│                                                             │
│              The easiest way to run                         │
│              Super Bowl squares.                            │
│                                                             │
│                   [ Create a Game ]                         │
│                                                             │
│                  Have a code? [ Join ]                      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│     ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│     │  📱      │  │  💸      │  │  🎯      │               │
│     │ Works on │  │ Venmo &  │  │ Auto     │               │
│     │ any phone│  │ CashApp  │  │ payouts  │               │
│     └──────────┘  └──────────┘  └──────────┘               │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│               Super Bowl LX • Feb 8, 2026                   │
│               Chiefs vs Eagles (or whoever)                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Section Specs

### Header (Above the Fold)

**Logo:** "SUNDAY SQUARES" — bold sans-serif, football icon or grid motif

**Headline:**
```
The easiest way to run
Super Bowl squares.
```

**Primary CTA:**
```
[ Create a Game ]
```
- Large button, high contrast
- Full width on mobile
- This is THE action

**Secondary CTA:**
```
Have a code? [ Join → ]
```
- Text link style, smaller
- Opens code input modal/page

### Value Props (Quick Hits)

Three simple icons with one-liners. No paragraphs.

| Icon | Text |
|------|------|
| 📱 | **Works on any phone** — No app download needed |
| 💸 | **Venmo & CashApp built in** — Collecting money is easy |
| 🎯 | **Auto payouts calculated** — Know who won instantly |

### Footer

- Simple countdown or date: "Super Bowl LX • Feb 8, 2026"
- Copyright: "© 2026 Sunday Squares"
- Optional: "Made by @DBtech45" (drives traffic to main brand)

---

## Visual Direction

### Vibe
- **Fun but not childish** — This is about money and sports
- **Clean, modern dark mode** — Matches the app
- **Football energy without being cheesy** — No clip art footballs

### Colors
```
--bg-dark:       #0F0F0F    /* Near-black background */
--bg-card:       #1A1A1A    /* Card backgrounds */
--accent-green:  #22C55E    /* Football field green, money, go */
--accent-amber:  #F59E0B    /* Secondary accent, energy */
--text-primary:  #FFFFFF
--text-muted:    #9CA3AF
```

**Primary accent: Green** — It's football. It's money. It's action.

### Typography
- **Headline:** Inter Bold or similar (free, modern)
- **Body:** Inter Regular
- **Monospace for numbers/codes** (game codes should feel "official")

### Optional Textures
- Subtle yard line pattern in background (very low opacity)
- Grid pattern that hints at the squares grid
- Nothing busy — let the CTA breathe

---

## Mobile First

This page should look great on a phone shared in a group text. That's the primary use case.

```
┌─────────────────┐
│  SUNDAY SQUARES │
│                 │
│  The easiest    │
│  way to run     │
│  Super Bowl     │
│  squares.       │
│                 │
│ ┌─────────────┐ │
│ │ Create Game │ │
│ └─────────────┘ │
│                 │
│ Have a code?    │
│ [ Join → ]      │
│                 │
│  📱  💸  🎯    │
│                 │
│  Feb 8, 2026    │
└─────────────────┘
```

---

## Implementation Notes for Anders

### Tech
- Static HTML/CSS or simple React page
- Deploy to Vercel
- Domain: sundaysquares.com or similar (check availability)
- Fallback: squares.dbtech45.com

### "Create a Game" Flow
- Button links directly into the app's create flow
- Could be: `/create` or deep link if mobile

### "Join" Flow
- Modal or page with code input
- Links to: `/join/[CODE]`

### SEO
- Title: "Sunday Squares — Free Super Bowl Squares Online"
- Meta: "Create and manage Super Bowl squares with your friends. Venmo & CashApp payments. Free."

### Speed
This page should load in <1 second. No heavy assets.

---

## Launch Checklist

- [ ] Domain secured
- [ ] Landing page deployed
- [ ] App deployed (same domain or linked)
- [ ] Test create → join → play flow
- [ ] Share to X, family group chats, friends
- [ ] Watch for issues, iterate

---

## Post-Super Bowl

This page works for ANY football game:
- "Sunday Squares — Football squares made easy"
- Keep it live, drive traffic all season
- Eventually: add NFL playoff brackets, weekly squares, etc.

---

## Timeline

| Day | Task |
|-----|------|
| Day 1 (Feb 1) | Build landing page |
| Day 2 (Feb 2) | Deploy + test |
| Day 3-4 | Share with friends/family for first games |
| Day 5-8 | Monitor + iterate |
| Feb 8 | 🏈 GAME DAY |

---

Paula ✦

**One page. One action. Ship it.**
