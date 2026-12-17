# YESH.DEV — Engineering & Design Case Study

Comprehensive architectural documentation, runtime pseudocode, iteration prompts, and visual captures for **YESH.DEV** (`main`), an independent solo full-stack engineering portfolio built with **React 19**, **TypeScript**, **Vite 8**, **Tailwind CSS v4**, **Motion (`motion/react`)**, and **Lenis**.

---

## Folder Structure

```text
yesh-dev-case-study/
├── README.md                              # Overview, architecture & screenshot index
├── architecture.svg -> assets/            # System layer & bundle split diagram
├── pseudocode.md                          # Core state machines, 3D orbital math & flip logic
├── prompts.md                             # Chronological prompt log & product directives
├── how-we-made-it.md                      # Engineering deep dive & performance metrics
├── assets/
│   └── architecture.svg                   # Obsidian / Crimson / Gold architectural blueprint
└── screenshots/
    ├── 00-full-page-desktop.png           # Full-length stitched desktop capture (1440px)
    ├── 01-hero-desktop.png                # Navbar, 'Y' emblem, Hero cutout & VelocityMarquee
    ├── 02-about-bento-desktop.png         # 01 · About Me 12-column Liquid Glass Bento Grid
    ├── 03-engineering-universe-orbit.png  # 01B · 3-Ring 3D Orbital Engine (16 Frameless SVGs)
    ├── 04-2026-laser-timeline.png         # 01C · Higgsfield 2026 Laser Dial & DEC 2026 Switcher
    ├── 05-2026-timeline-card-flip.png     # 01C · Active 3D Hover Flip (Back Face Dossier)
    ├── 06-works-amphitheatre-desktop.png  # 02 · 2-Tier 3D Projects Amphitheatre Wall (01-08)
    ├── 07-project-lightbox-terracotta.png # ProjectLightbox modal inspection (Terracotta Atelier)
    ├── 08-services-bento-desktop.png      # 03 · 7-Card Services Bento + GPU clip-path accordion
    ├── 09-contact-footer-desktop.png      # Contact enquiry sheet & Footer emblem lockup
    ├── 10-hero-mobile.png                 # Mobile viewport (390×844) Hero fold
    ├── 11-timeline-snap-mobile.png        # Mobile One UI snap-x Timeline carousel
    └── 12-works-snap-mobile.png           # Mobile One UI snap-x Works carousel & thumb bar
```

---

## System Architecture

![YESH.DEV Production Architecture](./assets/architecture.svg)

---

## Visual Walkthrough

| Capture | Scope | Key Highlights |
|---|---|---|
| [01-hero-desktop.png](./screenshots/01-hero-desktop.png) | Hero & Floating Navbar | Alpha transparent `'Y'` logo (`516×461`), `63.4 kB` cutout WebP, cursor tilt, `#01`–`#04` strip |
| [02-about-bento-desktop.png](./screenshots/02-about-bento-desktop.png) | `01 · About Me` Bento | Animated `08`, `100%`, `< 600ms` metric tiles, cutout portrait tile, `CraftPillarStrip` |
| [03-engineering-universe-orbit.png](./screenshots/03-engineering-universe-orbit.png) | `01B · Engineering Universe` | Counter-rotating 3-layer `preserve-3d` tracks, comet trails, Obsidian Core, 16 SVG logos |
| [04-2026-laser-timeline.png](./screenshots/04-2026-laser-timeline.png) | `01C · Ship Log` (`2026`) | Vertical editorial title, 36-tick dial, scroll-linked laser needle, `DEC 2026` tab switcher |
| [05-2026-timeline-card-flip.png](./screenshots/05-2026-timeline-card-flip.png) | 3D Card Hover Flip | `rotateY(180deg)` spring flip revealing role, highlights, stack pills, Live Site & Enquire |
| [06-works-amphitheatre-desktop.png](./screenshots/06-works-amphitheatre-desktop.png) | `02 · Selected Shipped Works` | 2-tier 3D Amphitheatre around crimson/gold rim-lit silhouette, `layoutId` category tabs |
| [07-project-lightbox-terracotta.png](./screenshots/07-project-lightbox-terracotta.png) | Project Lightbox Modal | Lazy-loaded `ProjectLightbox` with live preview, stack tags, and direct Enquire routing |
| [08-services-bento-desktop.png](./screenshots/08-services-bento-desktop.png) | `03 · Services` Bento | Zero fixed pricing Bento matrix with GPU `clipPath` + `opacity` scope drawers |
| [09-contact-footer-desktop.png](./screenshots/09-contact-footer-desktop.png) | Contact & Obsidian Footer | WhatsApp/Mailto brief generator, instant copy toast, Footer `'Y'` emblem |
| [10-hero-mobile.png](./screenshots/10-hero-mobile.png) | Mobile Hero (`390×844`) | Responsive typography fold with transparent navbar emblem and quick CTA |
| [11-timeline-snap-mobile.png](./screenshots/11-timeline-snap-mobile.png) | Mobile Timeline Carousel | Samsung One UI horizontal `snap-x` carousel + lower thumb-zone switcher |
| [12-works-snap-mobile.png](./screenshots/12-works-snap-mobile.png) | Mobile Works Carousel | Horizontal `snap-center` cards + `min-h-[40px]` bottom-thumb Live Site & Enquire pills |

---

## Companion Docs
- **[Architectural & Motion Pseudocode](./pseudocode.md)** — Exact state machines, 3D orbital billboard math, Quadratic Bezier laser needle equations, and `clipPath` reveal definitions.
- **[How We Made YESH.DEV](./how-we-made-it.md)** — Engineering decisions, alpha-channel monogram extraction, `preserve-3d` pitfall fixes, and WebP bundle optimization metrics.
- **[Prompt Evolution Log](./prompts.md)** — Chronological prompt milestones from Royal Cafe & Terracotta Atelier additions through 3D motion & Apple/One UI polish.
