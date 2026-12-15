# hf-skill

Personal creative direction, motion craft, pacing, and audio skills for building crisp, non-corporate product launch videos with [HyperFrames](https://hyperframes.heygen.com).

## Skills

| Skill | Description |
| --- | --- |
| [`launch-video-craft`](skills/launch-video-craft/SKILL.md) | Creative direction, sharp-bezier motion craft, pacing, scene-to-scene transitions, non-corporate music/SFX selection, and HyperFrames technical guardrails for product launch videos. |

## What `launch-video-craft` Covers

- **Story & Copy:** Reference-first storyboarding, tight narrative arcs, no website copy-paste, no code snippets, and showing product breadth cleanly.
- **Pacing & Rhythm:** Tight ~13–17s launch pacing with zero dead holds, continuous micro-motion, measured entrances, and beat-locked cuts.
- **Motion & Transitions:** Sharp bezier curves (`expo.out` / `power4.out`), masked kinetic typography (no generic opacity fade-ins), sequential diagram choreography, and physically connected scene-to-scene transitions.
- **Visual Design & 3D:** Cohesive grounds, brand-rich end cards, asymmetric editorial hero layouts, infinite edge-bleeding pill fields, fixed-width state changes, restrained accents, and clean 24fps 3D integration.
- **Music & SFX:** Genre/BPM-first catalog searches (no corporate stock keywords), `data-hidden=""` timeline auditioning, real studio SFX only, capped SFX repetition, and accelerating multi-lane ripple cascades.
- **HyperFrames Guardrails:** Avoiding heavy-overlay CSS warnings, negative `z-index` issues, and GSAP tween overlaps, plus post-render audio verification.

## Installation

### Using `skills` CLI

```bash
npx skills add Nitish-bot/hf-skill
```

### Manual (Antigravity / Global Skills)

Clone the repo and symlink the skill into your global skills directory so updates stay in sync:

```bash
git clone git@github.com:Nitish-bot/hf-skill.git ~/progmag/hf-skill
ln -s ~/progmag/hf-skill/skills/launch-video-craft ~/.gemini/config/skills/launch-video-craft
```

### Manual (Claude Code / Agents)

```bash
ln -s ~/progmag/hf-skill/skills/launch-video-craft ~/.agents/skills/launch-video-craft
```

## Usage

Load `launch-video-craft` alongside the `hyperframes` and `media-use` skills whenever storyboarding, animating, or scoring a launch video:

```text
Use /hyperframes and launch-video-craft to storyboard and build a launch video for <product>.
```

## License

MIT
