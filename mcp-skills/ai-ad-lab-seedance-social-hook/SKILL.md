---
name: ai-ad-lab-seedance-social-hook
description: Generate viral social-media hook video for TikTok, Instagram Reels, and YouTube Shorts via Higgsfield Seedance 2.0. Use whenever the user wants a scroll-stopper, viral short-form, attention-grabbing opener, TikTok content, Reels, Shorts, FYP-targeted video, or any social-optimized clip. Auto-load on requests like "make something that gets views", "viral content", "scroll-stopping", or "TikTok hook".
---

# Seedance 2.0 — Viral Social Hook Generator

Generate scroll-stopping short-form video optimized for TikTok / Reels / Shorts. The first 2 seconds determine completion rate — this skill prioritizes pattern interrupts, curiosity gaps, and direct-address hooks.

## Verified model spec (`seedance_2_0`)

- 4–15s (most viral hooks live in 6–12s)
- Aspect ratio: **`9:16` is mandatory** for TikTok / Reels / Shorts
- Resolution: 1080p
- Media roles: `start_image` (creator face / opening frame), `audio` (trending sound / VO), `image` (text overlay reference)
- `genre`: `auto` / `comedy` for humor / `drama` for emotional

## Generation workflow

1. **Brief intake.** Ask: hook category (visual shock / curiosity gap / emotional / pattern interrupt / direct address), creator type (talking-head / hands-only / lifestyle / B-roll), payoff (transformation / reveal / punchline / lesson), trending sound or original VO, content niche. Default 12s, 9:16, 1080p.
2. **Upload references.** Creator photo → `start_image`. Trending audio → `audio`.
3. **Call `generate_video`** with `aspect_ratio: "9:16"` and `genre` matching tone.
4. **Poll `job_display`** every 60–90s.

## The 2-second hook framework — 27 patterns by category

### Visual shock
- **Impossible scale** — "Person standing next to a MASSIVE [object] that should be tiny."
- **Impossible physics** — "Person or object defying gravity."
- **Color explosion** — "Desaturated gray palette; at exactly 1.5s, color floods the frame."
- **Unexpected reveal** — "Tight framing obscures what's occurring until last frame."
- **Extreme macro zoom** — "Open with macro: texture, pores, weave, droplets — unrecognizable."
- **Split-screen transformation** — "Left: messy/undesirable. Right: finished/desirable."
- **Freeze-frame break** — "Subject frozen, then suddenly unfreezes into fast motion."

### Curiosity gap
- **Half-reveal** — "Frame shows incomplete action; the crucial detail is off-screen."
- **Wait-for-it setup** — "Verbal or visual setup that demands continuation."
- **Before/after tease** — "Open with the shocking 'after' image first."
- **Ladder reveal** — "Each cut reveals a little more, building toward a punchline."
- **Misdirection** — "Set up one expectation, deliver something completely different."

### Emotional trigger
- **Cute overload** — "Baby animal, tiny object, gentle expression, innocent action."
- **Fear / tension** — "Unsettling visual, sudden sound, or dangerous setup."
- **Awe / wonder** — "Vast landscape, intricate detail, cosmic scale."
- **Humor / absurdity** — "Funny premise, joke setup, absurd visual."
- **Inspiration / aspiration** — "Person achieving goal, transformation complete."
- **Shock / disgust (mild)** — "Jarring or gross — but not harmful — visual."

### Pattern interrupt
- **Reverse motion** — "Recognizable action filmed forward, played backward at 1× or 2×."
- **Glitch effect** — "Pixel displacement, color separation, frame duplication, distortion."
- **Negative space break** — "Subject centered, then quick cut to subject in unexpected position."
- **Audio jump** — "Visual suggests one audio; actual audio is completely different."
- **Rapid cuts** — "First 2s contain 4–8 quick cuts of different moments."
- **Focus shift** — "Camera focused on foreground, then quickly shifts to background object."

### Direct address
- **Camera look** — "Character makes direct eye contact, breaks the fourth wall."
- **Direct question** — "'Wanna know why?' / 'Have you ever...?'"
- **On-screen text command** — "Bold text: 'WAIT', 'LOOK', 'WATCH THIS'."

## Social-hook vocabulary

Scroll-stopper, pattern interrupt, curiosity gap, completion rate, retention curve, two-second gate, hook confirmation, visual shock, color explosion, text overlay motion, CapCut-friendly, FYP signal, trending audio, voiceover authenticity, hook-to-body transition, viewer commitment moment, conversion hook, on-screen text animation, high-contrast text, hashtag strategy, comment-bait, duet-bait, stitch-bait, POV format, ASMR hook, misdirection reveal.

## Text overlay strategy

- Font: bold sans-serif, white with black outline (or yellow for hook)
- Size: large (15–25% of frame height for hook text)
- Animation: pop-in scale + slight tilt
- Position: upper-third (avoid TikTok caption area at bottom)
- Timing: appears at 0.4–0.8s, holds 1.2s, exits with the hook beat

## Audio strategy

- Trending audio sync: hook visual cuts must match audio beats
- Original VO: punchy 5–7 word opener at 0.3s
- ASMR: synchronized to a tactile beat (scrubbing, pouring, crunching)
- Silence-then-impact: 0.8s silence then sudden audio = primal attention grab

## Master prompt template

```
[HOOK — 0–2s]
<exactly one hook from list, with concrete visual>

[ON-SCREEN TEXT @ 0.4–0.8s]
"<5–7 word hook text>"

[BODY — 2–10s]
Beat-by-beat payoff matching the hook's promise

[VISUAL TRANSFORMATION ARC]
<before> → <during> → <after>

[CTA / RETENTION ENDING]
<comment-bait question / "Wait for it" loop / "Part 2 coming">

[AUDIO]
<trending audio reference @audio / original VO / ASMR>

[OUTPUT]
Duration <6–14s> · aspect 9:16 · 1080p
```

## Example invocations

**User:** "Make me a satisfying transformation hook for TikTok — dirty-shoe-to-clean"

Prompt: extreme-macro-zoom hook on grimy shoe surface (unrecognizable) → on-screen text "THIS IS DISGUSTING" at 0.5s → quick zoom-out reveals stained sneaker → text "WATCH WHAT HAPPENS" at 1.2s → 2× speed scrubbing → reveal brilliantly white at 1.8s → creator's delighted reaction face. ASMR scrubbing audio + tension music sting. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 12, aspect_ratio: "9:16", resolution: "1080p",
  mode: "std", genre: "auto"
}})
```
Poll `job_display`.

**User:** "POV reveal hook — 'wait for it' style"

Prompt: half-reveal hook → text "WAIT FOR IT" at 0.5s → ladder reveal across 6s → punchline at 8s → loop-tease text "comment what happens next". `generate_video` `duration: 10`, `aspect_ratio: "9:16"`. Poll.
