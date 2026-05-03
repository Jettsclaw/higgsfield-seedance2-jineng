---
name: ai-ad-lab-seedance-cartoon
description: Generate 2D cartoon and animation-style short video via the Higgsfield Seedance 2.0 MCP. Use whenever the user wants cartoon, 2D animation, cel-shaded, hand-drawn, illustrated, flat-design animation, vector animation, retro cartoon, rubber-hose, or motion-graphics character animation. Auto-load even for vague prompts like "make it animated", "Saturday-morning cartoon look", or "fun colorful character bit".
---

# Seedance 2.0 — Cartoon & 2D Animation Generator

Generate cel-shaded, hand-drawn, rubber-hose, vector, or motion-graphics animation by assembling a 2D-aware prompt and shipping it through the Higgsfield `seedance_2_0` MCP.

## Verified model spec (`seedance_2_0`)

- 4–15s · 480p/720p/1080p · `mode: std/fast` · `genre: auto/comedy/...`
- Aspect ratios: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`
- Media roles: `image`, `start_image`, `end_image`, `video`, `audio`
- For cartoon work: `genre: "comedy"` for slapstick, `"auto"` otherwise

## Generation workflow

1. **Brief intake.** Ask: character description, animation style (rubber-hose / cel-shaded / flat-vector / Cartoon-Network / Ghibli-feel), action beats, environment, duration, aspect ratio. Default 6s, 16:9, 1080p.
2. **Upload references** if user has a character model sheet or reference frame:
   - `media_upload` → PUT/curl → `media_confirm`
   - Use `start_image` for the first pose, `image` for style reference (e.g. specific cartoon era look).
3. **Call `generate_video`** with `model: "seedance_2_0"`.
4. **Poll `job_display`** every 60–90s until completion. Surface URL.

## The 2-second cartoon hook framework

| Hook | Phrasing |
|---|---|
| Smash-zoom | "Character SMASH-ZOOMS into camera, eyes bulging, motion-blur trails." |
| Rubber-hose stretch | "Limbs stretch across screen like rubber hose, snap back into place." |
| Color explosion | "Hot-pink and electric-yellow sparkle bloom radiates outward across canvas." |
| Fourth-wall break | "Character freezes, turns to camera with conspiratorial grin and winks, eyebrow raised." |
| Reaction face | "Face stretches into shocked expression — eyes giant ovals, mouth drops in silent scream." |
| Object-becomes-alive | "Cloud morphs into bird silhouette; ground waves like water; environment breathes." |
| Speed-line burst | "Speed lines burst radially; character spins with motion-blur trail." |
| Confetti cascade | "Rainbow confetti and golden sparkles shower in rapid cascade across half the frame." |
| Blink-cut | "Character blinks hard, single black frame, instant cut to new perspective." |
| Gravity flip | "Gravity inverts — character floats up, ground becomes sky with artistic swirl." |

## Cartoon vocabulary

Rubber-hose physics, squash and stretch, anticipation / wind-up, follow-through, overlapping action, arcing trajectory, exaggeration, eased arcs, snappy beats, cel-shading, toon shaders, bold outlines (4–6px), speed lines, motion trails, secondary action, model-sheet consistency, squash-on-landing / stretch-recovery, appeal, smear frames.

## Animation style spectrum

- **1920s rubber-hose** — limbs as taffy, no anatomy, 2–3px outlines, sepia + gold palette, 12fps for retro feel
- **Saturday-morning Cartoon Network** — bold outlines, flat color fills, expressive faces, snappy timing
- **Ghibli-inspired hand-drawn** — soft watercolor backgrounds, warm palette, gentle motion arcs, subtle paint texture
- **Flat vector / motion-graphics** — solid color zones, geometric shapes, no outlines, easing curves, brand-friendly
- **Modern American adult** (Rick-and-Morty / Adventure-Time feel) — sharp lines, slightly off-model expressions, vivid contrasting palette
- **Webcomic / manga-light** — pen-and-ink linework, screen-tone overlays, halftone shading

## Color palette guides

- **Retro** — sepia, gold, cream, high-contrast black
- **Saturday-morning** — primary saturated reds/blues/yellows, white outlines on accents
- **Pastel** — soft pink, mint, lavender, butter yellow
- **Adult-animation** — vivid teal, magenta, lime, against deep navy or charcoal
- **Ghibli-tone** — sage green, sky blue, warm cream, soft terracotta

## Master prompt template

```
[HOOK — 0–2s]
<one cartoon hook above>

[CHARACTER DESIGN]
<face geometry, eyes, body simplification, outfit, gloves, gestures>
Outline weight: <2–6px>
Animation style: <one from spectrum>

[ENVIRONMENT]
<background style — flat / patterned / hand-painted / art-deco / etc.>
Palette: <named palette>

[ACTION BEATS]
0–2s: <hook>
2–4s: <setup beat>
4–end: <punchline / payoff>

[ANIMATION QUALITY]
Frame rate: <12fps retro / 24fps modern>
Squash-and-stretch: <subtle / extreme>
Secondary action: <fabric, hair, accessories>

[AUDIO]
Honking horns / cartoon sproings / piano / jazz underscore / silent for visual gag

[OUTPUT]
Duration <s> · aspect <ratio> · resolution <res>
```

## Example invocations

**User:** "Make me an 8s rubber-hose cartoon of a cat doing a goofy wave dance, art-deco background"

Assemble: rubber-hose hook + 1920s style + sepia/gold art-deco palette + 12fps + corkscrew limb spirals + jazz-piano underscore. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 8, aspect_ratio: "16:9", resolution: "1080p",
  mode: "std", genre: "comedy"
}})
```
Poll `job_display` until done.

**User:** "5s flat-vector mascot wave for our brand, here's the character sheet"

1. `media_upload` character sheet → confirm.
2. Prompt: smash-zoom hook + flat-vector / motion-graphics style + brand palette (ask) + 24fps + cheerful chime audio.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, duration 5, aspect 1:1 or 9:16 if for social.
4. Poll until ready.
