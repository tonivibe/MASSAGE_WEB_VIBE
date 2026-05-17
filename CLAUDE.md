# Massage Shop Website Project

## Project Goal
Build a website for **Relax Thai Massage 5** — a real massage shop near the user's home that has no website yet. Goal is to attract more foreign and Thai customers.

## Status
**In progress** — site scaffolded and running on localhost:5173. Needs real business details filled in.

---

## Business Details

- **Business name:** Relax Thai Massage 5 (นวดเพื่อสุขภาพ)
- **Google Maps:** https://maps.app.goo.gl/EVK6uR8nU3kJ3ETLA
- **Coordinates:** 13.7894079, 100.5485573
- **Address:** [TODO — add real address]
- **Phone:** [TODO — add real phone number]
- **Line ID:** [TODO — add Line ID if used for bookings]
- **Opening hours:** Mon–Sun 10:00–22:00 (placeholder — confirm real hours)

---

## User Prompts & Decisions (Session Log)

### Prompt 1 — Project start
> "Ok let's continue our first project! I love to go one massage shop near my home call 'Relax Thai Massage 5' and they don't have any website yet so I want to build website for them..."

**Answers given:**
- Business name → Relax Thai Massage 5
- Pages → Single Home page with: Services, Reviews, Pricing, About, Contact, Booking & Calendar
- Style → calm/spa, not too luxury, simple/clean, relaxing, Thai modern
- Colors → beige tone, earth tone (inspired by https://www.coranbangkok.com/)
- Booking → online booking form needed
- Extra → language toggle (TH/EN), day/night mode

### Prompt 2 — Add Google Map
> "add google map from this link https://www.google.com/maps/place/Relax+Thai+Massage+5..."

**Action:** Replaced map placeholder in Contact section with a real embedded Google Maps iframe using the shop's coordinates.

### Prompt 3 — Save prompts
> "save all my prompt in CLAUDE.md"

**Action:** Updated CLAUDE.md with full session log, decisions, and TODO list.

---

## Session 2 Prompts & Decisions

### Prompt 4 — Invoke UI/UX skill
> `/ui-ux-pro-max`

**Action:** Loaded the ui-ux-pro-max skill for design intelligence (50+ styles, color palettes, UX guidelines).

### Prompt 5 — Comprehensive redesign
> "Let's continue with our project, using the /ai-website-builder and /ui-ux-pro-max skills and public/images to improve the style, colors, fonts, and layout. This website is intended for: foreigners and Thais who want to experience various types of massage and spa treatments. Mood and tone: Thai modern, focused on creating a calm, relaxing, soothing, and seamless booking experience. The concept blends soft color palettes, elegant layouts, and generous spacing to reflect a sense of relaxation while keeping navigation simple and intuitive."

**Actions taken:**
- Replaced all structural emoji icons with inline SVG icons (lotus logo, about features, promo, booking, contact, footer, review stars)
- About section: empty placeholder box → real `interior-1.jpg` shop photo
- Service images: all broken references fixed, mapped to `interior-1.jpg` and `interior-4.jpg`
- New **FAQ accordion** section added between Reviews and Booking (5 bilingual Q&As, Alpine.js toggle, smooth CSS transition)
- Language toggle: flag emojis removed → clean "EN"/"TH" text badge
- Stats band: "5 ★" text → SVG star row
- Promo banner: emoji → SVG decorative icons
- Accessibility: `aria-label`, `aria-hidden`, `aria-expanded`, `role="status"`, `autocomplete` added throughout
- Section background rhythm maintained: Reviews(sand)→FAQ(cream)→Booking(sand)→Contact(cream)
- `index.html` grew from 889 → 1105 lines

**Design reference identified:** Lumora spa screenshots found in `/public/images/` — clean minimal wellness brand with warm earth tones, FAQ accordion, elegant serif typography.

### Prompt 6 — Compact context
> `/compact`

**Action:** Context compressed to save conversation window. Session summary saved.

### Prompt 7 — Save prompts
> "please save all my prompt"

**Action:** Updated CLAUDE.md with Session 2 full prompt log (this entry).

---

## Design Decisions

| Decision | Choice |
|---|---|
| Stack | Vite + Tailwind CSS v4 + Alpine.js |
| Font | Cormorant Garamond (headings) + Proza Libre (body) |
| Colors | Cream `#F5F0E8`, Sand `#E8DCC8`, Earth `#C4A882`, Bark `#8B6F47`, Soil `#5C4033` |
| Language | Thai/English toggle (Alpine.js `lang` state) |
| Dark mode | Toggle button in navbar (Alpine.js `darkMode` state) |
| Booking | On-page form (name, phone, date, time, service, duration, notes) |
| Reviews | 3 Thai + 3 English placeholder cards + link to Google Reviews |
| Map | Embedded Google Maps iframe (real coordinates) |

---

## Services (current placeholders — confirm with shop)

| Thai | English | Durations |
|---|---|---|
| นวดไทยแบบดั้งเดิม | Traditional Thai Massage | 60/90/120 min |
| นวดอโรมาเทอราพี | Aromatherapy Massage | 60/90/120 min |
| นวดฝ่าเท้า | Foot Reflexology | 60/90 min |
| นวดหน้า–ไหล่–คอ | Head, Neck & Shoulder | 60 min |
| นวดสมุนไพร (ลูกประคบ) | Herbal Compress | 90/120 min |
| แพคเกจคู่รัก | Couples Package | 90/120 min |

## Pricing (placeholder — confirm real prices with shop)

| Service | 60 min | 90 min | 120 min |
|---|---|---|---|
| Thai Massage | ฿300 | ฿450 | ฿600 |
| Aromatherapy | ฿400 | ฿600 | ฿800 |
| Foot Reflexology | ฿300 | ฿450 | — |
| Head/Neck/Shoulder | ฿300 | — | — |
| Herbal Compress | — | ฿550 | ฿700 |
| Couples Package | — | ฿1,100 | ฿1,400 |

---

## TODO — Still Needed

- [ ] Real address → update Contact section
- [ ] Real phone number → update Contact section + `tel:` link
- [ ] Line ID → update Contact section
- [ ] Confirm opening hours
- [ ] Confirm real services and prices
- [ ] Add real Google reviews (copy text from Google Maps)
- [ ] Add shop photos → drag into `/public/images/`, then update `<img>` src in Hero and About sections
- [ ] Connect booking form to real backend (email, Line, or Google Forms)
- [ ] Publish website online (Netlify, Vercel, or GitHub Pages)

---

## File Structure

```
testing_project/
├── index.html          ← Main website (single page)
├── package.json
├── vite.config.js
├── src/
│   └── main.css        ← Tailwind + custom color variables
├── public/
│   ├── favicon.ico
│   └── images/         ← Drop shop photos here
└── CLAUDE.md           ← This file
```

## Run Locally

```bash
cd /Users/tinytoni/Desktop/Claude_Projects/testing_project
npm run dev
# → open http://localhost:5173
```

---

## Session 3 Prompts & Decisions

### Prompt 8 — Install ugc-creator-briefs skill
> "install new skill: https://mcpmarket.com/tools/skills/ugc-creator-briefs"

**Action:** Attempted to fetch skill from mcpmarket.com — blocked by 429 rate limiting. Asked user to copy the SKILL.md content manually from the page.

### Prompt 9 — Install ugc-scriptwriter skill
> "install new skill: https://mcpmarket.com/tools/skills/ugc-scriptwriter"

**Action:** Same rate limit issue. Asked user to copy content from both skill pages.

### Prompt 10 — Confirm install both
> "Yes, please install them both"

**Action:** User agreed to paste the content manually for both skills.

### Prompt 11 — Paste ugc-scriptwriter content
> [Pasted full SKILL.md content for ugc-scriptwriter]

**Action:** Created `~/.claude/skills/ugc-scriptwriter/SKILL.md` — skill for drafting UGC-style voiceover scripts for TikTok/Reels/Shorts (hook → problem → proof → CTA framework).

### Prompt 12 — Paste ugc-creator-briefs content
> [Pasted full SKILL.md content for ugc-creator-briefs]

**Action:** Created `~/.claude/skills/ugc-creator-briefs/SKILL.md` — skill for generating full creator packages with product info, hook types, talking points, filming guidelines, and deliverable specs. Skill name: `ugc-brief`.

### Prompt 13 — Save prompts
> "save all my prompt from today please"

**Action:** Updated CLAUDE.md with Session 3 full prompt log (this entry).

---

## Installed Skills
| Skill | Invoke | Purpose |
|---|---|---|
| `ai-website-builder` | `/ai-website-builder` | Build & update Vite + Tailwind static sites |
| `ui-ux-pro-max` | `/ui-ux-pro-max` | Design intelligence (styles, palettes, UX rules) |
| `ugc-scriptwriter` | `/ugc-scriptwriter` | Draft UGC voiceover scripts for paid social ads |
| `ugc-creator-briefs` | `/ugc-brief` | Generate full creator briefs for UGC production |

---

## Installed Agents
- `data-engineer` — subagent for data pipelines/ETL

## Environment
- Claude Code: claude-sonnet-4-6
- Node.js: v25.9.0
- Project folder: `/Users/tinytoni/Desktop/Claude_Projects/testing_project`

---

## Session 4 Prompts & Decisions

### Prompt 14 — Context compact
> `/compact`

**Action:** Conversation context compressed to save context window.

### Prompt 15 — Save prompts
> "please save my prompt today too"

**Action:** Updated CLAUDE.md with Session 4 prompt log (this entry).

### Prompt 16 — Rename and publish
> "change the project name to MASSAGE_WEB_VIBE and publish to my github"

**Actions taken:**
- Updated `package.json` name field to `massage-web-vibe`
- Updated `vite.config.js` with `base: '/MASSAGE_WEB_VIBE/'` for GitHub Pages routing
- Created `.github/workflows/deploy.yml` — GitHub Actions workflow to auto-build and deploy to GitHub Pages on every push to main
- Initialized git repository, made initial commit
- Installed `gh` CLI via Homebrew
- Authenticated with GitHub and created public repo `MASSAGE_WEB_VIBE`
- Pushed code to GitHub; Pages deployment triggered automatically via Actions
