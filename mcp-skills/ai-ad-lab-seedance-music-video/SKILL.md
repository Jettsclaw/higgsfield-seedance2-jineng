---
name: ai-ad-lab-seedance-music-video
description: Generate music video and beat-synced visual content via Higgsfield Seedance 2.0. Use whenever the user wants a music video, lyric video, beat-synced visuals, performance video, concert visual, album-art animation, song video, or music-driven visual content. Auto-load on requests like "make visuals for my song", "video for this track", "music video", or anything tied to a specific song/audio.
---

# Seedance 2.0 — Music Video Director

Generate music videos with tight beat synchronization, genre-appropriate visual language, and proper performance/narrative/visualizer framings. This skill is **audio-reference-driven** — supply the track for tempo and energy alignment.

## Verified model spec (`seedance_2_0`)

- 4–15s · 720p/1080p · `genre: drama / epic / action` depending on song mood
- Aspect ratios: `9:16` (TikTok / Reels lyric snippets), `16:9` (YT music video clip), `21:9` (cinematic music film)
- Media roles: `audio` (**critical** — track for beat sync), `start_image` (artist look), `image` (style reference / album art)

## Generation workflow

1. **Brief intake.** Ask: song genre (hip-hop / pop / rock / EDM / R&B / indie / classical), tempo / BPM if known, energy arc (slow build / explosive / mellow), performance vs. narrative vs. visualizer, artist look, duration (4–15s for a hook segment). **Get the audio file or a reference URL.**
2. **Upload references.**
   - Track audio → `audio` role (critical for beat sync)
   - Artist photo / aesthetic ref → `start_image` or `image`
3. **Call `generate_video`** matching the song's mood (`epic` for cinematic builds, `action` for high-energy, `drama` for moody).
4. **Poll `job_display`** every 60–90s.

## The 2-second beat-synced hook framework

| Hook | Phrasing |
|---|---|
| Beat-drop visual explosion | "Massive particle explosion outward in gold and red; geometric shapes shatter across the screen synced to drop." |
| Silent intro → bass hit | "First 3s silent and dark blue; then at 0:03 the bass hits, white light floods the frame with a downward camera push." |
| Rapid hi-hat flash cuts | "Rapid jump cuts between close-up performer, wide shot, and colored light flashes synced to each hat hit." |
| Slow-mo → real-time on beat | "Verse in slow-motion (50% speed); on the kick at 0:45 it snaps to real-time with a sharp upward cut." |
| Visual glitch on synth stab | "Image glitches with horizontal tearing and a purple-to-cyan color shift on each stab." |
| Performer reveal on downbeat | "Cut to close-up of performer's face in harsh spotlight on the downbeat." |
| Orbital on chorus | "Camera orbits performer clockwise, one full rotation every 4 bars, accelerating on final bar." |
| Color shift on harmonic change | "All colors shift from cool blues to warm oranges and golds at the chord change." |
| Geometry morphs to melody | "Abstract shape grows taller as melody rises, shrinks during fall, synced precisely to vocal line." |
| Depth zoom on energy peak | "Zoom rapidly into a tunnel of neon light, moving at tempo so motion feels like acceleration." |
| Inverted flash on peak | "Image inverts for 0.5s — white→black, colors flip — then snaps back." |
| Cascading reveals on stacks | "Each vocal stack unlocks a new light source: main vocal white, second blue, third gold." |

## Music-video vocabulary

Beat drop, beat sync, particle explosion, fast cuts, hard shadows, rim lighting, orbital camera, depth zoom, color shift, glitch effect, slow-motion, strobes, lyric sync, performance shot, cinematic framing, visual metaphor, energy arc, frequency-responsive effects, syncopation visuals, sub-bass depth, visual hook, momentum, pattern matching to drums.

## Genre visual languages

- **Hip-hop** — performance-heavy, harsh side-light, low-angle hero, gold/red palette, smoke, neon signs, urban environments
- **Pop** — bright color, dance choreography, costume changes, glossy beauty lighting
- **EDM / dance** — particle systems, geometric strobes, depth tunnels, color cycling, festival energy
- **R&B / soul** — warm tones, slow camera, intimate framing, sensual movement, candlelight
- **Rock** — high-contrast B&W or saturated, handheld energy, performance focus, stage lights
- **Indie / dream-pop** — pastel grade, bokeh, lo-fi grain, gentle movement, nature footage
- **Classical / orchestral** — wide cinematic, slow cranes, symbolic imagery, restrained color

## Beat-sync technique

- **Kick drum → cut or color flash** — every kick, new angle or color hit
- **Snare → camera shake or whip pan** — backbeat marker
- **Hi-hat → rapid micro-cuts** — texture in rhythm
- **Bass drop → biggest visual move** — particle explosion, push-in, light flood
- **Vocal melody → camera move sync** — pan/tilt mirrors melodic contour
- **Silence/breakdown → static hold** — reset visual energy

## Master prompt template

```
[HOOK — 0–2s]
<one beat-synced hook>

[GENRE / MOOD]
<from list>
Color palette: <named, with saturation %>

[PERFORMANCE / NARRATIVE / VISUALIZER]
<which mode + key beats>

[BEAT-SYNC PLAN]
0–4s: <visual action> sync to <kick / snare / vocal>
4–8s: <next section>
Drop at <time>: <biggest visual move>

[PERFORMER]
<artist description, attitude, wardrobe>

[ENVIRONMENT]
<setting, lighting, key props>

[CAMERA]
<orbital / handheld / lock-off / depth zoom>

[AUDIO]
@audio: <track reference>

[OUTPUT]
Duration <s> · aspect <ratio> · 1080p
```

## Example invocations

**User:** "Make me an 8s hip-hop performance hook for my track — dark warehouse vibe"

1. `media_upload` track audio → confirm.
2. Prompt: silent-intro→bass-hit hook → dark warehouse → harsh side-spotlight on artist → close-up to wide every 4 bars → orbital around artist on chorus → red flood on bass drop → gold neon flicker accents → kick = cut, snare = color flash.
3. `generate_video` with `medias: [{role: "audio", value: "<uuid>"}]`, `duration: 8`, `aspect_ratio: "9:16"`, `genre: "drama"`. Poll.

**User:** "10s EDM visualizer for a drop"

Upload track → prompt: depth-zoom-on-peak hook → particle systems + geometric strobes → color cycling synced to chord change → tunnel acceleration on bass drop. `generate_video` `duration: 10`, `aspect_ratio: "16:9"`, with `audio` reference, `genre: "epic"`. Poll.
