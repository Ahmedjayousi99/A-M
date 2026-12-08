# A&M Service: Landing Page Plan

Status: **planning only**. Nothing is built yet.

This document covers the page structure, the motion ideas, the tools and assets we need,
what is still missing, and the branches we will use. Read it, change it, and once the open
questions are answered we start building on separate branches.

---

## 1. What we take from the references

### Reference A: the Verane "Invest in Skyline" brief (motion site)

We do **not** copy it. These are the techniques worth keeping:

| Technique | Keep? | Why |
|---|---|---|
| One sticky "stage" (`position: sticky`, 100vh) driven by scroll progress | **Yes** | It is the backbone of every scroll story. |
| Photo "plate" plus a short seamless video loop placed on top (water and lights move, the rest stays still) | **Yes** | Cheap, subtle motion that feels alive. Not a heavy autoplay video. |
| Depth layering: a huge headline behind the main object, with a masked copy of the object in front | **Yes** | This is the signature move. For A&M: the headline sits *behind* the excavator arm. |
| Intro clock (a reveal on load) and a scroll clock (scrubbed by scroll) | **Yes** | Use GSAP timelines instead of hand-written bezier and Newton code. |
| Scaling system: a `--s` UI scale with minimum font sizes (no text under 11 px) | **Yes** | This is what keeps it sharp from 320 px phones to 2560 px screens. |
| Separate portrait/phone layout (H > 1.15·W) | **Yes** | Phones get a real layout, not a squashed desktop one. |
| `prefers-reduced-motion` fallback | **Yes** | Accessibility, and good practice. |
| Chroma-key room plate and the pull-back through a window | No | Very specific to that story. Expensive for little gain here. |
| Easing curves fitted frame by frame to a reel | No | Overkill. Hand-tuned GSAP eases are enough. |
| Property cards | No | Replaced by service and project panels. |

### Reference B: the excavator screenshot

A dusk pipeline trench with an excavator. A thin horizontal line runs across the screen with
numbered nodes **01 Products · 02 Software · 03 Solutions · 04 Services**. The active item is
large, with a mono-font tagline and a small "Discover" button.

This becomes our **horizontal scroll section**: you scroll down, the section pins, and the
content moves sideways through the panels. The line works as a progress bar, and the active
node grows into the big title.

---

## 2. Proposed landing page structure

```
┌──────────────────────────────────────────────────────────────┐
│ NAV  A&M logo · Services · Projects · About · Contact · [Lang] [Get a quote] │
├──────────────────────────────────────────────────────────────┤
│ 1. HERO (sticky stage)                                        │
│    full-bleed dusk worksite plate + 5 s video loop            │
│    huge thin headline BEHIND the excavator arm (depth layer)  │
│    small tagline + CTA, intro reveal on load                  │
├──────────────────────────────────────────────────────────────┤
│ 2. WHAT WE DO: horizontal pinned scroll (Reference B)         │
│    ──•01────•02────•03────■04──────────────                   │
│    each panel: own photo, big title, mono tagline, Discover → │
├──────────────────────────────────────────────────────────────┤
│ 3. PROOF: key numbers (years, projects, km, crew) count up    │
│    + client / partner logos strip                             │
├──────────────────────────────────────────────────────────────┤
│ 4. SELECTED PROJECTS: drag / swipe gallery, before→after      │
├──────────────────────────────────────────────────────────────┤
│ 5. HOW WE WORK: 4 steps (enquiry → survey → execution → handover) │
├──────────────────────────────────────────────────────────────┤
│ 6. SAFETY & CERTIFICATIONS                                    │
├──────────────────────────────────────────────────────────────┤
│ 7. CTA + contact form                                         │
│ FOOTER                                                        │
└──────────────────────────────────────────────────────────────┘
```

Phones: the horizontal section becomes a native swipe carousel (scroll-snap), or stacked
panels. Pinned sideways scrolling feels bad on touch screens.

The landing page comes first. Inner pages (service detail, project detail, about, contact)
come later.

---

## 3. Motion plan (modern, not "AI slop")

**Motion we want:**
- **Hero intro (about 3 s):** the camera eases down onto the machine, the skyline/horizon rises a little and settles, the nav fades in, the headline rises from below behind the arm.
- **Hero exit on scroll:** the copy fades, with a slow push-in (scale 1 → 1.15) toward the next section.
- **Horizontal section:** pinned, scrubbed by scroll. The progress line fills, the active label grows (as in the screenshot), images move with a slight parallax inside their frames, and each title reveals with a clip-path mask.
- **Numbers:** count up once when they enter the view.
- **Micro-interactions:** buttons with an arrow slide, links with an underline draw, a custom cursor only on desktop (optional).
- **Smooth scrolling:** Lenis, which is light and works with GSAP ScrollTrigger.

**What makes a site look like "AI slop", which we avoid:**
- purple-blue gradient blobs, glassmorphism cards everywhere, emoji icons
- generic stock "handshake" photos, and AI images with melted details (hands, text, machinery)
- centred everything with no grid; every section looks the same
- too many fonts, or default Inter plus a random gradient
- motion on everything at once

**What we do instead:** a strict 12-column grid, one display font plus one mono font (like the
screenshot), a colour palette taken from the photos (dusk sky, safety yellow as the single
accent), large empty space, real or carefully generated photography, and motion used only at
key moments.

**Where to look for motion ideas:**
- Motion Sites (the source of the Verane brief)
- Awwwards: filter by "Scroll", "Horizontal layout", "Industrial"
- Godly
- GSAP showcase and ScrollTrigger demos (codepen.io/GreenSock)

---

## 4. Tech stack (recommendation)

| Need | Choice | Notes |
|---|---|---|
| Site framework | **Astro** | Static, fast, multi-page ready for later, ships zero JS by default. Plain HTML, CSS and JS is the alternative if we only ever need one page. |
| Animation | **GSAP + ScrollTrigger** | Free (including plugins). Handles pinning, horizontal scroll and scrubbed timelines. |
| Smooth scroll | **Lenis** | Small, pairs with ScrollTrigger. Off for reduced motion. |
| Styling | Plain CSS with custom properties (`--s` scale, tokens) | No Tailwind needed for a design this custom. |
| Fonts | Self-hosted WOFF2 | For example a thin grotesk for display plus a mono for labels (to be decided). |
| Images | AVIF/WebP via Astro `<Image>` | Responsive sizes. |
| Video | Short MP4/WebM loops, muted, `playsinline` | 3–6 s, under about 2 MB each. |
| Testing | Playwright screenshots at the viewport list from the Verane brief | 320×568 up to 2560×1080, plus a check for horizontal overflow. |
| Hosting | Vercel / Netlify / GitHub Pages | To be decided. All are free for a static site. |

---

## 5. Tools and skills

| Tool | Use it for | Needed? |
|---|---|---|
| **Higgsfield** (connected) | Hero plate (dusk worksite), a matching set of service images, a 5 s video loop of the hero (Kling), background removal to cut the excavator arm out for the depth layer, upscaling | **Yes**, unless A&M has real photos. Generation costs credits, so we estimate before generating. |
| **Canva** | Logo touch-ups, brand kit, social and OG images, quick moodboards | Optional. **Not connected yet**: it needs authorizing in claude.ai connector settings. |
| **Figma** (connected) | Wireframes and high-fidelity mockups before coding | Optional. Useful if you want to approve the visuals first. |
| Playwright (installed here) | Screenshots across the viewport list, visual checks | Yes, during the build |
| Skills: design critique, accessibility review, SEO check | Review passes after each section | Yes, later |

**Real photos beat AI photos.** If A&M has photos of its own machines, crews and finished jobs,
they are more trustworthy than generated images. AI then only fills gaps (skies, extending a
plate, the video loop).

---

## 6. Image and asset list

All images share one look: **dusk / blue hour**, low warm light, the same colour grade.

| # | Asset | Format | Notes |
|---|---|---|---|
| 1 | Hero plate: excavator at a trench or worksite, wide, empty sky in the upper third for the headline | 2048×1360+ still | The main object sits roughly in the centre. Keep the sky clean. |
| 2 | Hero foreground cutout (excavator arm/boom) | PNG with alpha, or an SVG mask | So the headline can sit behind it (depth trick) |
| 3 | Hero video loop | 1280×720+, 5 s, first frame = last frame | Only small motion: dust, lights, clouds. The machine stays still. |
| 4–7 | One image per service panel (4 to 6 panels) | 1920×1080+ | Same grade as the hero |
| 8+ | Project photos (before/after if possible) | Any size | Real photos preferred |
| – | Logo (SVG), brand colours | SVG | **Missing** |
| – | Client/partner logos, certificates | SVG/PNG | **Missing** |
| – | Favicon and OG share image | 1200×630 | Can be made in Canva or here |

---

## 7. What is missing (questions for you)

1. **What does A&M Service do exactly?** (excavation, pipelines, civil works, machinery rental, maintenance...?) What are the real sections instead of Products / Software / Solutions / Services?
2. **Languages:** English only, or also German / Arabic? Arabic means right-to-left layout, so we must plan for it now.
3. **Logo and brand colours:** do they exist?
4. **Real photos:** do we have photos of A&M's machines and projects?
5. **Main goal of the page:** get quote requests, phone calls, or show a portfolio?
6. **Contact details,** service area, key numbers (years, projects done).
7. **Hosting and domain:** where will it live?
8. **Workflow:** should each branch get a pull request into `main` for you to review?

---

## 8. Branch plan (one branch per change)

| Order | Branch | Content |
|---|---|---|
| 0 | `plan/landing-page` | This document |
| 1 | `proto/wireframes` | Low-fidelity clickable wireframe of the sections (grey boxes, motion sketched) |
| 2 | `feat/scaffold` | Astro project, GSAP, Lenis, folder structure, lint/format |
| 3 | `feat/design-tokens` | Fonts, colours, `--s` scale system, minimum text sizes, grid |
| 4 | `feat/nav` | Navigation, desktop and phone layouts |
| 5 | `assets/hero` | Generated or real hero plate, cutout, video loop |
| 6 | `feat/hero` | Hero stage, depth headline, intro and scroll timelines |
| 7 | `feat/horizontal-services` | Pinned horizontal section (Reference B) |
| 8 | `feat/proof-projects` | Numbers, logos, projects gallery |
| 9 | `feat/process-contact` | Steps, CTA, form, footer |
| 10 | `chore/responsive-audit` | Playwright screenshots across all viewports, fixes |
| 11 | `chore/perf-a11y-seo` | Lighthouse, reduced motion, alt texts, meta, OG |

Each branch starts from the latest `main` and is merged before the next one starts (unless
they are independent).
