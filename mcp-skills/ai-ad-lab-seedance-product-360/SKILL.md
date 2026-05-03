---
name: ai-ad-lab-seedance-product-360
description: Generate 360° product turntable, multi-angle showcase, and product reveal video via Higgsfield Seedance 2.0. Use whenever the user wants a turntable, product rotation, hero shot, beauty shot, multi-angle product display, product spin, unboxing reveal, or any rotation/showcase of a physical product. Auto-load on requests like "show my product from all sides", "spin the product", "360 of this", or "make a product video".
---

# Seedance 2.0 — Product 360° Turntable Generator

Generate photoreal product showcase videos: turntables, multi-angle reveals, hero rotations, exploded views, unboxing sequences. This skill is image-reference-heavy — supply a clean product photo for material/color fidelity.

## Verified model spec (`seedance_2_0`)

- 4–15s · 720p/1080p (use 1080p — material fidelity matters)
- Aspect ratios: `1:1` (e-comm grid), `16:9` (web hero), `9:16` (Reels), `4:3` (legacy product)
- Media roles: `start_image` (product hero, **required**), `image` (additional angles), `end_image` (final composition / lifestyle), `audio` (subtle mechanical / chime)

## Generation workflow

1. **Brief intake.** Ask: product type (watch / electronics / cosmetic / shoe / jewelry / packaged-good), key surfaces to highlight, rotation speed (slow luxury / medium hero / fast e-com), background (white seamless / lifestyle / dark dramatic), duration. **Get the cleanest product photo.**
2. **Upload references.**
   - Primary product photo → `start_image` (critical)
   - Additional angle shots → `image`
   - Final lifestyle / packaging shot → `end_image` (optional)
3. **Call `generate_video`** with `genre: "auto"`, `mode: "std"`, `resolution: "1080p"`.
4. **Poll `job_display`** every 60–90s.

## The 2-second product-reveal hook framework

| Hook | Phrasing |
|---|---|
| Particle materialization | "Product emerges from a cloud of particles or dust, slowly solidifying." |
| Spotlight snap | "Single harsh spotlight illuminates the product in darkness, revealing hero details instantly." |
| Crash & shockwave | "Product crashes down from above with impact, subtle dust + motion blur." |
| Unwrap / peel | "Packaging peels away, tissue unfolds, protective layer retracts." |
| Macro-to-wide | "Start extreme close-up on micro detail; pull out to full product view." |
| Self-assembly | "Product components float and snap into place with mechanical precision." |
| Exploded snap-together | "All parts visible and separated, then snap together with satisfying mechanical click." |
| Liquid pour bloom | "Transparent product fills with color; liquid component appears." |
| Slow-motion lift | "Product lifts gracefully from surface in slow motion, floats into rotation." |
| Spin-to-reveal | "Half-rotation (180°) reveals hidden side detail, embossing, or branding." |
| Halo light flare | "Light reflection or flare appears around product, emphasizing shine/luxury." |

## Product-360 vocabulary

Turntable, 360° rotation, hero angle, multi-angle showcase, macro-to-wide transition, exploded view, specular highlight, rim light, key light, fill light, glossy / matte / brushed finish, transparency, refraction, reflection, material storytelling, photorealistic rendering, subsurface scattering, rotation speed (slow 10–15s/rev, medium 5–8s, fast 2–4s), camera orbit, parallax orbit, ray tracing, dynamic shadow mapping, caseback, dial texture, lugs, crown, packaging detail, premium presentation.

## Rotation patterns

- **Slow luxury** — 10–15s for full 360°, ideal for watches, jewelry, perfume
- **Medium hero** — 5–8s for full 360°, ideal for tech, footwear, bottles
- **Fast e-com** — 2–4s, energetic, ideal for fashion drops or mass-market goods
- **Stop-and-pause hero** — rotate to key angle, hold 1.5s, continue rotation
- **Macro-then-wide** — start close-up on detail, pull back during rotation
- **Boom-up rotation** — combine vertical lift with rotation, low-angle reveal

## Lighting setups by category

- **Tech / metal / cool** — 5400–5600K key, hard rim, light fill, emphasizes precision
- **Luxury / gold / leather** — 3200–3500K warm key, soft fill, halo flare on highlights
- **Beauty / cosmetic** — soft diffused 5000K, even illumination, beauty-dish feel
- **Apparel / fabric** — directional 4500K, subtle backlight to show texture
- **Glass / liquid** — backlit transparency, dark studio, edge-light only

## Background options

- **White seamless** — pure e-com clean, sells the product alone
- **Dark studio** — dramatic, premium, lets product glow
- **Branded gradient** — color matched to brand
- **Lifestyle context** — product in-use scene
- **Material surface** — wood / marble / fabric / concrete plinth for tactile feel

## Master prompt template

```
[HOOK — 0–2s]
<one product hook>

[PRODUCT]
Type: <category>
Material: <metals, glass, fabric, leather, etc.>
Key surfaces to showcase: <list>

[BACKGROUND / ENVIRONMENT]
<white seamless / dark studio / lifestyle>

[ROTATION & CAMERA]
Speed: <slow / medium / fast>
Move: <full 360° / half-rotation reveal / macro-pull-back>
Pause at: <hero angle, X seconds>
Focal length: <50mm portrait / 85mm compression>
DOF: <f/2.8 shallow / f/8 deep>

[LIGHTING]
<setup from list> · key Kelvin · rim intensity %

[DETAIL PROGRESSION]
Macro on: <key detail 1, key detail 2>

[TEXT OVERLAY]
"<product name>" + spec callouts + price/CTA

[AUDIO]
<mechanical click / soft chime / minimal music bed>

[OUTPUT]
Duration <s> · aspect <1:1 / 16:9 / 9:16> · 1080p
```

## Example invocations

**User:** "10s luxury watch turntable on dark background, here's the product photo"

1. `media_upload` watch photo → confirm.
2. Prompt: spotlight-snap hook → slow rotation (10s/rev) → cool 5400K key + halo flare → 35° angle showcasing dial → pause at hero angle 2s → macro on caseback engraving → "Swiss-Made · From $8,500" overlay → mechanical ticking audio.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, `duration: 10`, `aspect_ratio: "16:9"`, `resolution: "1080p"`.
4. Poll `job_display` until ready.

**User:** "8s sneaker 360 for Shopify, white seamless, energetic"

1. Upload sneaker photo.
2. Prompt: macro-to-wide hook on stitching → fast medium-rotation (6s/rev) → soft diffused 5000K → boom-up reveal of sole tech → text "DROPS FRIDAY" → subtle whoosh + electronic chime.
3. `generate_video` `aspect_ratio: "1:1"`, `duration: 8`, with `start_image`. Poll.
