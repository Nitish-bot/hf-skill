---
name: launch-video-craft
description: >-
  Personal creative direction, motion craft, pacing, and audio guidelines for
  building crisp, non-corporate product launch videos in HyperFrames. Load
  alongside the hyperframes skill whenever storyboarding, animating, or
  scoring a launch video.
---

# Launch Video Craft

Distilled creative direction and technical guardrails for making tight, high-craft product launch videos in HyperFrames. Use this alongside `hyperframes` and `media-use`.

## 1. Story, Copy & Storyboarding

- **Reference first, storyboard second:** Always inspect real visual and copy references before proposing a storyboard or writing copy.
- **Every scene must advance a tight logical arc:** Hook → Problem → Product Reveal → Capability/Breadth → Payoff → Brand End Card. Never jump from a problem statement straight to a generic tagline.
- **No website copy-paste:** Never lift numbered feature lists or hero sections straight off a website onto slides. Translate the product's visual language into motion-native scenes.
- **No code in launch videos:** Keep launch films visual and legible at a glance — never show code blocks.
- **Show breadth, don't half-explain mechanics:** When showcasing a collection of options/routes/features, show the *collection* cleanly instead of poorly explaining one item's internals while showing others.
- **Lead with the real differentiator:** State *how* the product works or changes the game in plain, confident language (no clichés, no rebrand/history filler unless asked).

## 2. Pacing & Rhythm ("Fast Video, Elegant Motion")

- **Target ~13–17s for a product launch** (not a hard limit — let runtime flex when a scene needs breathing room, never pad to hit a round number).
- **Zero dead air:** Never animate in the first 0.5s and then hold a static screen for 3–5s. Leave just enough reading time (~0.5–1.0s max, lower is better) while continuous micro-motion (parallax drift, specular sheen sweep, subtle sway/float, 3D glide, slow aura rotation) keeps every frame alive.
- **Slow entrances where it counts, brisk overall cut:** Let key reveals (hero title, card deck opening, end-card status & URL) unfold with elegant, slightly measured motion (`0.55–0.78s`), while keeping total scene durations tight.
- **Beat-lock to the chosen track:** Once music is selected, align scene cuts, key entrances, and the final resolve onto the track's beat grid.

## 3. Motion & Transition Craft

- **Always use sharp bezier curves:** Use `expo.out` / `power4.out` for entrances and `power3.in` / `power4.in` for exits. Reserve `ease: "none"` strictly for continuous ambient drifts (marquee rows, slow camera/aura glides).
- **Ban generic opacity fade-ins:** Do not default to `opacity: 0, y: 30 → opacity: 1, y: 0` for text or UI. Use purposeful motion instead:
  - **Text:** Baseline-masked word slices (`overflow: hidden` + `yPercent: 115, skewY: 4 → 0`) or horizontal `clip-path: inset(0 100% 0 0) → inset(0 0% 0 0)` wipes.
  - **Cards & pills:** Enter from completely off-screen (e.g. `y: 780`) or expand from `scale: 0` — never visibly pop into existence mid-frame.
  - **Multi-part diagrams:** Choreograph sequentially (e.g., pill expands from `scale: 0` → connecting SVG line draws via CSS `strokeDashoffset` → child card unfolds from top hinge `scaleY: 0 → 1`). Never fade all parts in together.
  - **SVG line draws:** Animate CSS `strokeDashoffset` directly in GSAP, *not* `attr: { "stroke-dashoffset" }` (CSS rules override SVG presentation attributes).
- **No awkward mid-entrance pauses:** When a hero element launches and spawns siblings (e.g., a card fan), trigger the sibling fan straight out of the hero's launch momentum rather than landing, pausing, and fanning later.
- **Design transitions across consecutive scenes:** Never treat slides in isolation. Let each scene's exit physically set up the next scene's entrance:
  - Marquee rows parting vertically to clear the stage for the next layout.
  - Columns imploding inward toward the exact spot where a 3D object forms.
  - Zooming through a focal card into the same item as the next scene's epicenter.
  - Parting a settled grid to reveal the exact pixel-matched aura (`scale`, `rotation`, `opacity`) that the end card continues from frame 0.
- **Don't rush major handoffs:** Give hero reveal → next scene transitions ~`0.45–0.55s` of smooth glide so they never feel abruptly cut.

## 4. Visual Design & Composition

- **Stay committed to the ground:** Don't switch to a black/dark scene just because a website has a dark band. Keep the visual ground cohesive across the film.
- **Make the end card rich with brand color:** Never end on plain black text on plain white. Use brand aura/refraction, translucent oversized typography, and crisp foreground hierarchy.
- **Avoid boring stacked layouts:** For hero brand reveals, prefer asymmetric editorial splits (e.g., oversized visual left, refined typography right) over stacking visual + title + subtitle vertically in the center.
- **Infinite fields must bleed off-frame:** Pill streams and grids should extend well past both left and right edges (`> 1920px` wide) so they read as infinite, never a boxed 3×3 cluster.
- **Zero layout jump on state changes:** Keep pills and chips fixed-width when settling/activating — never inject extra text like `(Final)` that shifts neighboring elements.
- **Restrained, varied accents:** Avoid loud rainbow gradients or repeating the same static colored bar/underline across multiple slides. Match each accent to its scene's role (e.g., a subtle dashed Ink underline echoing brittle cards on a problem slide; an architectural `2px` hairline with a soft moving glint + frosted highlight behind one key word on a brand slide).
- **Balanced glass tints:** Keep pastel/brand tints on pills and cards subtle enough to stay refined, yet rich enough to read clearly — avoid both garish saturation and washed-out opacity.
- **Clean 3D & footage integration:**
  - Never leave a visible white/off-white box around 3D renders on a white canvas — use `mix-blend-mode: multiply` (with a slight `brightness`/`contrast` lift if the render floor is `#f6f6f6`).
  - Never ship choppy low-FPS 3D footage. When given a `.blend` file, rerender at native smooth **24fps** (clamping excessive metaball `render_resolution` if needed and disabling motion blur on changing-topology metaballs to avoid evaluation stalls).

## 5. Music & Sound Design

- **Zero corporate stock music:** When searching audio catalogs (e.g., HeyGen `media-use resolve`), **never** use corporate trigger words like `"tech"`, `"product launch"`, `"modern design"`, or `"showcase"`. Search by **real music genres and BPM** (e.g., `"uk garage 2-step"`, `"130 bpm breakbeat"`, `"punchy electronic bass"`, `"minimal house groove"`).
- **Auditioning multiple music options in the timeline:**
  - Load 3–4 genuinely distinct contenders (or BPM-matched siblings once a direction clicks) on separate audio tracks.
  - Mark alternate tracks with `data-hidden=""` — **never** the HTML `muted` attribute, which locks the clip as muted inside the HyperFrames desktop app so unmuting the track lane produces silence.
  - Once the user picks a winner, delete the unused tracks and add a clean `data-fade-out` (`~0.6s`) at the end.
- **Never synthesize raw sine-wave SFX in code:** Always source real studio-recorded SFX from the catalog or quality Foley libraries.
- **SFX restraint:**
  - Do not repeat any single SFX more than **2 times** across the video (cascades/ripples are the only exception).
  - Avoid repetitive mouse-click SFX and cheesy ascending "magic shimmer" chimes on the end card.
- **Accelerating ripple / cascade SFX:**
  - Use real recorded tactile pop/droplet sounds on a strictly accelerating geometric curve (shrinking gaps, e.g. `0.25s → 0.19s → 0.15s → ... → 0.036s`).
  - Include enough hits (`20+` pops) to feel like a true ripple, and keep the tail volume high enough (`≥ 0.22`) that the last rapid pops stay clearly audible over the music.
  - Stagger rapid overlapping clips across 4 alternating `data-track-index` lanes to avoid `duplicate_audio_track` warnings.

## 6. HyperFrames Technical Guardrails

- **Avoid heavy-overlay CSS on repeated elements:** Never put `radial-gradient`, `filter: blur`, or `clip-path` on 20+ repeated pills/cards in one composition (triggers HyperFrames' black-capture warning). Use `linear-gradient` on repeated pills instead.
- **No negative `z-index`:** Use `isolation: isolate` with `z-index: 0` / `z-index: 1` instead of `z-index: -1`.
- **Clean checks before render:** Ensure `hyperframes check --json` reports `0` errors and `0` warnings across `lint`, `runtime`, and `contrast` (and no overlapping GSAP tweens on the same property).
- **Verify rendered output:** Run `hyperframes audio <output.mp4> --json` after rendering to confirm clean loudness, `0` clipping, and `0` silence gaps, and always state that audio was placed and verified mathematically rather than heard.
