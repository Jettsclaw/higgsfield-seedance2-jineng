---
name: ai-ad-lab-seedance-motion-design-ad
description: Generate motion-design advertisement video for SaaS, software, apps, and tech products via Higgsfield Seedance 2.0. Use whenever the user wants a software ad, SaaS promo, app launch, tech demo, UI showcase, startup video, product demo, feature showcase, dashboard reveal, or motion graphics for a tech company. Auto-load on requests like "make a video for my app", "promo for our platform", "launch video", or "tech ad".
---

# Seedance 2.0 — Motion Design Ad Generator (SaaS / Tech)

Generate high-converting motion-design ads for software, SaaS, apps, and tech products. Optimized for App-Store, LinkedIn, X, IG/TikTok feed, and product-launch reels.

## Verified model spec (`seedance_2_0`)

- 4–15s clips · 480p/720p/1080p
- Aspect ratios: `16:9` (LinkedIn / YT pre-roll), `1:1` (IG feed), `9:16` (Reels/TikTok/Shorts), `21:9` (hero web)
- Media roles: `image` (UI screenshot / brand asset), `start_image` (logo lockup), `audio` (whoosh + chime stings or branded score)
- For motion-design ads: `genre: "auto"`, `mode: "std"`, `resolution: "1080p"`

## Generation workflow

1. **Brief intake.** Ask: product type, key feature(s) to showcase, brand colors, primary CTA, target platform, duration. Have user provide UI screenshots / dashboard mocks if available. Default 8s, 16:9, 1080p.
2. **Upload references.** UI screenshots → `image` role. Logo lockup → `start_image` if hero opener. Sound bed → `audio`.
3. **Call `generate_video`** with `genre: "auto"`.
4. **Poll `job_display`** every 60–90s until done.

## The 2-second hook framework for tech ads

| Hook | Phrasing |
|---|---|
| Data-viz explosion | "Single metric (e.g. '500K users') sits centered. EXPLODES outward with particle trails; secondary metrics shoot out alongside." |
| UI morphing | "Dashboard panels reshape and reflow into new layout in 1.5s." |
| Device materializes | "Smartphone/laptop materializes from darkness or blur, glow on edges." |
| Code-to-product | "Code lines compile and morph into the final product UI." |
| Counter rapid climb | "Numbers count up rapidly — revenue, users, time saved." |
| Glitch-to-clean | "Flickering broken interface snaps clean and crisp." |
| Hand interaction | "Human hand taps, swipes, or gestures on a floating device." |
| Neon activation | "Black screen → neon outlines of product features light up sequentially." |
| Isometric zoom | "3D isometric view zooms / pans to reveal product." |
| Logo particle burst | "Brand logo explodes into particles that re-form as the product interface." |

## Tech-ad vocabulary

Particle systems, glassmorphism, neumorphism, isometric perspective, parallax pan, network nodes, wave & frequency visuals, grid patterns, specular highlights, bloom, glow, power ease-out, elastic bounce, bezier curves. Visual modes: "Dark Premium", "Clean Minimal", "Abstract Data", "Neon Cyber", "Tech Noir".

## Showcase patterns

- **Feature highlight + circle** — UI element gets soft glow ring; tooltip slides in
- **Before/after split** — "before our app" mess vs. "after our app" clean, vertical wipe
- **Data flow visualization** — animated pipes/lines connecting nodes, showing data movement
- **Hand interaction** — stylized hand interacts with floating UI, taps trigger animations
- **Whip-pan transitions** — fast camera move between feature sets, motion blur smear
- **Dissolve with motion blur** — UI sections cross-dissolve while pushing forward

## Typography & overlay

- Headline: large bold sans (Inter/Manrope/Geist), animates in with fade + 5% scale
- Sub-callouts: smaller, slide in from right, 0.6s each, 0.2s stagger
- Numbers: tabular figures, count-up animation
- CTA button: rounded rectangle, brand color, 1.2s subtle pulse (scale + glow)

## Sound design

- Whoosh on each transition (-3dB)
- Ascending chime on metric reveals
- Sub-bass hit on logo lockup
- Gentle electronic bed throughout (-8dB)
- Click/tap sound on UI interaction beats

## Master prompt template

```
[HOOK — 0–2s]
<one tech hook>

[STYLE TONE]
<Dark Premium / Clean Minimal / Abstract Data / Neon Cyber / Tech Noir>
Color grade: <high contrast / cool temperature / brand palette>

[PRODUCT SHOWCASE — 2–7s]
Device: <laptop / phone / floating panels> at <isometric / front-on / 3/4>
Feature beats:
1. (Xs) <feature 1, animation type>
2. (Ys) <feature 2>
3. (Zs) <feature 3>

[BENEFITS — 7–10s]
Headline: "<value prop>"
Callouts: <3 short benefit items>

[CTA — 10–end]
Button: "<CTA text>"
Logo + tagline appear

[CAMERA]
Static with parallax / isometric pan / push-in on hero feature

[AUDIO]
Whoosh + chime + sub-bass + bed

[OUTPUT]
Duration <s> · aspect <ratio> · 1080p
```

## Example invocations

**User:** "10s SaaS dashboard launch ad — clean dark premium, here are some UI mocks"

1. `media_upload` UI mocks → confirm.
2. Prompt: data-viz-explosion hook → "Dark Premium" tone → laptop in 45° isometric → 4 feature sequence → headline "See your data in one place" → CTA "Start Free Today".
3. `generate_video` with `medias: [{role: "image", value: "<uuid>"}]`, duration 10, 16:9, 1080p.
4. Poll `job_display`.

**User:** "Quick 6s app launch teaser for iOS, vertical TikTok format"

Assemble: device-materializes hook → neon-cyber tone → portrait 9:16 → iPhone hero with feature flash → logo particle burst close. `generate_video` with `aspect_ratio: "9:16"`, `duration: 6`. Poll.
