# AI Ad Lab — Seedance 2.0 Skill Library: Full Usage Guide

> Drop this file into any project as context. It explains every skill, how to invoke it, what to provide, and the underlying Higgsfield MCP workflow they all share.

---

## What this library is

15 specialized Claude skills that turn a creative brief into a Higgsfield `seedance_2_0` video generation. Each skill auto-loads when you describe a relevant kind of video — you don't need to invoke them manually. They handle prompt assembly, reference-media uploads, the `generate_video` call, and the async polling until the job completes.

All 15 skills share the same backend (Higgsfield's `seedance_2_0` model) and the same workflow. They differ in **prompt vocabulary, reference-image conventions, and the 2-second hook patterns** appropriate to their category.

---

## Verified model spec — the rules every skill plays by

| Field | Value |
|---|---|
| Model ID | `seedance_2_0` |
| Provider | Bytedance, served via Higgsfield |
| Duration | integer 4–15 seconds |
| Resolutions | `480p`, `720p` (default), `1080p` |
| Modes | `std` (quality) · `fast` (iteration) |
| Genres | `auto`, `action`, `horror`, `comedy`, `noir`, `drama`, `epic` |
| Aspect ratios | `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` |
| Media roles | `image`, `start_image`, `end_image`, `video`, `audio` |
| Audio output | comes via `medias` with role `audio` (no separate `generate_audio` param) |
| Hard ceiling | **15 seconds per generation.** Longer pieces require multiple segments stitched in post. |

---

## The shared workflow (every skill follows this)

```
[user describes a video]
        ↓
[skill auto-loads from trigger words]
        ↓
[skill asks for any missing inputs: subject, action, refs, duration, aspect ratio]
        ↓
[skill uploads any reference files via the Higgsfield MCP]
        ↓
[skill calls generate_video with model: "seedance_2_0"]
        ↓
[skill polls job_display every 60–90s until the job completes]
        ↓
[skill returns the final video URL]
```

### The 4 MCP tools used

| Tool | When | What it does |
|---|---|---|
| `media_upload` | Before generation, if user supplies files | Returns presigned `upload_url`s. The skill PUTs each file's bytes (or runs the returned curl). |
| `media_confirm` | After uploads complete | Registers the upload and returns a UUID for use as `medias[].value`. |
| `generate_video` | Submit the job | Returns a job ID. Generation runs async on Higgsfield. |
| `job_display` | Poll for status | Wait 60–90s between calls. Repeat until the job returns a completed status. |

A `medias[].value` can be: a UUID from `media_confirm`, a `job_id` from a prior generation, or any `https://` URL.

---

## Reference-role mapping (quick cheat sheet)

| If the user provides... | Use role... |
|---|---|
| First frame / character pose | `start_image` |
| Last frame / final composition | `end_image` |
| Style reference, mood-board, additional angle | `image` |
| Existing video clip to extend or match motion from | `video` |
| Music bed, voiceover, ASMR, score | `audio` |

---

## How to use this library — the user's perspective

You don't need to know the skill names. Just describe the video you want; the matching skill auto-loads. Examples:

- "Make me a 10-second cinematic clip of a samurai in foggy bamboo" → `cinematic` loads
- "I need a TikTok hook that gets views" → `social-hook` loads
- "Animate these comic panels" → `comic-to-video` loads
- "Show off my watch from all sides" → `product-360` loads

If multiple skills could fit (e.g. "fashion ad for TikTok" — could be `ecommerce-ad`, `fashion-lookbook`, or `social-hook`), the more specific industry skill usually wins. You can also explicitly say "use the fashion lookbook skill" to force a choice.

---

## The 15 skills — full usage notes

Format for each entry:
- **What it's for**
- **Auto-load triggers** (phrases that summon it)
- **What to provide** (inputs the skill will ask for)
- **Recommended parameters**
- **Sample request** (what you'd type)
- **Gotchas**

---

### 1. `ai-ad-lab-seedance-cinematic`

**What it's for**: Film-quality, blockbuster-feel videos. Dramatic lighting, lens language, depth of field, mood pieces, narrative shorts.

**Auto-load triggers**: cinematic, film look, movie scene, dramatic lighting, depth of field, lens flare, anamorphic, letterbox, noir, epic, Steadicam, dolly, crane shot. Also loads on requests describing a film-like aesthetic without using the word "cinematic."

**What to provide**:
- Subject + action (1 line)
- Location / era / mood (one phrase)
- Optional: a reference frame (mood-board, pose, location photo)
- Optional: a music bed

**Recommended params**: `duration: 8–15`, `aspect_ratio: "21:9"` for cinema feel or `"16:9"` for general, `resolution: "1080p"`, `genre: "drama" | "noir" | "epic"`, `mode: "std"`.

**Sample request**: "Make a 12-second cinematic clip of a detective lighting a cigarette in a noir warehouse, low-key chiaroscuro lighting, here's a reference photo of the actor."

**Gotchas**:
- Don't ask for >15s. Split into two clips if needed.
- Hook stacking is good (1–2 hooks max in opening 2s) — more than that becomes whiplash.
- If user uploads a reference, decide: is it the first frame (`start_image`) or just a mood reference (`image`)?

---

### 2. `ai-ad-lab-seedance-3d-cgi`

**What it's for**: Pixar-style, photoreal, Unreal Engine, Blender, isometric 3D, ray-traced, toon-shaded — anything that should look rendered.

**Auto-load triggers**: 3D animation, CGI, rendered, Blender, Unreal Engine, octane render, ray tracing, volumetric, subsurface scattering, PBR, "make it look 3D", Pixar-style.

**What to provide**:
- Subject (character / object / environment)
- Render style (Pixar / photoreal / Unreal / isometric / toon-shaded)
- Materials and surface finishes
- Optional: HDRI plate, character sheet, product photo

**Recommended params**: `duration: 5–10`, `aspect_ratio: "16:9"`, `resolution: "1080p"`, `genre: "auto"` or `"epic"`, `mode: "std"` (CGI benefits from quality).

**Sample request**: "6-second Pixar-style fox character reveal — golden particles materialize into a cute anthropomorphic fox with subsurface scattering on the fur."

**Gotchas**:
- Specify the render style explicitly. "3D" alone is too vague.
- For photoreal product CGI, also consider `product-360` (it's image-reference-heavy and tuned for material fidelity).

---

### 3. `ai-ad-lab-seedance-cartoon`

**What it's for**: 2D cel-shaded, rubber-hose, hand-drawn, flat-vector, Cartoon-Network/Ghibli/motion-graphics style.

**Auto-load triggers**: cartoon, animation, cel-shaded, hand-drawn, illustrated, flat design animation, vector animation, retro cartoon, rubber hose, motion graphics. Loads even on vague asks like "make it animated" or "fun colorful style."

**What to provide**:
- Character description
- Animation style (rubber-hose / cel-shaded / flat-vector / Ghibli / Saturday-morning)
- Action beats
- Optional: character model sheet

**Recommended params**: `duration: 5–10`, `aspect_ratio: "16:9"` or `"1:1"`, `resolution: "1080p"`, `genre: "comedy"` for slapstick / `"auto"` otherwise.

**Sample request**: "8-second rubber-hose cartoon of a cat doing a goofy wave dance with art-deco background."

**Gotchas**:
- Specify outline weight (e.g. "2–3px black outlines") if it matters — vague style descriptions yield generic results.
- For 12fps retro feel vs 24fps modern feel, say so explicitly.

---

### 4. `ai-ad-lab-seedance-comic-to-video`

**What it's for**: Animating static sequential art — Western comics, manga, webtoons, storyboards.

**Auto-load triggers**: comic to video, manga animation, panel animation, storyboard to video, webtoon animation, "make this drawing move", "animate this page."

**What to provide**:
- The panels themselves (every panel needs uploading)
- Reading order: Western LTR / manga RTL / webtoon vertical
- Tone (action / drama / comedy)

**Recommended params**: `duration: 4–8`, `aspect_ratio: "16:9"` (Western/manga) or `"9:16"` (webtoon), `resolution: "1080p"`, `genre` matching tone.

**Sample request**: "Animate these 3 panels of Superman punching Darkseid as a 5-second action clip, Western LTR reading order."

**Gotchas**:
- This skill is **multi-image-heavy**. Upload every panel: first → `start_image`, last → `end_image`, middle → `image` role.
- Reading order matters; the camera move tracks it. Don't skip this question.
- Speech-bubble lettering should not be rewritten — only the bubble shape animates.

---

### 5. `ai-ad-lab-seedance-fight-scenes`

**What it's for**: Combat — martial arts, sword duels, brawls, superhero clashes, chase action.

**Auto-load triggers**: fight, combat, battle, martial arts, action scene, choreography, duel, sword fight, kung fu, chase, brawl, punch, kick, weapon combat, superhero fight.

**What to provide**:
- Combat style (kung fu / sword / boxing / superhero / chase)
- Combatants (1 line each)
- Environment
- Climactic beat (knockout / parry / weapon clash / ground slam)

**Recommended params**: `duration: 5–10`, `aspect_ratio: "21:9"` for cinematic action or `"16:9"` standard, `resolution: "1080p"`, `genre: "action"`, `mode: "std"`.

**Sample request**: "8-second samurai duel at sunset in a bamboo grove, blade-draw flash hook, single decisive cut at the end."

**Gotchas**:
- The model handles 1v1 well. Group brawls (3+) get muddy — keep choreography simple if multi-combatant.
- Slow-motion at impact (0.25×) reads well; full-clip slow-mo feels slack.

---

### 6. `ai-ad-lab-seedance-motion-design-ad`

**What it's for**: SaaS / software / app / tech product ads — UI showcases, feature highlights, dashboard reveals.

**Auto-load triggers**: software ad, SaaS video, product launch, app promo, tech commercial, UI animation, motion design ad, startup video, product demo, feature showcase.

**What to provide**:
- Product type
- Feature(s) to showcase
- Brand colors and style tone (Dark Premium / Clean Minimal / Neon Cyber / etc.)
- Primary CTA
- Optional: UI screenshots / dashboard mocks / logo lockup

**Recommended params**: `duration: 6–12`, `aspect_ratio: "16:9"` (LinkedIn/YT) or `"9:16"` (mobile-first), `resolution: "1080p"`, `genre: "auto"`, `mode: "std"`.

**Sample request**: "10-second SaaS dashboard launch ad in Dark Premium tone, here are 3 UI mocks. Headline 'See your data in one place,' CTA 'Start Free Today.'"

**Gotchas**:
- Real UI screenshots as `image` references dramatically improve fidelity.
- Don't try to fit 6 features in 8s — pick 2–3 hero features.

---

### 7. `ai-ad-lab-seedance-ecommerce-ad`

**What it's for**: Product ads for e-commerce — fashion, beauty, electronics, food, jewelry, home goods.

**Auto-load triggers**: product ad, e-commerce, product showcase, Amazon video, Shopify ad, Instagram shop, TikTok shop, product commercial, fashion video, beauty ad, food ad, dropshipping video.

**What to provide**:
- Product category
- Key feature/benefit
- Target audience and platform
- Price + CTA
- **Clean product hero photo** (this is critical for color/material fidelity)

**Recommended params**: `duration: 8–15`, `aspect_ratio: "9:16"` (TikTok Shop / Reels — strongest converter) or `"1:1"` (IG feed), `resolution: "1080p"`.

**Sample request**: "15-second skincare serum ad for IG Reels — luxury feel, women 25–45, here's the bottle photo. Price $68, CTA 'SHOP SERUM'."

**Gotchas**:
- The product photo as `start_image` is critical. Without it, color/material may drift.
- 30-second ads exceed the 15s ceiling. Generate two 15s segments and stitch in CapCut.

---

### 8. `ai-ad-lab-seedance-anime-action`

**What it's for**: Japanese animation aesthetics — shonen, seinen, mecha, magical-girl, slice-of-life, OP/ED openings, isekai.

**Auto-load triggers**: anime, Japanese animation, shonen, seinen, manga style video, anime fight, anime opening, sakura, chibi, kawaii, mecha, isekai, "make it look like an anime."

**What to provide**:
- Subgenre (shonen / seinen / mecha / slice-of-life / magical-girl / isekai)
- Character description (eye style, hair, costume)
- Action beat
- Optional: character ref, J-rock or orchestral track

**Recommended params**: `duration: 6–10`, `aspect_ratio: "16:9"` standard or `"21:9"` cinematic OP, `resolution: "1080p"`, `genre: "action"` shonen / `"drama"` slice-of-life.

**Sample request**: "8-second shonen power-up moment with gold aura, male character with spiky hair on a cliffside at sunset, J-rock score."

**Gotchas**:
- Cel-shading and limited animation are signature anime looks. Specify "cel-shaded, limited animation, key impact frames" or you'll get smoother (less anime) motion.
- Speed lines are visual indicators — describe them as actual visual elements, not just "speed lines effect."

---

### 9. `ai-ad-lab-seedance-product-360`

**What it's for**: Turntables, multi-angle product reveals, hero rotations, exploded views, unboxing sequences. Heavily image-reference-driven.

**Auto-load triggers**: product 360, turntable, product rotation, multi-angle, product reveal, product showcase, hero shot, beauty shot, product spin, unboxing.

**What to provide**:
- Product category (watch / electronics / cosmetic / shoe / jewelry / packaged-good)
- Key surfaces to highlight
- Rotation speed (slow luxury / medium hero / fast e-com)
- Background (white seamless / dark studio / lifestyle)
- **Cleanest possible product photo** (mandatory)

**Recommended params**: `duration: 8–15`, `aspect_ratio: "1:1"` e-com or `"16:9"` web hero, `resolution: "1080p"`.

**Sample request**: "10-second luxury watch turntable on a dark background, slow rotation, halo light flare, here's the product photo."

**Gotchas**:
- Without a `start_image`, expect material drift. Always upload the product.
- Rotation pacing: 10–15s/rev for luxury, 5–8s for tech, 2–4s for fashion drops.

---

### 10. `ai-ad-lab-seedance-music-video`

**What it's for**: Music videos — beat-synced visuals, performance shots, lyric clips, EDM visualizers, narrative MVs.

**Auto-load triggers**: music video, lyric video, beat sync, music visualization, performance video, concert visual, song video, beat drop visual, "video for this track."

**What to provide**:
- Song genre (hip-hop / pop / rock / EDM / R&B / indie / classical)
- Mode: performance vs narrative vs visualizer
- Artist look
- **The track itself** (audio file or reference) — this is the primary input

**Recommended params**: `duration: 8–15` (one hook segment), `aspect_ratio: "9:16"` for TikTok/Reels lyric clips or `"16:9"` for YT music video, `resolution: "1080p"`, `genre` matching mood.

**Sample request**: "8-second hip-hop performance hook for my track, dark warehouse vibe, here's the audio file."

**Gotchas**:
- Audio is the critical reference. Without it, beat sync is impossible.
- For full music videos (>15s), generate hook → verse → chorus segments separately.

---

### 11. `ai-ad-lab-seedance-social-hook`

**What it's for**: Viral scroll-stoppers for TikTok / Reels / Shorts. Optimized for first-2-seconds completion-rate signals.

**Auto-load triggers**: social media video, TikTok, Instagram Reels, YouTube Shorts, viral video, hook, scroll-stopper, short-form, trending, "make something that gets views."

**What to provide**:
- Hook category (visual shock / curiosity gap / emotional / pattern interrupt / direct address)
- Creator type (talking-head / hands-only / lifestyle / B-roll)
- Payoff (transformation / reveal / punchline / lesson)
- Trending sound or original VO

**Recommended params**: `duration: 8–14`, `aspect_ratio: "9:16"` (mandatory), `resolution: "1080p"`, `genre: "auto"` / `"comedy"` / `"drama"`.

**Sample request**: "Satisfying transformation hook for TikTok — dirty-shoe-to-clean reveal, ASMR scrubbing audio, text 'WATCH WHAT HAPPENS' at 1.2s."

**Gotchas**:
- Always lock to `9:16`. Other aspect ratios fail on TikTok/Reels.
- The first 2 seconds are everything. Don't waste them on intros, brand mentions, or setup beyond the hook.

---

### 12. `ai-ad-lab-seedance-brand-story`

**What it's for**: Brand narrative — origin stories, mission films, founder stories, culture videos, anthems.

**Auto-load triggers**: brand story, brand video, company story, origin story, about us, mission video, brand film, brand anthem, corporate video, company culture, founder story, brand narrative.

**What to provide**:
- Brand name
- Story type (origin / mission / founder / culture / customer-impact)
- Emotional register (inspirational / warm / bold / calm / playful / serious)
- Key visual metaphor
- Optional: founder photos, existing brand footage, voiceover

**Recommended params**: `duration: 12–15` per segment, `aspect_ratio: "16:9"` or `"21:9"` cinematic, `resolution: "1080p"`, `genre: "drama"`.

**Sample request**: "Tell our startup origin story — two founders met in a coffee shop and built a SaaS, warm/nostalgic register, 15-second opening segment."

**Gotchas**:
- Brand films are usually >15s. Plan for 2–3 segments stitched in post.
- Avoid over-stylizing. "Authenticity" is the core — real humans, real environments, real emotion.

---

### 13. `ai-ad-lab-seedance-fashion-lookbook`

**What it's for**: Fashion videos — lookbooks, model walks, outfit reveals, fabric showcases, brand campaigns.

**Auto-load triggers**: fashion video, lookbook, model showcase, outfit, style guide, fashion campaign, runway, streetwear, OOTD, fashion film, "show off this outfit."

**What to provide**:
- Outfit description (garment, fit, fabric, color)
- Model direction (power-walk / contemplative / strut / pose)
- Location (studio / street / nature / architectural)
- Brand vibe (minimalist / luxury / streetwear / editorial)
- Optional: model + outfit reference photo

**Recommended params**: `duration: 8–15`, `aspect_ratio: "9:16"` (Reels/TikTok) / `"1:1"` (IG feed) / `"16:9"` (campaign), `resolution: "1080p"`, `genre: "drama"` for high-fashion / `"auto"` editorial.

**Sample request**: "15-second editorial fashion film, oversized linen shirt, white minimalist studio, contemplative slow-paced model direction."

**Gotchas**:
- Specify the fabric — it changes how the camera/lighting plan works (silk needs slow-mo flow, denim needs texture macro).
- Model attitude matters more than the model's face — pick a direction style explicitly.

---

### 14. `ai-ad-lab-seedance-food-beverage`

**What it's for**: Food and drink videos — restaurant promos, recipe content, ASMR, cocktail rituals, beverage ads.

**Auto-load triggers**: food video, recipe, cooking, restaurant, beverage, food ad, food ASMR, menu, café, cocktail, food photography, mukbang.

**What to provide**:
- Dish or drink type
- The "money shot" (cheese pull / pour / cut / sizzle / scoop / drizzle)
- Styling (rustic / minimalist / luxury)
- Platform
- Hero photo of the dish

**Recommended params**: `duration: 6–12`, `aspect_ratio: "9:16"` TikTok / `"1:1"` IG / `"16:9"` restaurant promo, `resolution: "1080p"`.

**Sample request**: "10-second upscale cocktail bar Old Fashioned pour, moody warm tungsten lighting, ice-clink ASMR + faint jazz."

**Gotchas**:
- The money shot is the whole video. Pick exactly one and build everything around it.
- Steam, condensation, and oil drizzle need backlight to read on camera — specify it.

---

### 15. `ai-ad-lab-seedance-real-estate`

**What it's for**: Property tours, architecture, interior design showcases, luxury listings.

**Auto-load triggers**: real estate, property, house, apartment, architecture, interior design, home tour, listing video, property marketing, virtual tour, building, construction, renovation, home staging.

**What to provide**:
- Property type (luxury home / urban condo / modern build / historic / commercial)
- Key selling points (view / kitchen / pool / location / craftsmanship)
- Tone (luxury aspirational / family-friendly / urban modern)
- 5–10 reference photos: exterior, key rooms, view, outdoor

**Recommended params**: `duration: 12–15` per segment, `aspect_ratio: "16:9"` MLS / `"21:9"` luxury cinematic / `"9:16"` Reels, `resolution: "1080p"`, `genre: "drama"`.

**Sample request**: "Luxury waterfront home opening segment — drone-aerial reveal, golden-hour, 12 seconds. Here are 5 photos: exterior, foyer, great room, kitchen, ocean view."

**Gotchas**:
- Full property tours need multiple segments. Plan: opening (drone + entry), interior tour, outdoor + twilight close.
- Twilight transitions are great but they need a `end_image` of the lit-up exterior to land.

---

## When two skills could fit — disambiguation rules

| Situation | Pick |
|---|---|
| "Fashion ad for TikTok" | `fashion-lookbook` (more specific category vocab) over `social-hook` |
| "Product video for my Shopify" | `ecommerce-ad` if it's a full ad with price/CTA, `product-360` if it's just a hero spin |
| "Brand video for our startup" | `brand-story` if narrative; `motion-design-ad` if SaaS feature focus |
| "Music video clip for IG" | `music-video` (track-driven) — `social-hook` only if no track |
| "Cinematic anime fight" | `anime-action` over `fight-scenes` (anime aesthetics dominate) |
| "Animated explainer with characters" | `cartoon` for 2D; `3d-cgi` for rendered |
| "Cocktail ad for a bar" | `food-beverage` over `ecommerce-ad` |
| "Real estate Reel" | `real-estate` over `social-hook` |

---

## Common errors and how to fix them

| Symptom | Cause | Fix |
|---|---|---|
| Job rejected: invalid duration | Asked for >15s or non-integer | Clamp to 4–15 integer; split longer pieces |
| Job rejected: invalid aspect ratio | Used a ratio not in the list | Use one of `auto / 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16` |
| Color/material drifts on product | No `start_image` provided | Upload a clean product photo and supply it as `start_image` |
| Beat sync looks random in music video | No audio reference uploaded | Upload the track as `audio` role |
| Generation never finishes | Polling didn't continue | Keep calling `job_display` every 60–90s; some jobs take 2–3 minutes |
| Audio is silent | Tried to set `generate_audio: true` | Remove that param. Provide a music/VO reference via `medias` audio role |
| Comic animation misreads order | Reading order not specified | Always declare LTR / RTL / vertical |
| Fashion fabric doesn't move right | Fabric type not specified | Name the fabric (silk / denim / leather / chiffon); each has a different motion language |

---

## Recipe: full property tour from one photo set

User has 8 photos of a luxury home and wants a 36-second tour.

```
Segment 1 (15s, opening)
  - Skill: real-estate
  - Hook: drone-aerial-swoop
  - Refs: exterior → start_image, foyer → image, view → end_image
  - Params: duration 15, 21:9, drama

Segment 2 (15s, interior tour)
  - Skill: real-estate
  - Hook: window-view-hero
  - Refs: kitchen → image, primary suite → image, view → end_image
  - Params: duration 15, 21:9, drama

Segment 3 (6s, twilight close)
  - Skill: real-estate
  - Hook: day-to-night
  - Refs: pool → start_image, twilight exterior → end_image
  - Params: duration 6, 21:9, drama

Stitch in post (CapCut, Premiere, DaVinci) with cross-dissolves.
```

---

## Recipe: e-commerce ad → 360 hero → social cut from one product

```
1. ai-ad-lab-seedance-product-360 → 10s hero turntable, 1:1, white seamless
2. ai-ad-lab-seedance-ecommerce-ad → 15s full ad with CTA, 9:16, lifestyle
3. ai-ad-lab-seedance-social-hook → 8s scroll-stopping cutdown for TikTok, 9:16, with trending audio

All three reuse the same product photo (uploaded once, UUID reused as medias[].value).
```

---

## Patterns to remember

- **The first 2 seconds are sacred.** Every skill has a hook framework. Use it.
- **Reference images are the most important input** for any skill where consistency matters (product, comic, fashion, brand-story founders, real-estate properties).
- **Audio is a reference**, not a generation flag. Upload it as `medias[role: audio]`.
- **15s is the ceiling.** Plan for segments if you need longer.
- **`mode: "std"` for hero output, `mode: "fast"` only for iteration.**
- **`9:16` for everything mobile-first.** TikTok, Reels, Shorts, vertical billboards.
- **Polling is async.** Don't block. Tell the user generation is in progress and check `job_display` periodically.

---

## File locations

```
~/.claude/skills/
├── ai-ad-lab-seedance-INDEX.md          ← table-of-contents view
├── ai-ad-lab-seedance-USAGE.md          ← this file
├── ai-ad-lab-seedance-cinematic/SKILL.md
├── ai-ad-lab-seedance-3d-cgi/SKILL.md
├── ai-ad-lab-seedance-cartoon/SKILL.md
├── ai-ad-lab-seedance-comic-to-video/SKILL.md
├── ai-ad-lab-seedance-fight-scenes/SKILL.md
├── ai-ad-lab-seedance-motion-design-ad/SKILL.md
├── ai-ad-lab-seedance-ecommerce-ad/SKILL.md
├── ai-ad-lab-seedance-anime-action/SKILL.md
├── ai-ad-lab-seedance-product-360/SKILL.md
├── ai-ad-lab-seedance-music-video/SKILL.md
├── ai-ad-lab-seedance-social-hook/SKILL.md
├── ai-ad-lab-seedance-brand-story/SKILL.md
├── ai-ad-lab-seedance-fashion-lookbook/SKILL.md
├── ai-ad-lab-seedance-food-beverage/SKILL.md
└── ai-ad-lab-seedance-real-estate/SKILL.md
```

To use this doc as project context: copy it into your repo's docs/ folder, or paste it into a Claude project's "knowledge" / system prompt.
