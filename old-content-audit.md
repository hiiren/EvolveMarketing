# Old Site Content Audit → New Website Reuse Plan

Sources analyzed:
- cPanel backup (`backup-11.13.2025_06-58-51_evolvedigitalco`) — images only; MySQL dump contained no page data
- Wayback Machine capture of evolvedigital.co.in homepage (17 Dec 2024) — only page ever archived

Reusable originals already extracted to **`assets-from-old-site/`** (124 unique, full-size, deduplicated).

---

## 1. WHAT YOU CAN PASTE INTO THE NEW SITE TODAY

### A. Real contact details (replaces README placeholders)
| Old site | Use in new site |
|---|---|
| +91 98194 34834 | Footer, contact.html, "Call Now" CTAs |
| info@evolvemarketing.com | Footer + contact form recipient |
| Mumbai, India base | About page + markets.html India section |

⚠️ Old address ("321, Mark and Spencers, Nike Avenue…") was theme dummy text — do NOT reuse.

### B. Client logo strip (fills home trustbar placeholder)
`assets-from-old-site/clients/sponsor_logo1–6.png`
→ Drop into index.html trustbar as "Our Valued Clients".
→ Verify these are real clients you still want to show before client meeting.

### C. Service descriptions (rewritten below for new positioning)
Old blurbs were decent starting copy — enhanced versions in §2.

### D. Imagery inventory
| Folder | Files | Candidate use |
|---|---|---|
| `team/` | team_image1–6.jpg | about.html team grid (replace initial-avatars) |
| `testimonials/` | testimonial1–5.jpg | case-studies / home testimonial |
| `case-studies/` | graph1.jpg, graph2.jpg, case-image.jpg | case-studies.html result visuals |
| `services/` | *_ser_banner/left/sep for Digital Marketing, Branding, SEO, Web, App, Software | services.html section headers |
| `sliders-banners/` | slider_image1–6.jpg, abt_banner1.jpg | hero/about banners |
| `logos/` | header_logo.png, footer_logo.png, logo_white.png | only if old logo is being kept |
| `icons/` | feature icons, FAQ icons | sparingly — new design uses its own icon style |

### E. Taglines worth keeping (with light polish)
- "Our work speaks for itself" → works as portfolio/case-study intro
- "Solutions for any type of business & budget" → pricing/engagement models intro

---

## 2. ENHANCED COPY (old → new positioning)

Old site sold generic IT services. New site = B2B SaaS growth agency.
Rewrites map old service proof onto the new 4 pillars (#gtm #performance #leadgen #pipeline):

**Hero (was: "Website Development That Fuels Results")**
> Growth marketing that fuels pipeline. Our clients' revenue speaks for itself.

**Digital Marketing** *(old: "Increase conversions, traffic…")*
> Full-funnel performance campaigns engineered around one metric: qualified pipeline. We design paid + organic programs that convert attention into revenue.

**SEO** *(old: "better keyword ranking on Google, Yahoo, Bing, AOL")*
> Search visibility that compounds. Technical SEO, content strategy, and authority building tuned to how your buyers actually search.

**Website / App / Software** *(old: three separate dev services)*
> Consolidate into one line on the new site: "Conversion-first web & product experiences" — the new agency sells growth, not development hours. Keep old pages as proof of past work only.

**Branding** *(old: "logo, corporate stationery…")*
> Brand systems that win enterprise trust — positioning, messaging, and visual identity built for long sales cycles.

**Trust line** *(old: "Your business, web presence and brand identity will be taken to the next level")*
> Outgrown. Replace with EVOLVE framework language already on the new site (Explore → Validate → Orchestrate → Launch → Velocity → Expand).

---

## 3. DISCARD (demo filler found on old site)

- ❌ Lorem-ipsum feature blocks ("Innovative Ideas / Best Price / Excellent Support")
- ❌ Insurance-theme testimonial ("Maria Marlin, Retired Govt Officer, ON, Canada" — leftover from Instive demo)
- ❌ Fake street address
- ❌ Instive insurance theme remnants anywhere they surface

---

## 4. HOW TO MAKE THE NEW SITE BETTER (using this material)

1. **Real proof beats fake metrics** — swap `$12M+ pipeline · 340% MQL` placeholders for real numbers from actual client work; until then label them honestly or soften ("multi-crore pipeline generated").
2. **Team grid upgrade** — team_image*.jpg beat initials-avatars; crop consistently (square, same background) before dropping in.
3. **Case studies from graphs** — graph1/graph2.jpg suggest you have real results decks; turn each into challenge → approach → result stories (the #1 thing B2B buyers check).
4. **Client trustbar** — sponsor logos give instant credibility; get written permission if logos are trademarked.
5. **Image quality pass** — most assets are 2019–2020 era; run key hero/team/testimonial images through an upscaler (e.g., Real-ESRGAN, Topaz) and re-export as WebP.
6. **Consolidate services** — don't carry all 6 old services forward; the new 4-pillar structure is stronger. Old dev work becomes "past projects" under portfolio.
7. **Localize Mumbai advantage** — markets.html India playbook can cite real Mumbai base + IST overlap coverage for US/EU clients.

---

## 5. OPEN QUESTIONS

1. Contact: is +91 98194 34834 / info@evolvemarketing.com still current?
2. Brand name: Evolve Digital vs Evolve Marketing — which one goes live? (README says evolvemarketing.co)
3. Are sponsor_logo1–6 real clients we can name publicly?
4. Are team_image*.jpg actual team members (and are the 6 people still current)?
5. Do real testimonials exist, or should we drop testimonials entirely until we have permission-backed quotes?
6. Which old service pages matter as portfolio proof (web/app/software), or skip past-work entirely?
