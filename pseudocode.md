# Architecture & Motion Pseudocode — YESH.DEV

This document distills the actual runtime logic implemented across `k:\Yeshwanth\yesh.dev` into readable engineering pseudocode.

---

## 1. Root App Shell, Lazy Chunk Boundaries & Single-rAF Smooth Scroll

```ts
// src/App.tsx
WRAPPER = <MotionConfig reducedMotion="user">

ON MOUNT:
  lenis = new Lenis({
    lerp: 0.085,
    smoothWheel: true,
    allowNestedScroll: true,
    autoRaf: false,            // disable internal rAF to avoid duplicate frame loops
    respectReducedMotion: true
  })

  function onAnimationFrame(timestamp):
    lenis.raf(timestamp)
    rafId = requestAnimationFrame(onAnimationFrame)

  rafId = requestAnimationFrame(onAnimationFrame)

  CLEANUP ON UNMOUNT:
    cancelAnimationFrame(rafId)
    lenis.destroy()

WHEN inspectedProject CHANGES:
  IF inspectedProject != null: lenis.stop()   // freeze background scroll while Lightbox open
  ELSE:                        lenis.start()

WHEN USER SCROLLS (passive scroll listener + rAF guard):
  probeY = window.scrollY + (window.innerHeight * 0.28)
  FOR each section in [home, about, projects, services, contact]:
    IF probeY >= section.offsetTop:
      activeTab = section.tab

NAVIGATE TO TAB(tab):
  navLockUntil = now + 1150ms
  targetY = (tab == 'home') ? 0 : section.top - navClearance(72px mobile / 84px desktop)
  lenis.scrollTo(targetY, { immediate: prefersReducedMotion })

CODE SPLITTING:
  EAGER ENTRY:   Navbar, HeroSection, MixedMediaPortraitStage, VelocityMarquee, LaunchIntroOverlay
  LAZY SUSPEND:  AboutSection, CinematicCommandSection, WorksSection, ServicesSection,
                 ContactSection, Footer, ProjectLightbox, BrandHandoffOverlay
  // Each lazy <section> fallback renders a matching-id placeholder so anchor jumps never fail mid-fetch.
```

---

## 2. Synchronized 3D `preserve-3d` Orbital Billboard Engine (`01B`)

```ts
// src/components/CinematicCommandSection.tsx + src/index.css
ORBIT_RINGS = [
  { id: 'inner', tilt: rotateX(63deg) rotateY(-11deg), period: 28s CW,  radius: 145px / 162px xl },
  { id: 'mid',   tilt: rotateX(65deg) rotateY( 13deg), period: 40s CCW, radius: 248px / 285px xl },
  { id: 'outer', tilt: rotateX(66deg) rotateY( -4deg), period: 54s CW,  radius: 355px / 415px xl },
]

// Exact inverse matrix cancellation keeps all 16 frameless SVG marks 100% upright
// while passing genuinely in front of (+Z) and behind (-Z) the center Obsidian Core:
STAGE (perspective: 1200px, rotateX/rotateY cursor tilt, transform-style: preserve-3d):
  CORE_NODE at translate3d(0, 0, 0)

  FOR each ring IN ORBIT_RINGS:
    PLANE (transform: R_x(tiltX) * R_y(tiltY), preserve-3d):
      SPINNER (anim: rotateZ(0 -> +/-360deg) over ring.period, .orbit-pausable):
        TRACK_SVG (hairline circle + 2 gradient comet arcs + bright leading spark circles)

        FOR each techNode AT angleDeg:
          SPOKE (transform: rotateZ(angleDeg) * translate3d(R, 0, 0) * rotateZ(-angleDeg)):
            COUNTER_SPINNER (anim: rotateZ(0 -> -/+360deg), IDENTICAL duration + .orbit-pausable):
              UNTILT (transform: R_y(-tiltY) * R_x(-tiltX)):
                BOB (translateY 0 -> -6px -> 0):
                  Frameless SVG icon + uppercase label

WHEN STAGE[data-paused="true"] (any node hovered):
  ALL .orbit-pausable animations set animation-play-state: paused simultaneously
  will-change resets to auto to free compositor GPU memory.
```

---

## 3. Higgsfield 2026 Laser Timeline + Pointer-Aware 3D Flip + `DEC 2026` Switcher (`01C`)

```ts
// Quadratic Bezier curve across viewBox(0..1400, 0..720)
evalArcPoint(t):
  inv = 1 - t
  x = inv^2 * P0.x + 2 * inv * t * P1.x + t^2 * P2.x
  y = inv^2 * P0.y + 2 * inv * t * P1.y + t^2 * P2.y

SCROLL MAPPING:
  { scrollYProgress } = useScroll({ target: timelineRef, offset: ['start 85%', 'end 35%'] })
  smoothArc = useSpring(scrollYProgress, { stiffness: 110, damping: 26 })
  (sparkX, sparkY) = evalArcPoint(smoothArc)
  activeMilestoneIdx = floor(smoothArc * 6 + 0.14)

SVG LASER & RADAR DIAL:
  Draws 36 radial ticks around RADAR_PIVOT(1245, 54)
  Draws sweeping white->crimson <line> from RADAR_PIVOT to live (sparkX, sparkY)
  Animates arc stroke pathLength = smoothArc

CARD INTERACTION & 3D FLIP:
  AUTO_CYCLE (every 4000ms):
    IF !reducedMotion AND !decPaused AND hoveredCard != 'dec' AND tappedCard != 'dec':
      decActiveIndex = (decActiveIndex + 1) % 3   // Oasis Pizza -> Royal Cafe -> Terracotta Atelier

  ON POINTER ENTER (mouse only — ignores touch to prevent iPad sticky-hover):
    IF item.isFinale:
      decPaused = true
      // Hovering tab bar keeps Front Face visible to switch previews smoothly;
      // Hovering Flip badge or preview flips DEC 2026 onto Back Face.
    ELSE:
      hoveredCard = item.id
      triggerHaptic(8)

  ON TAP / CLICK:
    playSoftClick()
    triggerHaptic(8)
    tappedCard = (tappedCard == item.id) ? null : item.id

  isFlipped = (hoveredCard == item.id) || (tappedCard == item.id)
  ARTICLE (perspective: 1200, zIndex: isFlipped ? 50 : baseZ, scale: isFlipped ? 1.06 : baseScale):
    FLIPPER (preserve-3d, rotateY: isFlipped ? 180 : 0, spring stiffness 260 damping 24):
      FRONT_FACE (backface-hidden, rotateY: 0deg, GPU .specular-sheen sweep on hover)
      BACK_FACE  (backface-hidden, rotateY: 180deg -> Role, Highlights, Stack Pills, Live Site, Enquire)
```

---

## 4. 2-Tier Curved 3D Amphitheatre Transform (`02 · WorksSection`)

```ts
// src/components/WorksSection.tsx
upperTier  = visibleProjects.slice(0, 4)
lowerLeft  = visibleProjects.slice(4, 4 + ceil(remaining / 2))
lowerRight = visibleProjects.slice(4 + ceil(remaining / 2))

getTierCardTransform(idx, tierCount, tier, isHovered):
  IF isHovered:
    RETURN { rotateY: 0deg, translateZ: 30px, translateY: -4px, scale: 1.02 }

  IF tier == 'upper':
    offset = idx - (tierCount - 1) / 2
    RETURN { rotateY: -offset * 7.5, translateZ: |offset| * 12, translateY: |offset| * 4, scale: 1 }

  IF tier == 'lower-left':
    fromCenter = tierCount - idx
    RETURN { rotateY: fromCenter * 8.5, translateZ: fromCenter * 12, translateY: (fromCenter - 1) * 6, scale: 1 }

  // tier == 'lower-right'
  fromCenter = idx + 1
  RETURN { rotateY: -fromCenter * 8.5, translateZ: fromCenter * 12, translateY: (fromCenter - 1) * 6, scale: 1 }
```

---

## 5. Tactile Haptics & GPU Services Accordion

```ts
// src/utils/haptics.ts
triggerHaptic(pattern = 8):
  IF SSR OR prefersReducedMotion: RETURN
  IF typeof navigator?.vibrate == 'function':
    TRY navigator.vibrate(pattern) CATCH { noop }

// src/components/ServicesSection.tsx (zero layout height animation)
EXPANDED PANEL:
  initial = { opacity: 0, y: -8, clipPath: 'inset(0 0 100% 0)' }
  animate = { opacity: 1, y:  0, clipPath: 'inset(0 0 0% 0)' }
  exit    = { opacity: 0, y: -6, clipPath: 'inset(0 0 100% 0)' }
  transition = { duration: 0.35, ease: [0.22, 1, 0.36, 1] }
```
