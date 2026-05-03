---
name: ai-ad-lab-seedance-cinematic
description: Generate cinematic, film-quality short videos via the Higgsfield Seedance 2.0 MCP. Use whenever the user asks for cinematic, film-look, movie-style, Hollywood, dramatic, noir, epic, anamorphic, letterbox, Steadicam, dolly, crane shot, lens flare, depth of field, or any blockbuster-feel video. Auto-load even if the user doesn't say "cinematic" but describes a film-like aesthetic, mood lighting, or a dramatic scene.
---

# Seedance 2.0 — Cinematic Film-Style Generator

Turn a creative brief into a production-grade cinematic prompt and ship it directly to Higgsfield via the `seedance_2_0` model. This skill replaces manual paste-into-website workflows: it assembles the prompt, uploads any references, calls the MCP, and polls until the video is ready.

## Verified model spec (`seedance_2_0`)

- **Provider**: Bytedance, via Higgsfield
- **Output**: video, 4–15s integer duration
- **Aspect ratios**: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`
- **Parameters**: `resolution` (`480p`/`720p`/`1080p`, default `720p`), `mode` (`std`/`fast`), `genre` (`auto`/`action`/`horror`/`comedy`/`noir`/`drama`/`epic`)
- **Media roles** (`medias[].roles`): `image`, `start_image`, `end_image`, `video`, `audio`
- **No** `generate_audio` parameter — audio is supplied via `medias` with role `audio`

For cinematic content the typical genre is `drama`, `noir`, or `epic`.

## Generation workflow

1. **Brief intake.** Ask the user for: subject + action, location/era, duration (4–15s), aspect ratio, mood (one word), and any reference media (frames, mood-board image, music bed). If they don't specify, default to 8s, 16:9, 720p, `genre: drama`, `mode: std`.

2. **Upload references** (only if user supplies files):
   - Call the Higgsfield MCP `media_upload` tool with `filename` + `content_type` for each file. The server returns presigned `upload_url`s.
   - PUT each file's bytes to its `upload_url` (or run the returned curl).
   - Call `media_confirm` with the `media_id` and the matching `type` (`image`/`video`/`audio`).
   - Keep the confirmed UUID for use in `medias[].value`. A media value can also be an `https://` URL or a prior generation's `job_id`.

3. **Call `generate_video`** with `model: "seedance_2_0"` and the assembled prompt. Pass `medias` if any. Map references like this:
   - Mood-board / look-reference → `role: "image"`
   - First frame / character pose → `role: "start_image"`
   - Last frame / where the shot lands → `role: "end_image"`
   - Reference clip (motion or grade) → `role: "video"`
   - Score / dialogue / ambience → `role: "audio"`

4. **Poll asynchronously.** The call returns a job ID. Generation typically takes a minute or more. Wait 60–90 seconds, then call `job_display` with the job ID. If the job is still running, wait another 60–90s and poll again. Repeat until the job returns a completed status (or fails). Tell the user generation is in progress; do not block waiting silently.

5. **Deliver.** When the job completes, surface the result URL to the user.

## The 2-second hook framework

Cinematic openings live or die in the first 2 seconds. Stack 1–2 of these:

| Hook | Phrasing |
|---|---|
| Black-to-burst | "Pure black, complete silence. At 0.8s, explosive light burst from frame-left, 3000K key floods in, lens flare across center." |
| Macro-to-wide whip | "Open extreme macro on water droplet / fabric weave. At 0.5s, whip-cut to extreme wide. 100:1 scale shock." |
| Reverse motion | "Action moves backwards in first 2s — droplets float upward, smoke swirls counterclockwise. Hypnotic, impossible." |
| Eyes opening | "Close shot of eyes in low light. At 0.8s, eyes snap open, lock on-camera. Pupil dilation visible." |
| Silent → drop | "0–1.2s complete silence. At 1.3s, sudden gunshot/door slam/music drop synchronized to a hard cut." |
| Color palette punch | "Cool desaturated blue-grey. At 0.6s, sudden grade shift to warm amber-gold. 50% saturation lift in 0.4s." |
| Dutch tilt entry | "Camera rolls 45–180° in first 1.5s, stabilizes to level frame at the 2s mark." |
| Rack-focus snap | "Sharp foreground + background both. At 1s, focus racks dramatically to one plane; the other blurs to bokeh." |

## Camera language (preserve these terms verbatim in prompts)

- **Dolly forward** — "constant 2 ft/s, subject center-frame, no focus shift"
- **Pull-back / push-out** — "15 ft over 3s, subject anchored"
- **Whip pan** — "0.5s, 90°/s, motion-blur trails permitted"
- **Steadicam follow** — "gimbal-smooth, 3 ft offset, subject frame-right"
- **Crane up** — "rises 30 ft over 4s, slight tilt down to maintain subject"
- **360 orbit** — "270° counterclockwise around subject over 5s, constant 8 ft distance"
- **Rack focus** — "from 2 ft sharp to 25 ft sharp over 1.5s, midfield blurs"
- **Parallax pan** — "foreground fast, midground 65%, background 35% — depth without lateral move"
- **Push-in + zoom (vertigo)** — "5 ft dolly forward + zoom to 85mm over 3s, depth compression"
- **Lock-off** — "static tripod, zero camera motion, subject moves through frame"
- **Handheld** — "0.5–1mm jitter at 2Hz, breathing motion, NOT locked-off rigid"
- **Bird's-eye** — "directly above, 15 ft up, 0° tilt"
- **Dutch angle** — "20–25° tilt, hold throughout clip"

## Lighting library

- **Three-point classic** — key 3000K @ 45° L 100%; fill R 33%; rim back 60%
- **Chiaroscuro / noir** — hard 3000K key 100%; fill 10–15%; rim 40%; 85% frame in shadow
- **Silhouette backlit** — zero fill, subject pure black against bright 5000K background
- **Golden hour** — 3000–3500K, low 15° angle, atmospheric haze, warm shadow spill
- **Moonlight** — 6500K cool blue directional, 30° angle, low intensity, shadows tinted blue
- **Practical neon / cyberpunk** — visible neons (hot-pink, cyan, acid-green), conflicting shadows
- **Volumetric god rays** — directional through particle-filled atmosphere, geometric beam patterns
- **Firelight** — 1800K warm, 2–4 Hz flicker, large dancing shadows
- **Two-source split** — warm 3000K key one side, cool 6000K rim opposite — color-temperature conflict
- **Bleach bypass** — crushed greys, 0% saturation feel, heavy grain, vintage filmic

## Color grading shorthand

- **Teal & orange** — shadows cyan-teal (200°), highlights orange-gold (30°), saturation 110%
- **Desaturated + accent** — global 30% sat, accent color held at 100%
- **Warm nostalgia** — global 3200K shift, warm shadows, sat +115% on warm tones
- **Cool isolation** — 6500K shift, blue shadows, sat 85%
- **Bleach bypass** — lifted blacks (10% not 0%), crushed greys, +150% grain
- **Pure B&W high-contrast** — 0% saturation, S-curve gamma, crushed blacks

## Master prompt template

```
[OPENING HOOK — 0–2s]
<one of the hooks above, with concrete sensory trigger>

[ESTABLISHING — 2–4s]
Location: <era, geography, architecture>
Camera: <position, angle, focal length equivalent (24/35/50/85mm)>
Lighting: <one library entry>
Grade: <one grading entry>

[PRIMARY ACTION — 4–end]
Movement: <camera move from list> at <ft/s>
Subject action: <beat-by-beat>
Depth: foreground / midground / background

[CAMERA SPECS]
Focal length / DOF (f/1.4 shallow → f/8 deep) / focus behavior

[AUDIO]
0–Xs silence; @audio at Y; foley at Z; music swell at climax

[OUTPUT]
Duration <4–15s> · Aspect <16:9 / 9:16 / etc.> · Resolution <720p/1080p>
```

## Common mistakes

- Asking for 16+ second durations — clamp to 15.
- Specifying `generate_audio: true` — this model has no such param. Use a `medias` audio reference instead.
- Mixing too many hooks (>2) in 2s — viewer gets visual whiplash, not impact.
- Vague lighting ("nice light"). Always pick a library entry and specify Kelvin + angle.

## Example invocations

**User says:** "make me a 10-second cinematic clip of a lone samurai walking through foggy bamboo forest at dawn"

Assemble a prompt using golden-hour + chiaroscuro hybrid, Steadicam follow, 35mm DOF, atmospheric haze hook. Then:
```
generate_video({
  params: {
    model: "seedance_2_0",
    prompt: "<assembled cinematic prompt>",
    duration: 10,
    aspect_ratio: "21:9",
    resolution: "1080p",
    mode: "std",
    genre: "drama"
  }
})
```
Then poll `job_display` every 60–90s until done.

**User says:** "8s film-noir detective lighting a cigarette in a warehouse, here's a reference photo of the actor"

1. `media_upload` the photo → curl PUT → `media_confirm` (type: image)
2. Build prompt with chiaroscuro lighting, lock-off camera, bleach-bypass grade, silent-to-jazz audio arc, eyes-and-smoke hook.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, `genre: "noir"`, `aspect_ratio: "16:9"`, `duration: 8`.
4. Poll until ready, return URL.
