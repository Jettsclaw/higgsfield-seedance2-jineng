---
name: ai-ad-lab-seedance-food-beverage
description: Generate food and beverage video via Higgsfield Seedance 2.0. Use whenever the user wants food video, recipe content, restaurant promo, beverage ad, cooking video, food ASMR, menu showcase, food-delivery ad, café content, cocktail content, or any food / drink video. Auto-load on requests like "make my food look delicious", "restaurant promo", "drink ad", or "food content".
---

# Seedance 2.0 — Food & Beverage Generator

Generate appetite-triggering food and beverage video — cheese pulls, sauce pours, sizzle shots, ice-pour bubbles, pour-overs, cocktail rituals. The "money shot" is everything: capture moisture, steam, glow, and texture in macro.

## Verified model spec (`seedance_2_0`)

- 4–15s · 1080p (texture and color fidelity matter)
- Aspect ratios: `9:16` (TikTok food / Reels), `1:1` (IG feed / menu posts), `16:9` (restaurant promo / brand)
- Media roles: `start_image` (hero plate / drink), `image` (ingredient / styling reference), `audio` (ASMR / music)
- `genre`: `auto` (most), `drama` for luxury cocktail / fine-dining

## Generation workflow

1. **Brief intake.** Ask: dish/drink type, money-shot moment (pour / pull / cut / sizzle / scoop / drizzle), styling (rustic / minimalist / luxury), platform, duration. Get the dish photo.
2. **Upload references.**
   - Dish/drink photo → `start_image`
   - Ingredient or styling ref → `image`
   - ASMR or music bed → `audio`
3. **Call `generate_video`**.
4. **Poll `job_display`** every 60–90s.

## The 2-second food hook framework

| Hook | Phrasing |
|---|---|
| Cheese pull / stretch | "Melted cheese pulled from a slice / pizza / burger. Slow-motion stretch." |
| Slow-motion sauce pour | "Viscous sauce (béarnaise / chocolate / caramel / pesto) cascades over protein or dessert." |
| Steam rising | "Fresh pasta plated, soup ladle lifting with vapor, just-grilled meat releases steam — backlit." |
| Knife cut + crunch | "Blade hitting fresh vegetables / crust / chocolate. Sound + macro cut surface." |
| Chocolate snap | "Chocolate bar or cake broken in half, revealing smooth interior or gooey center." |
| Ice cream scoop with drip | "Warm spoon creating a scoop, ice cream softening and dripping onto cone." |
| Sizzle on hot surface | "Protein or vegetable hits a screaming-hot pan. Sizzle + steam + color change." |
| Bubbles rising | "Carbonation in beer/soda/champagne; bubble foam forming; backlit fizz." |
| Ingredient cascade / rain | "Seasoning sprinkled over food, flour dusted, garnish scattered, herbs from above." |
| Flame / torch moment | "Crème brûlée torch, flambéed dessert, flame-kissed dish. Orange glow." |
| Oil / juice drizzle | "High-quality olive oil, balsamic, or fresh citrus juice drizzled — pooling and shine." |
| Bread tear / crumb reveal | "Tearing into fresh bread / croissant / bagel — interior crumb structure + steam." |

## Food vocabulary

Cheese pull, sizzle shot, steam backlit, sauce pour, crunch sound, crumb texture, caramelization / char, glaze shine, foam / effervescence, knife-cutting motion, chocolate snap, oil drizzle, flame / torch moment, ASMR overlay, garnish toss, plating beauty, condensation, pour-over, bartender's twist (citrus peel), micro-greens.

## Lighting for food

- **Backlit hero** — light from behind, makes steam visible, rim on edges, dark moody bg
- **Soft overhead** — diffused top-down, even, gallery-quality, ideal for flat lay
- **Side light + bounce** — dramatic shadows on one side, fill on other, tactile feel
- **Practical restaurant** — warm 2700K bulbs, candle glow, intimate dining ambience
- **Cool craft cocktail** — backlit bottles, edge-light on glass, dark moody surround

## Camera moves

- **Macro lock-off** — extreme close on the money shot, no camera move
- **Slow push-in** — 6–12 inches forward into the action, builds intensity
- **Boom-up reveal** — start tight, lift and pull back to reveal full plate
- **Slow orbital** — quarter-rotation around the dish, shows depth
- **Pour-tracking** — follow the stream from bottle/spoon to surface

## ASMR / sound design

- Cheese pull — quiet stretch, gentle separation
- Pour — thick glug, viscosity-implied
- Cut — clean snap, blade-on-surface contact
- Sizzle — high-frequency crackle, rising in intensity
- Bubbles — fine effervescent foam
- Crunch — sharp, dry, satisfying

## Master prompt template

```
[HOOK — 0–2s]
<one food hook — the money shot>

[DISH / DRINK]
<description, garnish, plating, surface>

[STYLING]
<rustic wood / marble / linen / dark moody / bright airy>

[LIGHTING]
<one setup>

[CAMERA]
<macro lock-off / slow push-in / boom-up / orbital>

[ACTION SEQUENCE]
0–2s: <hook / money shot>
2–6s: <secondary detail — garnish, ingredient, second pour>
6–end: <hero plate hold or dining context>

[ASMR / AUDIO]
<food-specific ASMR + ambient music + optional VO>

[OUTPUT]
Duration <s> · aspect <ratio>
```

## Example invocations

**User:** "10s upscale cocktail bar — Old Fashioned pour, moody"

1. Optional: upload bar reference photo.
2. Prompt: slow-motion-sauce-pour hook adapted to spirit pour over ice → backlit hero lighting on amber bourbon → 2700K warm tungsten → tight 45° angle on pour interaction → ice-cube clink + thick glug ASMR + faint jazz bed → optional citrus-peel-twist accent → final wide shot of finished glass on bar.
3. `generate_video` with optional `start_image`, `duration: 10`, `aspect_ratio: "16:9"`, `resolution: "1080p"`, `genre: "drama"`. Poll `job_display`.

**User:** "8s pizza cheese pull for TikTok"

1. Upload pizza photo.
2. Prompt: cheese-pull-stretch hook → backlit hero with steam rising → soft overhead diffuse + side bounce → macro lock-off then slow push-in → quiet stretch ASMR + upbeat trending sound bed.
3. `generate_video` `aspect_ratio: "9:16"`, `duration: 8`, with `start_image`. Poll.
