---
name: ai-ad-lab-seedance-fashion-lookbook
description: Generate fashion lookbook, model showcase, and style video via Higgsfield Seedance 2.0. Use whenever the user wants fashion video, lookbook, model walks, outfit showcases, style guides, fashion campaigns, runway clips, streetwear, OOTD content, or any fashion / clothing video. Auto-load on requests like "show off this outfit", "fashion content for my brand", "lookbook video", or "campaign video".
---

# Seedance 2.0 — Fashion Lookbook Generator

Generate editorial-quality fashion videos: lookbooks, model walks, outfit reveals, fabric showcases, brand campaigns. Lighting, fabric movement, and model direction are the levers that sell garments.

## Verified model spec (`seedance_2_0`)

- 4–15s · 1080p (use 1080p — fabric texture matters)
- Aspect ratios: `9:16` (IG Reels / TikTok fashion), `1:1` (IG feed), `16:9` (campaign film), `21:9` (cinematic editorial)
- Media roles: `start_image` (model + outfit hero), `image` (mood / location reference), `audio` (genre-appropriate music)
- `genre`: `auto` for editorial, `drama` for high-fashion, `epic` for campaign

## Generation workflow

1. **Brief intake.** Ask: outfit description, model direction (power-walk / contemplative / strut / pose), location (studio / street / nature / architectural), brand vibe (minimalist / luxury / streetwear / editorial), duration, target platform.
2. **Upload references.**
   - Outfit / model photo → `start_image`
   - Mood / location ref → `image`
   - Music ref → `audio`
3. **Call `generate_video`** with appropriate `genre`.
4. **Poll `job_display`** every 60–90s.

## The 2-second fashion hook framework

| Hook | Phrasing |
|---|---|
| Curtain / door reveal | "Model behind sheer curtain or walks through door. Curtain pulls back; outfit revealed; camera holds 0.5s." |
| Power-walk to camera | "Model walks straight toward camera at moderate pace, confidence radiating. Camera tilts down as they approach." |
| Rapid outfit flash cuts | "Cut between 2–4 different outfit angles in 1s. Each appears 0.3–0.5s. Showcases variety." |
| Fabric extreme macro | "Camera starts on fabric weave, sequins, leather grain. Slowly pulls back to reveal model in the piece." |
| Slow-motion hair + fabric wind | "Hair and fabric billow in slow-motion wind. Sensual, dramatic, fashion-film." |
| Mirror reveal | "Reflection appears in a mirror, window, or reflective surface before full body is seen." |
| Color-match environment | "Outfit matches background (blue on blue wall, green dress in garden). Monochromatic harmony." |
| Accessory close-up to full | "Open on shoes / bag / jewelry detail. Camera pulls back to show full model and outfit." |
| Silhouette spin | "Model's shadow on wall spins, moves, reveals outfit shape. Real model enters frame." |
| Elevator / descent | "Model descends stairs or steps out of elevator. Front or side framing. Confidence + progressive reveal." |
| Zoom / scale shift | "Rapid zoom from wide outfit/environment to medium torso/face. Energy + key piece emphasis." |
| Rotation spin | "Model rotates 180–360°. Camera circles or stays static. Showcases outfit from all angles." |

## Fashion vocabulary

Power walk, catwalk / runway walk, slow sway, strut, silhouette reveal, fabric flow / billow, macro texture shot, mirror reveal, model spin / rotation, outfit flash cuts, heel-to-toe placement, oversized fit showcase, drape detail, seam / construction focus, color-coordinated environment.

## Model direction by aesthetic

- **Editorial / minimalist** — slow, contemplative, introspective, deliberate movements, gaze downward, meditative pace
- **High-fashion / luxury** — confident strut, powerful pose-and-hold, head high, runway-trained
- **Streetwear / urban** — casual stride, head bob, attitude, hands in pockets, glance-and-look-away
- **Sportswear / athletic** — dynamic motion, jump, stretch, action poses, sweat sheen
- **Romance / lookbook** — laughing, hair-toss, twirl, candid emotion, soft gestures
- **Avant-garde / artistic** — angular poses, geometric shapes, unconventional movement, sculptural

## Fabric & material showcase

- **Silk / satin** — slow-motion flow, light catches surface sheen, gentle wind
- **Denim** — texture macro on weave, raw selvage detail, distress patterns
- **Leather** — close-up on grain, light reflection on stretch, structural drape
- **Wool / knit** — soft texture macro, stitch detail, warmth implied
- **Sequin / metallic** — light play, sparkle catch, slow camera move to make highlights dance
- **Sheer / chiffon** — backlit transparency, layered movement, slow drift

## Lighting for fashion

- **Editorial soft** — large diffused window or softbox, even illumination, minimal shadows
- **Hard high-fashion** — direct key with sharp shadows, dramatic contrast on garment lines
- **Backlit silhouette** — outfit shape against bright window or sky, rim catches edges
- **Practical street** — neon, streetlamps, mixed color temperatures, gritty realism
- **Golden-hour campaign** — warm directional 3200K, long shadows, romantic glow
- **Studio rim + key** — key 45° L, rim back-right, separates from background

## Master prompt template

```
[HOOK — 0–2s]
<one fashion hook>

[OUTFIT]
Primary: <garment, fit, fabric, color>
Secondary: <pieces, jewelry, footwear>
Styling: <hair, makeup, accessories>

[MODEL DIRECTION]
Walk/pose: <one direction style>
Attitude: <descriptor>
Expression: <neutral / engaged / laughing / introspective>

[ENVIRONMENT & LIGHTING]
Location: <studio / street / nature / architectural>
Lighting: <one setup>
Background: <description, depth, palette>

[MOTION SEQUENCE]
0–2s: <hook>
2–8s: <main beats — turn, walk, pose, fabric play>
8–end: <departure / pose hold / fade>

[CAMERA]
<static / pan / push-in / orbital / rack-focus>

[AUDIO]
<minimalist ambient / J-pop / hip-hop / electronic / classical>

[OUTPUT]
Duration <s> · aspect <9:16 / 1:1 / 16:9>
```

## Example invocations

**User:** "15s editorial fashion film, oversized linen shirt, white minimalist studio"

Prompt: fabric-extreme-macro hook (linen weave) → editorial soft lighting → minimalist white studio → contemplative model direction → slow 180° turn at midpoint → barefoot pace → meditative pace → ambient cello/violin score (40–50 BPM equivalent). Final fade-to-white with subtle brand text. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 15, aspect_ratio: "16:9", resolution: "1080p",
  mode: "std", genre: "drama"
}})
```
Poll `job_display`.

**User:** "8s streetwear drop reveal, urban setting, here's the look"

1. `media_upload` look photo → confirm.
2. Prompt: power-walk-to-camera hook → streetwear attitude → neon street lighting → mixed practical color temps → upbeat hip-hop bed.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, `aspect_ratio: "9:16"`, `duration: 8`. Poll.
