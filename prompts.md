# Prompt Evolution & Design Directives — YESH.DEV

A chronological log of the product prompts and engineering iterations that shaped **YESH.DEV** (`main`).

---

## Phase 1 — Royal Cafe Showcase & Official Web Icons
- **Objective:** Add Project `07` (**Royal Cafe**, `https://royal-cafe-pi.vercel.app/`) under `HOSPITALITY • CAFE WEB EXPERIENCE` alongside *Oasis Pizza* and *Parambariyam Cashews*, inspect the live site for brand SVG & web preview capture, and configure the 3-ribbon `'Y'` monogram as `favicon.ico`, `favicon-32x32.png`, `icon.png`, `apple-touch-icon.png`, and `brand/og-image.png` while scoping typography cleanly.

---

## Phase 2 — Gen-Z Editorial Kinetic & Bento Upgrade + Balanced Gutters
- **Objective:** Introduce `#09090B` Deep Obsidian, `#121216` Smoked Glass, `#881337`/`#C81D3B` Velvet Crimson, and `#D8B26E` Champagne Gold across a balanced `max-w-[1380px]` layout (`50%` gutter tuning):
  - Live availability pill (`AVAILABLE FOR Q1/Q2 BUILDS · INDIA / REMOTE`) and spring parallax Hero stage
  - Crisp `VelocityMarquee` craft ticker
  - **About** & **Services** asymmetric Apple Liquid Glass Bento grids with animated `LiveMetricCounter` tiles (`08 Shipped`, `100% Execution`, `< 600ms Speed`) and enlarged background-removed cutout card
  - Spring-press Contact enquiry pills and instant copy-to-clipboard toast

---

## Phase 3 — Terracotta Atelier (`08`), 3D Orbital Universe, 2026 Timeline & Amphitheatre
- **Objective:**
  - Inspect `https://terracottaatelier.vercel.app/` and add **Terracotta Atelier** (`08`) with live preview WebP & brand mark, updating dynamic project counts and schema to 8 shipped works.
  - Consolidate tech stacks into a dedicated frameless **01B · The Engineering Universe** stage on pure `#09090B`: strip out the portrait image and smoke blobs, build 3 tilted counter-rotating `preserve-3d` orbital ellipses with crimson/gold travelling comet streaks, a reactive center Obsidian **Core**, and 16 frameless official brand SVG icons (`Next.js`, `React`, `TypeScript`, `Tailwind CSS`, `Radix UI`, `Framer Motion`, `Node.js`, `Supabase`, `PostgreSQL`, `Prisma`, `Cashfree`, `Razorpay`, `Resend`, `Vercel`, `GitHub Actions`, `Git`) with pause-on-hover and compact viewport framing (`overflow-hidden`, `lg:h-[460px]`).
  - Architect **01C · A Journey Through 2026 (`01C · SHIP LOG`)**: vertical editorial headline (`A / JOURNEY / THROUGH / 2026`) cleared cleanly below `Navbar`, top-right minimalist clock/radar dial with 36 tick marks, scroll-linked white-to-crimson laser needle, parabolic Champagne Gold arc, 6 zero-clipped 3D hover-flip dossier cards (`rotateY(180deg)` with `scale(1.06)` and `z-50`), and an interactive Apple `layoutId` pill switcher (`Oasis Pizza` | `Royal Cafe` | `Terracotta Atelier`) inside `DEC 2026`.
  - Unify **02 · Selected Shipped Works** into a zero-smoke 2-tier 3D Amphitheatre wall around a crimson/gold rim-lit silhouette with `layoutId` filter tabs.

---

## Phase 4 — Apple Micro-Interactions, Transparent Logo, One UI Polish & Performance
- **Objective:**
  - Wire `src/utils/haptics.ts` (`triggerHaptic`) + Framer Motion `whileTap={{ scale: 0.96 }}` (`stiffness: 450, damping: 28`), `layoutId` segmented pills, `Lenis` single-rAF smooth scroll, and a fixed `2px` top scroll progress bar.
  - Extract a true alpha background-removed `'Y'` PNG (`public/brand/yesh-logo-transparent.png`) for `Navbar.tsx` and `Footer.tsx`.
  - Apply Samsung One UI ergonomics: squircle radii (`rounded-[20px] sm:rounded-[24px]`), `1px` AMOLED hairlines (`border-white/[0.08]`), diagonal GPU `.specular-sheen` sweeps, `< 768px` horizontal `snap-x snap-mandatory` carousels, and bottom-thumb `min-h-[40px]` controls.
  - Harden production speed: `<MotionConfig reducedMotion="user">`, `React.lazy` + `<Suspense>` code splitting (`536.93 kB` → `422.58 kB` entry + 8 chunks), `content-visibility: auto`, GPU `clip-path` Service accordion transitions, `loading="lazy"` on below-the-fold WebP previews, and WebP asset optimization (`~5.7 MB` → `~613 KB`), followed by merge and release to `main`.
