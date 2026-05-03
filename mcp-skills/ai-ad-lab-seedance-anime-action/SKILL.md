---
name: ai-ad-lab-seedance-anime-action
description: Generate anime-style video via Higgsfield Seedance 2.0. Use whenever the user wants anime, Japanese animation, shonen, seinen, mecha, magical girl, isekai, slice-of-life, OP/ED sequences, anime fights, or anime aesthetics in general. Auto-load on requests like "anime style", "Japanese cartoon", "shonen battle", "anime opening", "make it look like an anime", or any anime-flavored ask.
---

# Seedance 2.0 — Anime-Style Generator

Generate authentic anime-style videos (shonen battles, slice-of-life moments, mecha clashes, OP/ED openings, magical-girl transformations) via Higgsfield's `seedance_2_0`. Anime is a specific visual language — preserve cel shading, limited animation, and signature effects.

## Verified model spec (`seedance_2_0`)

- 4–15s · 720p/1080p · `genre: action / drama / epic`
- Aspect ratios: `16:9` (classic anime broadcast), `21:9` (cinematic OP), `9:16` (vertical anime social clips)
- Media roles: `image` (style reference), `start_image` (character pose), `audio` (J-rock / orchestral / voice)

## Generation workflow

1. **Brief intake.** Ask: subgenre (shonen / seinen / mecha / slice-of-life / magical-girl / isekai), character description (eye style, hair, costume), action beat, duration. Default 8s, 16:9, 1080p.
2. **Upload references** (anime is heavily text-driven, but optional refs help):
   - Character design / model sheet → `start_image`
   - Style reference (specific anime series look) → `image`
   - J-rock track / orchestral sting → `audio`
3. **Call `generate_video`** with `genre: "action"` (shonen) or `"drama"` (slice-of-life).
4. **Poll `job_display`** every 60–90s.

## The 2-second anime hook framework

| Hook | Phrasing |
|---|---|
| Eye close-up + light reflection | "Extreme close-up of character's eye as light reflects across iris, revealing emotion or power awakening." |
| Speed-line burst | "Straight perspective lines emanate from center, indicating sudden motion or focus." |
| Transformation flash | "Bright white flash obscures screen, then pulls back to reveal transformed state." |
| Blade unsheath gleam | "Sword being drawn — moment blade clears, brilliant light reflection flashes across it." |
| Power-up aura | "Glowing energy (electric blue / golden / purple) radiates in concentric layers, particles trail." |
| Cherry-blossom gust | "Sakura petals swirl across frame in a wind gust — anime romance / nostalgia signal." |
| Title-card slam | "Bold stylized text (katakana / kanji / English) slams into frame with dynamic perspective." |
| Silhouette against sky | "Character in silhouette against golden sunset, blue twilight, or storm clouds." |
| Impact frame + cross highlight | "Moment of impact frozen with bright cross-shaped highlight at center." |
| Chibi reaction pop | "Character snaps to exaggerated chibi proportions with oversized expression." |

## Anime visual-effects vocabulary

Speed lines (streaks), impact frames, smear frames, motion blur trailing, pulsing glow, aura emission, white flash (impact light), screen shake, cross-shaped highlight, dramatic shadow drop, sakura petals, spark burst, dust cloud, water droplets, flame effects, chibi pop, sweat drop, anger veins, blush circles, sparkle eyes, screen-tone overlay, halftone dots, diagonal lines, onomatopoeia text, cel shading, limited animation, key impact frames.

## Genre visual languages

- **Shonen** — explosive energy, harsh rim light, power auras, golden/cyan color hits, dramatic zooms, J-rock score
- **Seinen** — muted palette, realistic proportions, atmospheric depth, restrained motion, orchestral tension
- **Mecha** — metallic specular highlights, robotic articulation sounds, holographic UI, scale shock, industrial environments
- **Slice-of-life** — soft pastels, gentle wind, bokeh, sunlight through windows, J-pop or piano
- **Magical-girl** — sparkle particles, ribbon transitions, pink/purple/cyan palette, bell chime audio
- **Isekai** — fantasy environment, glowing magic UI, character thrust into new world, wide reveal shots

## Character design vocabulary

Tsurime (cat eyes), tareme (round eyes), star eyes, cross eyes, ringed iris, slit pupils. Hair: spiky, twin tails, hime cut, ahoge, silky sheen. Outfits: sailor uniform, harem pants, tactical gear, formal kimono.

## Anime camera techniques

Dramatic zoom, rotating/spinning shot, Dutch angle, parallax pan, first-person POV, vertical pan upward (for power-up reveals), bird's-eye establishing.

## Sound design

Orchestral stings, J-rock guitars, J-pop melodies, deliberate silence followed by impact swell, power-up charge tone (ascending pitch), transformation shimmer (chime + sparkle).

## Master prompt template

```
[HOOK — 0–2s]
<one anime hook>

[GENRE]
<shonen / seinen / mecha / slice-of-life / magical-girl / isekai>

[CHARACTER]
Eyes: <tsurime / tareme / star eyes>, iris color
Hair: <style, color, physics>
Outfit: <description>
Build: <typical anime proportions>

[ENVIRONMENT]
<setting, time of day, key visual elements>
Color palette: <named, with saturation %>

[ACTION]
0–2s: <hook>
2–end: <beat-by-beat anime motion: pulses, auras, particles, impact frames>

[ART STYLE]
Cel-shaded, limited animation, key frames hold, smear frames during fast motion
Outline: <heavy / fine>
Shadows: <hard navy / soft gradient>

[CAMERA]
<dramatic zoom / Dutch angle / parallax pan>

[AUDIO]
<J-rock / orchestral sting / silence + impact / J-pop>

[OUTPUT]
Duration <s> · aspect <ratio>
```

## Example invocations

**User:** "Make me an 8s shonen power-up moment, gold aura, cliffside at sunset"

Prompt: eye close-up + power-up aura hook → shonen → male character with spiky hair, amber eyes, four-point star highlight → cliffside at golden hour → blue-electric aura pulsing in 4–5 concentric rings → speed lines from behind → orchestral charge tone ascending → impact sting at 1s. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 8, aspect_ratio: "16:9", resolution: "1080p",
  mode: "std", genre: "action"
}})
```
Poll `job_display`.

**User:** "5s slice-of-life morning bedroom scene, soft pastels"

Prompt: cherry-blossom-gust hook → slice-of-life → warm pastels (peach, cream, sky-blue) → gentle wind through curtain → girl wakes, stretches → soft piano + birdsong audio. `generate_video` `aspect_ratio: "16:9"`, `duration: 5`, `genre: "drama"`. Poll.
