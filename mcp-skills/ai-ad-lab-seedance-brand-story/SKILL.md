---
name: ai-ad-lab-seedance-brand-story
description: Generate brand-story and narrative video via Higgsfield Seedance 2.0. Use whenever the user wants a brand story, company origin story, mission video, about-us video, brand film, corporate narrative, founder story, brand anthem, company-culture video, or emotional brand content. Auto-load on requests like "tell our company story", "brand video", "make a video about our mission", or "founder story".
---

# Seedance 2.0 — Brand Story Generator

Generate emotionally resonant brand narratives, founder stories, mission films, and culture videos. This skill prioritizes authenticity over polish — real moments, real lighting, real human beats.

## Verified model spec (`seedance_2_0`)

- 4–15s segments (combine multiple for longer brand films)
- Aspect ratios: `16:9` (web hero / about-us page), `21:9` (cinematic film), `9:16` (vertical anthem clips), `1:1` (LinkedIn)
- Resolution: 1080p
- Media roles: `start_image` (founder / hero shot), `image` (mood / location reference), `audio` (VO / score), `video` (existing footage to extend)
- `genre`: `drama` for emotional, `auto` for warm/nostalgic, `epic` for inspirational

## Generation workflow

1. **Brief intake.** Ask: brand name, story type (origin / mission / founder / culture / customer-impact), emotional register, key visual metaphor, tone, duration. Get any existing brand footage / founder photos.
2. **Upload references.**
   - Founder / team photos → `start_image` (for likeness consistency)
   - Brand mood / location refs → `image`
   - Existing footage → `video` (for extending or matching)
   - VO recording / score → `audio`
3. **Call `generate_video`** with `genre: "drama"` for emotional tone.
4. **Poll `job_display`** every 60–90s.

## The 2-second brand-story hook framework

| Hook | Phrasing |
|---|---|
| Provocative question | "Voiceover question over intimate close-up: 'What if the only barrier between you and your dream was fear?'" |
| Founder's hands at work | "Close-up of hands — weathered, deliberate, creating, building. Visual code: craftsmanship and authenticity." |
| Product in real life | "Product appears naturally in someone's life; they reach for it without thinking. Morning light, mundane moment." |
| Emotional human moment | "1–2s of pure human emotion — gesture of connection, quiet understanding — before brand introduction." |
| Surprising statistic | "Stark text: '2 billion lack access to clean water. We changed 10,000 lives.' Visual contrast scarcity → abundance." |
| Time-lapse transformation | "Compressed growth: seed → plant, blank canvas → masterpiece, empty room → thriving space." |
| Unexpected connection | "Two unrelated moments cut together reveal deeper truth: scientist's discovery + customer's life changing." |
| The problem | "Friction, pain, or unmet need — pause before solution. Genuine struggle, not dramatized." |
| Cultural moment | "Brand at intersection of meaning: birth, migration, celebration, breaking barriers." |
| Sensory hook | "Texture, sound, or tactile experience that evokes memory: footsteps, breath, water, wood." |
| Silhouette / shadow | "Backlit figure or silhouette — universality. 'This could be you.'" |
| Continuity / in medias res | "Open with video already in motion, as if joining an ongoing story — implies a deeper world." |

## Brand-story vocabulary

Hero's journey, founder story, origin story, brand values, authenticity, emotional arc, narrative tension, brand anthem, company culture, customer transformation, before/after (subtle), emotional register (inspirational / warm / bold / calm / playful / serious), authenticity flag, cinematic pacing, visual metaphor, brand integration, logo reveal, call-to-action, founder voiceover, customer testimony, dialogue-as-narrative, color-mood mapping, brand signature moment.

## Visual metaphors that travel well

- **Journey** — road, path, footsteps, horizon, doorway
- **Growth** — seed→plant, sapling→tree, empty→full
- **Light/dark** — dawn, candle, lantern, lighthouse
- **Craftsmanship** — hands, tools, sparks, materials
- **Community** — gathering, table, hands joining, crowd
- **Transformation** — before/after, butterfly, refining
- **Bridge / connection** — handshake, threshold, crossing

## Emotional registers

- **Inspirational** — golden tones, slow swells, rising score, broad gestures
- **Warm / nostalgic** — sepia hints, soft grain, intimate framing, piano underscoring
- **Bold / rebellious** — high contrast, jagged cuts, percussive score, urgent VO
- **Calm / trustworthy** — neutral cool tones, steady camera, clean typography
- **Playful / fun** — bright saturated, snap zooms, pop punctuation
- **Serious / professional** — restrained palette, locked-off camera, minimal sound

## Master prompt template

```
[HOOK — 0–2s]
<one brand-story hook>

[STORY TYPE]
<origin / mission / founder / culture / customer-impact>

[EMOTIONAL REGISTER]
<from list>
Color/grade palette: <named>

[NARRATIVE BEATS]
0–2s: <hook>
2–5s: <setup — establish character or moment>
5–10s: <middle — show struggle, action, or insight>
10–15s: <resolution — landing the meaning>

[KEY VISUAL METAPHOR]
<from list>

[VOICE / COPY]
VO line at <time>: "<line>"
Final text overlay: <brand name + tagline>

[AUDIO]
<sparse-to-present score / silence + ambient / piano / orchestral swell>

[OUTPUT]
Duration <s> · aspect <ratio>
```

## Example invocations

**User:** "Tell our startup origin story — two founders met in a coffee shop, built a SaaS"

Prompt: founder's-hands-at-work hook → late-evening close-up of typing → cut to coffee-shop founders, leaning forward, animated → spark of recognition → quick montage of whiteboards, midnight laptops, first customer's relief → resolution: founder six months later in real (not fancy) office, smiles at co-founder. Sparse-to-present score, never overwhelming. Final understated brand text. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 15, aspect_ratio: "16:9", resolution: "1080p",
  mode: "std", genre: "drama"
}})
```
For longer films, generate sequential 10–15s segments and stitch in post.

**User:** "30s mission film for our environmental nonprofit"

Note: 30s exceeds 15s cap — split into two 15s clips. First clip: time-lapse-transformation hook (forest seed→growth) + "before" devastation B-roll + statistic overlay. Second clip: hopeful intervention + community gathering + tagline. `genre: "drama"`, `aspect_ratio: "16:9"`. Poll each.
