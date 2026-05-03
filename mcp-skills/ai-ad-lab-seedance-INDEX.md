# AI Ad Lab — Seedance 2.0 Skill Library Index

A library of 15 specialized Claude skills for generating short-form video on Higgsfield via the `seedance_2_0` model. Each skill auto-loads from the trigger words in its description; this index is a quick-reference if you'd rather pick one explicitly.

## Verified model spec (shared by all 15 skills)

- **Model ID**: `seedance_2_0` (Higgsfield, Bytedance)
- **Duration**: 4–15 seconds (integer)
- **Resolutions**: `480p`, `720p` (default), `1080p`
- **Modes**: `std` (quality), `fast` (iteration)
- **Genres**: `auto`, `action`, `horror`, `comedy`, `noir`, `drama`, `epic`
- **Aspect ratios**: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`
- **Media roles**: `image`, `start_image`, `end_image`, `video`, `audio`
- **Audio**: comes via `medias` with role `audio`. There is no `generate_audio` parameter.

## Generation workflow (all skills follow this)

1. Gather a creative brief from the user (subject, action, duration, aspect ratio, references).
2. Upload any reference media via the Higgsfield MCP `media_upload` tool → PUT/curl bytes → `media_confirm` to register.
3. Call `generate_video` with `model: "seedance_2_0"`, the assembled prompt, and the `medias` array.
4. **Poll `job_display`** every 60–90 seconds until the job completes. Don't block silently — tell the user generation is in progress.
5. Surface the result URL.

---

## The 15 skills

### Creative styles

| # | Skill | What it's for | Best fit | Example invocation |
|---|---|---|---|---|
| 01 | `ai-ad-lab-seedance-cinematic` | Film-quality, dramatic, blockbuster look | Trailers, narrative shorts, mood pieces | "Make me a 10s cinematic clip of a lone samurai walking through foggy bamboo forest at dawn." |
| 02 | `ai-ad-lab-seedance-3d-cgi` | Pixar / Unreal / photoreal 3D / isometric | Hero product CGI, character renders, sci-fi environments | "6s Pixar-style fox character reveal with magical particles." |
| 03 | `ai-ad-lab-seedance-cartoon` | 2D cel-shaded, rubber-hose, motion-graphics | Brand mascots, kids' content, retro cartoons, flat-vector | "8s rubber-hose cartoon of a cat doing a goofy wave dance, art-deco background." |
| 04 | `ai-ad-lab-seedance-comic-to-video` | Animate comic / manga / webtoon panels | Comic-book publishers, manga IP, webtoon creators, storyboard previs | "Animate these 3 panels of Superman punching Darkseid for a 6s clip." |
| 05 | `ai-ad-lab-seedance-fight-scenes` | Combat, martial arts, sword fights, brawls | Action shorts, game cinematics, fight choreography demos | "8s samurai duel at sunset in a bamboo grove, blade-draw flash hook." |
| 08 | `ai-ad-lab-seedance-anime-action` | Shonen / seinen / mecha / slice-of-life anime | Anime fan content, OP/ED sequences, J-rock visualizers | "8s shonen power-up moment, gold aura, cliffside at sunset." |

### Commercial & marketing

| # | Skill | What it's for | Best fit | Example invocation |
|---|---|---|---|---|
| 06 | `ai-ad-lab-seedance-motion-design-ad` | SaaS / software / app / tech promos | Tech startups, SaaS launches, app stores, B2B videos | "10s SaaS dashboard launch ad, dark premium tone, here are the UI mocks." |
| 07 | `ai-ad-lab-seedance-ecommerce-ad` | Product ads (fashion / beauty / electronics / food) | DTC brands, Amazon/Shopify sellers, IG Shop, TikTok Shop, dropshipping | "15s skincare serum ad for IG Reels, luxury feel, here's the bottle." |
| 09 | `ai-ad-lab-seedance-product-360` | Turntable / multi-angle / hero product reveals | Watch / jewelry / footwear / cosmetic e-commerce, premium product pages | "10s luxury watch turntable on dark background, here's the photo." |
| 11 | `ai-ad-lab-seedance-social-hook` | Viral scroll-stoppers for TikTok / Reels / Shorts | Creators, social-first brands, content marketers chasing FYP | "Satisfying transformation hook for TikTok — dirty-shoe-to-clean." |
| 12 | `ai-ad-lab-seedance-brand-story` | Brand / mission / founder narrative film | Startups, NGOs, agencies producing about-us / anthem content | "Tell our startup origin story — two founders met in a coffee shop, built a SaaS." |

### Industry-specific

| # | Skill | What it's for | Best fit | Example invocation |
|---|---|---|---|---|
| 10 | `ai-ad-lab-seedance-music-video` | Beat-synced music video, lyric video, performance | Indie artists, labels, lyric-video creators, EDM visualizers | "8s hip-hop performance hook for my track — dark warehouse vibe, here's the audio." |
| 13 | `ai-ad-lab-seedance-fashion-lookbook` | Fashion lookbook, model walks, campaign film | Fashion brands, designers, modeling agencies, OOTD creators | "15s editorial fashion film, oversized linen shirt, white minimalist studio." |
| 14 | `ai-ad-lab-seedance-food-beverage` | Food ASMR, restaurant promo, cocktail rituals | Restaurants, food brands, recipe creators, beverage marketing | "10s upscale cocktail bar — Old Fashioned pour, moody." |
| 15 | `ai-ad-lab-seedance-real-estate` | Property tours, architecture, interior design | Real-estate agents, luxury brokers, architectural firms, Airbnb hosts | "12s luxury waterfront home opening segment, drone-aerial reveal." |

---

## How to pick a skill

**Start with the medium / format** the user is asking for, not the topic. A "video for my coffee shop" could be:
- `seedance-food-beverage` if it's about the food and drinks
- `seedance-brand-story` if it's about the founders and the place
- `seedance-social-hook` if it's a TikTok teaser

**When in doubt:** prefer the more specific industry skill (food / fashion / real-estate / music) over the more generic creative style. They have category-tuned hooks, vocabulary, and reference-image conventions.

**For longer-than-15s pieces**: generate sequential 12–15s segments and stitch in post. Seedance 2.0 caps at 15s per generation — there is no "longer-form" parameter.

## Reference roles cheat-sheet

| Skill | `start_image` | `image` | `end_image` | `video` | `audio` |
|---|---|---|---|---|---|
| Cinematic | first frame | mood ref | last frame | motion ref | score |
| 3D CGI | character pose | HDRI / material | final composition | — | — |
| Cartoon | first pose | model sheet | — | — | — |
| Comic | panel 1 | mid panels | panel N | — | — |
| Fight | combatant pose | — | — | motion ref | score |
| Motion-design | logo lockup | UI screenshots | — | — | sting bed |
| E-commerce | product hero | lifestyle / hands | — | — | ASMR / VO |
| Anime | character ref | style ref | — | — | J-rock / orchestral |
| Product 360 | hero photo | additional angles | lifestyle / packaging | — | mechanical / chime |
| Music video | artist photo | album art / style | — | — | **track (critical)** |
| Social hook | creator face | overlay refs | — | — | trending audio / VO |
| Brand story | founder | location / mood | final shot | existing footage | VO / score |
| Fashion | model + outfit | mood / location | — | — | genre music |
| Food | hero plate | ingredient / styling | — | — | ASMR / music |
| Real estate | exterior | room shots | twilight / final | — | ambient score |
