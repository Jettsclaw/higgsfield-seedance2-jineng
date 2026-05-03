---
name: ai-ad-lab-seedance-ecommerce-ad
description: Generate e-commerce product advertisement video via Higgsfield Seedance 2.0. Use whenever the user wants product ads, e-commerce videos, product showcases, unboxing, product demos, shopping ads, fashion ads, beauty ads, food ads, or any commercial product video for online selling (Amazon, Shopify, IG Shop, TikTok Shop, dropshipping). Auto-load on requests like "make a video for my product", "product promo", or "ad for my store".
---

# Seedance 2.0 — E-Commerce Product Ad Generator

Generate scroll-stopping product ads for Amazon, Shopify, Instagram Shop, TikTok Shop, dropshipping, and DTC brands. This skill emphasizes hooks that drive add-to-cart behavior in 4–15s.

## Verified model spec (`seedance_2_0`)

- 4–15s · 720p/1080p (use 1080p for paid ads)
- Aspect ratios: `9:16` (TikTok Shop / Reels — strongest converter), `1:1` (IG feed), `16:9` (YT / web)
- Media roles: `start_image` (product hero photo — required for fidelity), `image` (lifestyle context, hands), `audio` (ASMR / music / VO)

## Generation workflow

1. **Brief intake.** Ask: product category (fashion / beauty / electronics / food / jewelry / home), key feature/benefit, target audience, platform, price/CTA, duration. **Get a clean product hero photo.**
2. **Upload references.**
   - Product hero photo → `start_image` (critical for color/material fidelity)
   - Lifestyle / hand-holding ref → `image`
   - VO or ASMR clip → `audio`
3. **Call `generate_video`** with strong genre fit (`auto` for most, or `drama` for luxury reveals).
4. **Poll `job_display`** every 60–90s. Deliver URL.

## The 2-second hook framework for e-commerce

| Hook | Phrasing |
|---|---|
| Product drop | "Product descends with motion blur and dramatic lighting shift, lands hero-pose." |
| Texture ASMR macro | "Macro shot of fabric weave / metal grain / skin texture." |
| Before/after | "Split-screen or quick transition: problem state → solved state with product." |
| Direct address | "Model/creator looks directly at camera, hand gesture: 'stop scrolling'." |
| Unboxing reveal | "Hands open premium packaging. Product emerges into light." |
| Color cascade | "Products line up, rotate to show color/variant variants in quick cuts." |
| Ingredient explosion | "Product ingredients splinter outward — visual, dynamic, energetic." |
| Problem→Solution snap | "Text overlay 'Problem:' → quick cut → 'Solution:' with product hero." |
| In-hand tease | "Hands hold product, demonstrate key feature in 2 seconds." |
| Lifestyle flash | "Quick cut to aspirational lifestyle scene with product integrated." |
| Scarcity | "Product with 'Only 500 made' overlay or countdown timer." |
| Creator reaction | "Creator unboxes; eyes light up, brief gasp." |

## E-commerce vocabulary

Hero shot, product drop, rotating showcase, flat lay, 360° rotation, lifestyle integration, aspirational context, macro detail, ingredient showcase, product angle (front/back/side/detail), variant cascade, before/after split, transformation narrative, text overlay, benefit callout, social proof callout, pricing reveal, CTA button, quick-cut energy, multi-angle display, ASMR audio (fabric rustle, paper crinkle, pour, click), photorealistic rendering, color accuracy.

## Category playbooks (compact)

- **Fashion** — model walk + outfit detail macro + fabric flow + power-walk-toward-camera
- **Beauty / skincare** — macro skin-texture before → texture-of-product close-up → finger-glide application → skin-after-glow → CTA
- **Electronics** — feature-flash sequence: screen on, port detail, ergonomic hand-hold, key spec callouts
- **Food / beverage** — sizzle/pour money shot → ingredient cascade → finished plate → price + delivery CTA
- **Jewelry** — extreme macro on stone / engraving → 360 rotation → light-flare reflection → hero shot → "from $X"
- **Home / lifestyle** — context room → in-use scene → key feature focus → lifestyle aspiration → CTA

## Master prompt template

```
[HOOK — 0–2s]
<one e-com hook>

[PRODUCT REVEAL — 2–4s]
Hero: <product on background X>
Lighting: <studio softbox / hard key + rim / natural>
Text overlay: "<product name>" + "<key ingredient/feature>"

[FEATURE / TRANSFORMATION — 4–10s]
Macro on key detail OR application sequence OR variant cascade
Text: "<benefit 1>" "<benefit 2>" "<benefit 3>"

[CTA — 10–end]
Hero product centered
Price: $<X> (or "$X → $Y" with discount)
CTA: "<SHOP NOW / TRY IT>"
Trust signal: "30-day guarantee" / "Free shipping" / "⚡ Sale ends..."

[SOUND]
ASMR / VO / branded music (-2 dB) + whoosh transitions

[OUTPUT]
Duration <s> · aspect <9:16 / 1:1 / 16:9> · 1080p
```

## Example invocations

**User:** "20s skincare serum ad for IG Reels — luxury feel, women 25–45, here's the bottle photo"

1. `media_upload` bottle photo → confirm.
2. Prompt: extreme-macro-skin hook ("Dull Skin?" overlay) → product reveal with light refracting through amber serum → ingredient overlay (Hyaluronic Acid + Vitamin C) → application sequence → glowing-skin transformation → benefit callouts → "$68 → $49 SHOP SERUM" CTA → 30-day guarantee.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, `duration: 15` (max), `aspect_ratio: "9:16"`, `resolution: "1080p"`. Note: 20s exceeds the model's 15s max — split into two clips or reduce.
4. Poll `job_display`.

**User:** "8s sneaker drop ad for TikTok Shop, hype energy"

1. Upload sneaker photo.
2. Prompt: product-drop hook with motion blur → 360 rotation showing colorway → close-up of sole detail → text "DROP — limited 500 pairs" → CTA "TAP TO COP".
3. `generate_video` `aspect_ratio: "9:16"`, `duration: 8`. Poll.

**Note on duration**: Seedance 2.0 caps at 15s. For longer ads, generate in segments and stitch in post.
