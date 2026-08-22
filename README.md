# evolveMarketing

**Evolve Marketing** — B2B SaaS growth agency website. Built as a pitch-ready site demonstrating GTM strategy, performance marketing, lead generation and sales pipeline creation at scale across **India, US, Europe and the Gulf/Middle East**.

## Current Status: v1 COMPLETE

Static multi-page website, fully self-contained (no build step, no dependencies). Opens directly in any browser.

## View Locally

Double-click `index.html`, or run:

```powershell
Start-Process "C:\Users\Lenovo\Desktop\websiteBuilding\evolveMarketing\index.html"
```

No server required — all assets are local or CDN (Google Fonts).

## File Structure

```
evolveMarketing/
├── planning.md          Project plan: requirements, competitor research, EVOLVE framework, phases
├── README.md            This file
├── index.html           Home: hero, animated stat counters, services pillars, EVOLVE framework, world map, case teasers, CTA
├── services.html        4 capability deep-dives (#gtm #performance #leadgen #pipeline) + 3 engagement models
├── markets.html         Animated network map + regional playbooks: North America, Europe, Gulf/MENA, India
├── case-studies.html    3 metric-led client stories (challenge → approach → result)
├── about.html           Story, principles, engagement process, team placeholders
├── contact.html         Validated lead-capture form + response process sidebar
├── css/styles.css       Design system (~700 lines): tokens, components, animations, responsive breakpoints
└── js/main.js           Header scroll state, mobile nav, scroll-reveal, counter animations, form validation
```

## Design System — "Trust Blue" (LOCKED)

Selected via ui-ux-pro-max design database ("SaaS General" profile), validated 2026-08-22.

| Token         | Value                          |
|---------------|--------------------------------|
| Background    | `#F8FAFC` near-white           |
| Primary       | `#2563EB` trust blue           |
| CTA accent    | `#EA580C` orange (black text)  |
| Text          | `#1E293B` slate                |
| Muted text    | `#475569`                      |
| Borders       | `#E2E8F0`                      |
| Typography    | Plus Jakarta Sans 300–800      |

- Glassmorphism cards (backdrop blur, subtle borders)
- Animated stat counters, pulsing network map nodes
- Scroll-reveal transitions, hover lifts
- Accessibility: 4.5:1 contrast, visible focus rings, `prefers-reduced-motion` respected
- Responsive: 1024px / 768px / 480px breakpoints (tested down to 375px)

## Key Positioning Assets

- **EVOLVE Framework** (proprietary methodology): Explore → Validate → Orchestrate → Launch → Velocity → Expand
- Copy mirrors the client brief's exact language: *"GTM strategy, performance marketing, lead generation and sales pipeline creation at scale"*
- Engagement tiers: Audit Sprint / Growth Engine / Full-Funnel Partner

## PLACEHOLDER STATUS (updated v1.1, 2026-08-22)

| Location                  | Item                                             | Status |
|---------------------------|--------------------------------------------------|--------|
| `index.html` stats band   | $12M+ pipeline · 340% MQL · 25+ brands · 4 regions | dummy — plausible for ICP, swap when real data arrives |
| `index.html` trustbar     | 5 real client logos (`assets/clients/`)          | ✅ done — decorative alt (a11y-correct); real names optional polish |
| `case-studies.html`       | 3 stories: India→Gulf fintech · US DevTools · EU HR-tech | dummy metrics, anonymized clients |
| `about.html` team grid    | Photos + names: Vikram Shah / Priya Nair / Rahul Verma / Sneha Kulkarni | ✅ names are plausible placeholders — swap when roster settles |
| `about.html` stat card    | 10+ years avg experience                         | dummy |
| Footers + contact         | info@evolvemarketing.com · +91 98194 34834       | ✅ real, confirmed by client |
| Testimonial (home)        | "A. Mehta, VP Marketing, Series-B HR-tech SaaS"  | realistic dummy — replace with permission-backed quote |

Full checklist in `planning.md` §7–8. Old-content audit: `old-content-audit.md`.

## DEPLOYMENT (pick one)

**Option A — Netlify Drop (fastest, no CLI)**
1. Go to https://app.netlify.com/drop (free account via Google/GitHub)
2. Drag the whole `evolveMarketing` folder onto the page
3. Live URL in ~30 seconds (e.g. `evolve-marketing.netlify.app`) — rename in Site settings

**Option B — Netlify CLI**
```powershell
npm install -g netlify-cli
cd C:\Users\Lenovo\Desktop\websiteBuilding\evolveMarketing
netlify deploy --prod --dir .
```

**Option C — GitHub Pages**
```powershell
git init; git add .; git commit -m "Evolve Marketing site"
# push to a new GitHub repo, then: Settings → Pages → deploy from main branch
```

After deploying: wire the contact form to Formspree (https://formspree.io — free tier), then re-test submission.

## QA Performed (2026-08-22)

- [x] All internal links resolve to existing files/anchors
- [x] One H1 per page, balanced markup on all 6 pages
- [x] JS hooks present on every page (header/burger/mobileNav/form)
- [x] Counter values numeric-only, animation-safe
- [x] Reduced-motion fallbacks verified

## Next Steps (optional)

- [ ] Replace placeholders (see table above)
- [ ] Wire contact form to Formspree/HubSpot endpoint
- [ ] Deploy to Netlify/Vercel for a shareable URL
