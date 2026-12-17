# How We Made YESH.DEV — Engineering Case Study

A grounded technical breakdown of how **YESH.DEV** (`main`) was architected, visually refined, and performance-hardened.

---

## 1. Visual Language & Discipline
We locked four calibrated surfaces across the entire portfolio to maintain editorial legibility and zero visual clutter:
- **Deep Obsidian (`#09090B`)** — AMOLED dark canvas for the Hero stage, Navbar pill, Engineering Universe (`01B`), Ship Log (`01C`), Amphitheatre (`02`), and Footer.
- **Smoked Glass (`#121216`)** — Card containers (`Hero`, `About` Bento, `Services` Bento, `Timeline` flip cards, `Works` cards) paired with crisp `1px` hairlines (`border-white/[0.08]`) and squircle radii (`rounded-[20px] sm:rounded-[24px]`).
- **Warm Linen (`#F7F3EE` / `#F3EDE4`)** — High-contrast editorial curtains for long-form reading sections (`01 · About Me`, `03 · Services`, and `Contact`), contrasting the dark 3D stages via rounded top edges and hairline `ArchitecturalRule` dividers.
- **Velvet Crimson (`#881337` / `#C81D3B`) & Champagne Gold (`#D8B26E`)** — Action triggers, segmented `layoutId` active pills, scroll progress bar, and orbital/timeline arcs without neon glow bloat or heavy blurred shadows behind cutouts.

---

## 2. True Alpha Monogram Extraction & Cutout Craft
1. **Pixel-Accurate Transparent `'Y'` Logo (`public/brand/yesh-logo-transparent.png`)**
   - The original square asset (`public/yesh-logo.png`, `565×532`) had solid `(9, 9, 11)` obsidian fills inside the exterior corners and the three inner `'Y'` cutouts, while `public/icon.png` carried a squircle frame border.
   - Using flood-fill connected component analysis in Python (filtering connected dark backdrop + interior cutout shadows while preserving metallic silver, gold, and crimson ribbons) plus anti-aliased edge ramp and `#09090B` color decontamination, we produced `yesh-logo-transparent.png` (`516×461` RGBA) so the Navbar pill and obsidian Footer show zero rectangular edges or dark halos.
2. **Portrait Silhouette Rim Lighting (No Fog/Smoke Blobs)**
   - In [WorksSection.tsx](file:///k:/Yeshwanth/yesh.dev/src/components/WorksSection.tsx), the bottom-center director silhouette uses pure CSS `brightness(0) contrast(1.2)` paired with tight `1px` dual drop-shadows (`#C81D3B` & `#D8B26E`) over solid `#09090B` above a tilted `rotateX(76deg)` hairline orbital ring.

---

## 3. Solving Real CSS 3D Pitfalls

### Avoiding `preserve-3d` Flattening
- In Chromium and WebKit, setting `overflow: hidden`, `overflow-x: hidden`, or `opacity < 1` on any element in a `preserve-3d` ancestor chain forces the browser to flatten 3D depth (`transform-style: flat`).
- In **01B · The Engineering Universe** ([CinematicCommandSection.tsx](file:///k:/Yeshwanth/yesh.dev/src/components/CinematicCommandSection.tsx)), we separated the `overflow-hidden` viewport guard onto an outer wrapper *outside* `.orbit-stage` (`perspective: 1200px`) and kept the three tilted rings + center Core + spokes inside a clean `preserve-3d` subtree.
- In **01C · 2026 Timeline**, replacing `overflow-x-hidden` (which computes `overflow-y: auto` per the CSS spec and spawned an unintended inner vertical scrollbar) with dual-axis `overflow-hidden` on Beat 1 and unclipped container margins on Beat 2 removed every stray scrollbar and right-edge clip.
- For the 3D flip cards (`rotateY(0deg)` <-> `rotateY(180deg)`), opacity transitions live on the outer `motion.article`, while the inner `preserve-3d` flipper keeps full `opacity: 1` so `backface-visibility: hidden` never bleeds through.

### Touch vs. Mouse Flip Ergonomics (`onPointerEnter`)
- Hybrid touch laptops and tablets synthesize mouse hover events on tap, which normally traps `isFlipped` open on the second tap.
- Gating hover state updates on `event.pointerType === 'mouse'` lets mouse users hover-flip smoothly, touch users toggle front/back with single taps, and `DEC 2026` tab interactions (`Oasis Pizza` | `Royal Cafe` | `Terracotta Atelier`) pause auto-cycling and cross-fade screenshots cleanly without unexpectedly flipping out from under the cursor.

---

## 4. Apple + One UI Micro-Interactions
- **Apple Shared-Element Segmented Controls (`layoutId`):** Used across `Navbar.tsx` (`navbar-active-pill`), `WorksSection.tsx` (`works-filter-active-pill`), and the `DEC 2026` switcher (`dec-switcher-pill-desk` / `dec-switcher-pill-mob`).
- **Tactile Spring Press + Micro-Haptics (`src/utils/haptics.ts`):** Safe `navigator.vibrate?.(pattern)` paired with `whileTap={{ scale: 0.96 }}` (`stiffness: 450, damping: 28`).
- **Samsung One UI Mobile Ergonomics:** Below `768px`, timeline and works cards shift to horizontal `overflow-x-auto snap-x snap-mandatory scroll-smooth no-scrollbar` carousels (`snap-center`), while mobile tabs and `Live Site ↗` / `Enquire →` actions move into the lower half with `min-h-[40px]` thumb targets.
- **GPU Specular Sheen (`.specular-sheen`):** A skewed translucent diagonal band animated strictly via `translate3d` and `opacity` on hover, avoiding expensive `box-shadow` repaints.

---

## 5. Performance & Media Engineering

| Optimization | Before | After |
|---|---|---|
| Main JS Entry Chunk (`vite build`) | `536.93 kB` (`157.28 kB` gzip) | **`422.58 kB`** (`133.22 kB` gzip) + 8 lazy chunks |
| Hero Portrait Cutout | `768.23 kB` PNG | **`63.35 kB` alpha WebP** (`-91.7%`) |
| Project Screenshots (`01`–`08`) | Eager PNGs (`3.5+ MB` total) | **Lazy 1280×800 WebPs** (`52–102 kB` each) |
| Brand Logo Badges | Up to `511 kB` (`1024px`) | **256px WebPs** (`3.6–20.7 kB` each) |
| Smooth Scroll RAF | `autoRaf: true` | Single manual `requestAnimationFrame` + `lenis.destroy()` |
| Accordion Reveal | Layout `height: 0 -> 'auto'` | GPU `clipPath` + `opacity` + `translateY` |
| Lower-Fold Painting | Full eager DOM paint | `content-visibility: auto` (`.section-defer-paint`) |

All changes remain covered by `npm run lint` (`tsc --noEmit`, 0 errors) and 22 automated unit tests (`npx tsx --test src/utils/*.test.ts`).
