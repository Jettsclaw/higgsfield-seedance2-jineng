---
name: ai-ad-lab-seedance-comic-to-video
description: Animate comic panels, manga pages, webtoons, storyboards, and sequential art into video using Higgsfield Seedance 2.0. Use whenever the user wants to bring static panels to life, animate a manga page, convert a webtoon to motion, animate a storyboard, or add motion to a graphic novel layout. Auto-load on requests like "animate this drawing", "make this page move", "panel-to-video", or any sequential-art-to-motion ask.
---

# Seedance 2.0 — Comic / Manga / Webtoon Animator

Animate static sequential art (Western comics, manga, webtoons, graphic novels, storyboards) by uploading the panel images and assembling a panel-aware prompt for `seedance_2_0`.

## Verified model spec (`seedance_2_0`)

- 4–15s · 480p/720p/1080p
- Aspect ratios: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`
- Media roles: `image`, `start_image`, `end_image`, `video`, `audio` (this skill leans heavily on **multiple `image` references** plus `start_image` for the first panel)
- `genre: action / drama / epic` depending on tone

## Generation workflow

1. **Brief intake.** Ask: how many panels, reading order (Western LTR / manga RTL / webtoon vertical), duration target (4–15s), aspect ratio (16:9 cinematic, 9:16 vertical for webtoon), tone, dialogue/SFX handling. Get all panel images from the user.
2. **Upload every panel** as a reference:
   - `media_upload` (batch via `files[]` is preferred) → PUT/curl → `media_confirm`
   - First panel → `start_image` role
   - Final panel → `end_image` role (so the animation "lands" on it)
   - Intermediate panels → `image` role (style + content cues)
3. **Call `generate_video`** with the assembled multi-panel prompt and `medias` array containing all panels.
4. **Poll `job_display`** every 60–90s until done.

## The 2-second comic hook framework

| Hook | Phrasing |
|---|---|
| Panel-border crack/shatter | "The panel border literally cracks and shatters, revealing the animated scene within." |
| Speech-bubble pop | "A character's dialogue bubble explodes into visibility, pulling attention to the speaker." |
| Ink-splash transition | "An ink explosion erupts across the frame, obscuring the previous panel and revealing a new scene." |
| Page-turn reveal | "The current panel folds or curls like a page turning, revealing the next scene beneath." |
| Borders dissolve | "The rigid grid softens and dissolves; character motion breaks free from the static frame." |
| Character steps out of frame | "A character takes a gesture that moves them partially out of the original panel border into 3D space." |
| Speed-lines → motion blur | "Manga-style speed lines convert into 3D camera motion blur." |
| Spotlight focus | "A light effect (lens flare, spotlight, magical glow) moves across the panel and triggers animation where it lands." |
| Thought-bubble unfolds | "A thought / dream bubble expands to become the full scene." |
| Background comes alive | "Character stays static; environmental elements (fire, water, wind, machinery) animate." |

## Comic-specific vocabulary

Panel crack/shatter, speech-bubble animation, reading order (LTR / RTL / vertical), ink-splash transition, speed-lines→motion-blur conversion, panel borders dissolve, character depth extension, halftone / CMYK screening, manga speed lines, emphasis lines, ligne claire, webtoon vertical scroll, 4-koma timing, page-turn reveal, narrative-inference (causal logic between panels).

## Reading order and pacing

- **Western LTR** — left panel first, eyes pan right; camera move tracks left→right
- **Manga RTL** — right panel first, eyes pan left; camera move tracks right→left
- **Webtoon vertical** — panels stacked top→bottom; camera glides downward continuously
- **4-koma / strip** — comedic timing: 0.5s setup, 0.7s build, 0.4s twist, 0.5s payoff

Hold each panel ~0.5–1.5s depending on complexity; transitions should feel like sequential reading, not random cuts.

## Art-style preservation keywords

- "Maintain heavy black ink outlines"
- "Preserve CMYK halftone shading"
- "Keep manga screentone overlays intact"
- "Honor original color palette and saturation"
- "Render speed lines as 3D motion blur, not flat decoration"
- "Speech-bubble lettering unchanged; only the bubble shape animates"

## Dialogue & SFX handling

- Speech bubbles: animate the bubble pop-in synchronized with mouth-movement implication; don't rewrite the lettering.
- Onomatopoeia (KRAAASH / WHOOSH): treat as visual SFX — synchronize with the impact frame and add layered audio.
- Thought bubbles: soft-edged, dreamy fade-in.

## Master prompt template

```
[READING ORDER]
<Western LTR / Manga RTL / Webtoon vertical>

[PANEL SEQUENCE]
Panel 1: <character, action, environment, dialogue/SFX>
Panel 2: <...>
Panel 3: <...>

[HOOK — 0–2s]
<one comic hook above>

[ART STYLE — preserve from source]
<heavy ink outline / CMYK halftone / manga screentone / ligne claire / webtoon flat-color>

[ANIMATION DIRECTION]
Character motion: <pose-to-pose interpretation between panels>
Camera: <pan direction matching reading order, push-in on impact, pull-back on aftermath>
Environmental motion: <dust, debris, wind, fire, hair, fabric>
Pacing: panel 1→2: <s>; panel 2→3: <s>

[AUDIO]
Synchronized SFX for onomatopoeia · dialogue beats · score swell

[OUTPUT]
Duration <s> · aspect <ratio matching layout>
```

## Example invocations

**User:** "Animate these 3 panels of Superman punching Darkseid"

1. `media_upload` all 3 panels → confirm.
2. Prompt: panel-crack hook on impact frame, Western LTR camera pan, heavy DC ink-outline preservation, CMYK halftone retained, KRAAASH SFX on Panel 2, Superman → Darkseid pose-to-pose interpretation.
3. `generate_video` with `medias: [{role: "start_image", value: "<panel1>"}, {role: "image", value: "<panel2>"}, {role: "end_image", value: "<panel3>"}]`, duration 4–6s, 16:9, `genre: "action"`.
4. Poll `job_display` every 60–90s.

**User:** "Make this webtoon page scroll-animate for vertical TikTok"

1. Upload all panels.
2. Prompt: vertical-scroll camera glide, ink-splash transitions between panels, character-step-out-of-frame on key emotional beat, soft music bed.
3. Call with `aspect_ratio: "9:16"`, `duration: 12`, all panels in `medias`.
4. Poll until ready.
