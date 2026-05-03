---
name: ai-ad-lab-seedance-real-estate
description: Generate real estate, architecture, and interior design showcase video via Higgsfield Seedance 2.0. Use whenever the user wants property tours, real estate listings, architecture showcases, interior design videos, home staging content, virtual tours, construction reveals, or any property / building / exterior video. Auto-load on requests like "make a video for my listing", "showcase this property", "property tour", "architectural video", "home staging", or anything tied to selling / showing a space.
---

# Seedance 2.0 — Real Estate & Architecture Generator

Generate aspirational property videos: drone reveals, threshold-to-interior moments, room-by-room tours, view-from-window hero shots, day-to-night transitions, infinity-pool reveals. Selling space is selling a feeling — every frame whispers "this is where your next chapter begins."

## Verified model spec (`seedance_2_0`)

- 4–15s segments (combine for full property tours)
- Aspect ratios: `16:9` (MLS / web hero), `21:9` (luxury cinematic), `9:16` (Reels / TikTok preview), `1:1` (IG feed)
- Resolution: 1080p
- Media roles: `start_image` (exterior or hero room photo), `image` (additional rooms / details), `end_image` (twilight or final shot), `audio` (ambient score)
- `genre`: `drama` for luxury, `auto` for standard listings, `epic` for showcase architecture

## Generation workflow

1. **Brief intake.** Ask: property type (luxury home / urban condo / modern build / historic / commercial), key selling points (view / kitchen / pool / location / craftsmanship), tone (luxury aspirational / family-friendly / urban modern), duration. Gather 5–10 reference photos: exterior, key rooms, view, outdoor spaces.
2. **Upload references.**
   - Best exterior shot → `start_image`
   - Each major room → `image`
   - Twilight / final hero → `end_image`
   - Ambient score → `audio`
3. **Call `generate_video`**. For long tours, generate sequential 12–15s segments.
4. **Poll `job_display`** every 60–90s per segment.

## The 2-second real-estate hook framework

| Hook | Phrasing |
|---|---|
| Drone aerial swoop | "Start high above the property. Reveal context — neighborhood, surrounding landscape, location advantage. Swoop downward toward the front facade." |
| Door-opening interior reveal | "Inside looking out (or vice versa). Heavy door swings open to reveal soaring ceilings, light-flooded rooms, or breathtaking view." |
| Window view hero | "Pan across a room and find the window. Slowly approach until the landscape fills the frame. The view becomes the hero." |
| Before/after renovation | "Quick cut between original dilapidated space and newly renovated showpiece. Light + transformation = investment value." |
| Light flooding into dark | "Begin in shadow. Door or window opening floods the space with golden or bright light. Materials come alive; dust motes dance." |
| Infinity pool edge | "Shot from water level toward the edge. Pool blends with ocean / valley / cityscape." |
| Architectural macro | "Begin impossibly close to a stunning detail: marble veining, wood joinery, tile craftsmanship. Pull back to reveal the room." |
| Day-to-night transition | "Property in daylight transitions seamlessly to twilight. Interior lights come alive, creating warmth and drama." |
| Front-door approach | "Slow steady approach down driveway / walkway / staircase toward the entry. Anticipation, every step toward 'home.'" |
| Skyline from penthouse | "From high above the city. Viewer at the window looking over the urban landscape. Prestige, height, exclusivity." |
| Negative space + light play | "Room defined more by light and shadow than objects. Geometric light rectangles move across floors as camera tracks." |
| Material transformation | "A surface (marble / wood / glass / concrete) shifts in appearance as light moves across it." |

## Real-estate vocabulary

Drone aerial reveal, door threshold reveal, window frame / view, renovation before/after, light flood, golden-hour glow, infinity pool edge, architectural close-up, marble veining, sightline flow, day-to-night transition, approach / arrival moment, skyline backdrop, ambient / accent lighting, material texture reveal, sweep through space, vaulted ceiling reveal, floor-to-ceiling windows, indoor-outdoor flow, pool deck, primary suite, gourmet kitchen.

## Camera library for spaces

- **Drone descend** — 200ft → 50ft over 5s, slight tilt down to maintain subject
- **Gimbal glide** — smooth walking pace through rooms, eye-level, no jitter
- **Threshold cross** — pause at door, push through into next space
- **Window approach** — start middle of room, push toward window for 4s, hold on view
- **Vaulted-ceiling tilt** — start eye-level, tilt up to reveal ceiling height
- **Pool-edge tracking** — slide along infinity edge, water/horizon merge
- **Final wide hero** — pull back from key feature to establish full scope
- **Macro detail** — extreme close on craftsmanship, hold 2s, pull back to reveal context

## Lighting / time-of-day

- **Golden-hour exterior** — 3200K warm, 15° low angle, long shadows, romantic glow
- **Late afternoon interior** — warm light through windows, geometric patterns on floor
- **Blue-hour twilight** — 6500K + practical interior lights glowing warm against deep blue sky
- **Bright midday** — clean, even, true colors, ideal for materials
- **Evening accent** — exterior facade lighting + warm interior glow + pool illumination

## Master prompt template

```
[HOOK — 0–2s]
<one real-estate hook>

[PROPERTY TYPE]
<luxury / urban / modern / historic / commercial>

[ESTABLISHING SHOT — 2–4s]
<drone aerial / approach / threshold>

[ROOM-BY-ROOM SEQUENCE — 4–12s]
<gimbal glide through key spaces, lingering on selling points>
- Foyer: <sightline + ceiling height>
- Great room: <focal feature, view connection>
- Kitchen: <materials, layout>
- Primary suite: <view, light>
- Outdoor: <pool / patio / view>

[MATERIAL DETAILS]
<macro on marble veining / wood joinery / fixtures>

[CLOSE — last 2s]
<view hold / twilight transition / branded text overlay>

[LIGHTING]
<from list>

[AUDIO]
Ambient ambient (Ólafur Arnalds / Max Richter feel) · ocean or city ambience · subtle build at reveals

[OUTPUT]
Duration <s> · aspect <16:9 / 21:9>
```

## Example invocations

**User:** "Luxury waterfront home — full tour, 12s opening segment"

1. `media_upload` exterior + key room photos → confirm all.
2. Prompt for opening segment: drone-aerial-swoop hook → reveal grounds + ocean → descend toward Mediterranean facade → golden-hour 3200K → approach driveway → threshold cross → soaring foyer → push toward floor-to-ceiling window → ocean horizon hero hold. Ambient minimal score with ocean ambience.
3. `generate_video` with `medias: [{role: "start_image", value: "<exterior_uuid>"}, {role: "image", value: "<foyer_uuid>"}, {role: "end_image", value: "<view_uuid>"}]`, `duration: 12`, `aspect_ratio: "21:9"`, `resolution: "1080p"`, `genre: "drama"`.
4. Poll `job_display`. Generate next 12–15s segment for room-by-room interior, then a third for outdoor + twilight.

**User:** "8s urban condo Reel for IG"

1. Upload key shots.
2. Prompt: window-view-hero hook → skyline from high floor → gimbal glide through open-plan living → modern materials macro → close on city view at twilight. Modern minimal score.
3. `generate_video` `aspect_ratio: "9:16"`, `duration: 8`, with refs. Poll.
