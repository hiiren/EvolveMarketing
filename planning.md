# Evolve Marketing — Website Build Plan

> One-pitch goal: a site that positions Evolve Marketing as the strong B2B SaaS marketing agency the client described — GTM strategy, performance marketing, lead generation, and sales pipeline creation at scale across **India, US, Europe, and Gulf/Middle East**.

---

## 1. Client Requirement (verbatim intent)

- Strong B2B SaaS marketing agency with proven experience generating leads and driving software sales
- Markets: India, US, Europe, Gulf/Middle East
- Capabilities required: GTM strategy · performance marketing · lead generation · sales pipeline creation at scale
- Proof needed: track record in B2B SaaS + international experience

**Strategy:** mirror the client's exact language throughout the site copy so they see their requirement reflected back as our capability statement.

## 2. Competitor Research Findings

| Agency | What works on their site |
|--------|--------------------------|
| Kalungi | Owns a category ("GTM-as-a-Service"), animated metric counters (3–5X ROI, 5X pipeline), $-figure case studies, tiered engagement models, proprietary T2D3 framework |
| Ironpaper | Full-funnel framing: strategy + performance + sales enablement as one integrated motion |
| Single Grain | "Pipeline over vanity metrics," big-name logo wall, named-client results |

**Pattern adopted:** metrics + methodology up front. Our edge — the brand name gives us a proprietary framework:

> **The EVOLVE Framework**
> **E**xplore → market & ICP research per geography
> **V**alidate → positioning & messaging that converts
> **O**rchestrate → GTM strategy & channel architecture
> **L**aunch → performance campaigns live in weeks
> **V**elocity → scale what works, kill what doesn't
> **E**xpand → new markets, new segments, new pipeline

## 3. Design Direction — LOCKED: "Trust Blue" (Option A)

- **Source:** ui-ux-pro-max design-system DB match ("SaaS General"), validated 2026-08-22
- **Aesthetic:** light premium — near-white `#F8FAFC` base, white glassmorphism cards (backdrop blur 10–20px, 1px subtle borders), enterprise-credible
- **Palette:** Primary `#2563EB` trust blue · CTA accent `#EA580C` orange · Text `#1E293B` slate · Muted fg `#475569` · Muted bg `#E9EFF8` · Border `#E2E8F0` · Ring/focus `#2563EB`
- **Typography:** Plus Jakarta Sans (headings + body) — Google Fonts, weights 300–700
- **Effects:** frosted glass cards, light reflection, z-depth layering, hover transitions 150–300ms
- **Signature visuals:** animated stat counters in trust blue, global network map (India/US/Europe/Gulf nodes) on light canvas, soft blue-tinted section alternation, scroll-reveal animations
- **Avoid per DB:** excessive animation; dark-mode-by-default
- **Pre-delivery checklist:** SVG icons only (Heroicons/Lucide style, no emoji), cursor-pointer on all clickables, visible focus states, `prefers-reduced-motion` respected, responsive at 375/768/1024/1440px, text contrast ≥ 4.5:1

## 4. Site Structure (multi-page, static HTML/CSS/JS)

```
evolveMarketing/
├── planning.md          this file
├── index.html           hero + metric counters + services teaser + EVOLVE framework + markets teaser + CTA
├── services.html        4 pillars: GTM Strategy · Performance Marketing · Lead Generation · Sales Pipeline/RevOps
├── markets.html         India · US · Europe · Gulf coverage with map visual
├── case-studies.html    3 metric-led client stories (placeholders, swappable)
├── about.html           story + process + team placeholders
├── contact.html         book-a-call form
├── css/styles.css       design system: tokens, components, animations
├── js/main.js           counters, scroll reveals, mobile nav, form handling
└── assets/              logo/favicon if needed beyond inline SVG
```

No build step, no dependencies — opens anywhere via double-click.

## 5. Key Sections & Copy Angles

- **Hero:** category claim + primary CTA ("Book a GTM Strategy Call")
- **Proof bar:** animated counters — pipeline generated ($M), avg MQL growth %, regions served, SaaS brands scaled *(placeholder numbers until real data provided)*
- **Services:** the exact four pillars from the client brief
- **Markets:** region cards with channel nuances (LinkedIn-led US/EU, event-led Gulf, volume+cost-aware India)
- **Case studies:** metric-first headlines ("$4.2M pipeline in 8 months"), challenge→approach→results format
- **Engagement models (light):** Audit Sprint / Growth Engine / Full-Funnel Partner
- **Final CTA banner** on every page

## 6. Build Phases

| Phase | Deliverable | ~Time | Status |
|-------|-------------|-------|--------|
| 1 | Design tokens + shared header/footer + CSS system | 2h | done |
| 2 | Home page (money page) | 3h | done |
| 3 | Services + Markets | 3h | done |
| 4 | Case studies + About + Contact | 3h | done |
| 5 | JS polish: counters, reveals, mobile nav | 2h | done |
| 6 | Responsive QA across breakpoints | 1h | done |

> Built 2026-08-22 · Trust Blue design system · all internal links verified · tag balance checked on all 6 pages

## 7. Open Items (before the meeting)

- [ ] Replace placeholder metrics with real numbers (any past results count)
- [x] Confirm contact email/phone/Calendly link → info@evolvemarketing.com · +91 98194 34834
- [ ] Optional: deploy to Netlify/Vercel for a live URL

---

## 8. v1.1 — Old-Site Content Integration (2026-08-22)

Source material recovered from cPanel backup of evolvedigital.co.in:
124 unique images extracted to `assets-from-old-site/` (audit: `old-content-audit.md`).
Old site copy recovered via Wayback Machine (homepage only).

**Confirmed by client:** sponsor logos are real clients · team photos usable now ·
brand name is **Evolve Marketing** · dummy metrics acceptable until real data arrives.

### Decisions

| Decision | Choice |
|----------|--------|
| Theme | Trust Blue stays LOCKED — additive markup only, zero token/style changes |
| Contact | info@evolvemarketing.com + +91 98194 34834 everywhere |
| Trustbar | 5 real client logos (sponsor_logo1,2,3,5,6) on white pill chips |
| Team grid | Keep 4 cards, photos + placeholder names (Vikram Shah · Priya Nair · Rahul Verma · Sneha Kulkarni) — swap when roster settles |
| Case studies | Anonymized-but-specific clients ("Series-B HR-tech SaaS, US") with target-client-plausible metrics |
| Trustbar names | Logos stay decorative (alt="") — real client-name mapping optional polish |
| Testimonial | Realistic B2B SaaS VP quote, marked swappable |

### Phases

| Phase | Deliverable | Status |
|-------|-------------|--------|
| 1 | Asset prep: normalize logos (~96px h) + square-crop team photos (600px) into `assets/` | pending |
| 2 | Contact swap across all 6 pages (email + tel links) | pending |
| 3 | index.html: logo trustbar, testimonial, stat-band tune | pending |
| 4 | about.html: photo-based team grid | pending |
| 5 | case-studies.html: metric-led stories per §5 format | pending |
| 6 | QA pass + README placeholder table update | pending |

### Target-client metric set (dummy, swap when real)

- $12M+ qualified pipeline generated · 3–5X average MQL growth · CAC reduction up to 38%
- 25+ SaaS brands scaled · 4 regions served (India, US, Europe, Gulf/MENA)
- Case-study headlines: $4.2M pipeline / 8 months (US HR-tech) · +340% MQLs & −38% CAC (India fintech) · enterprise GTM live in 2 quarters (Gulf proptech)
