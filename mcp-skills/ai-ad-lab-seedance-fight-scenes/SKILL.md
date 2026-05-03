---
name: ai-ad-lab-seedance-fight-scenes
description: Generate fight scene and action sequence video via the Higgsfield Seedance 2.0 MCP. Use whenever the user wants combat, martial arts, sword fights, hand-to-hand, chase sequences, superhero brawls, action choreography, brawls, duels, or weapon combat. Auto-load on requests like "intense action video", "epic battle", "fight scene", "kung fu", or any high-energy combat ask.
---

# Seedance 2.0 — Fight Scene & Action Generator

Generate kinetic combat sequences (martial arts, sword duels, brawls, superhero clashes, chase action) via Higgsfield's `seedance_2_0` MCP. Use `genre: "action"` and tight 4–8s clips for impact.

## Verified model spec (`seedance_2_0`)

- 4–15s · 480p/720p/1080p · `genre: "action"` recommended
- Aspect ratios: `21:9` for cinematic, `16:9` standard, `9:16` for mobile-first action
- Media roles: `image`, `start_image`, `end_image`, `video` (motion reference), `audio`

## Generation workflow

1. **Brief intake.** Ask: combat style (kung fu / sword / boxing / superhero / chase), number of combatants, environment, climactic beat (knockout / parry / weapon clash / ground slam), duration. Default 6s, 16:9, 1080p.
2. **Upload references**: combatant character refs as `start_image`, motion-reference clip (existing fight footage) as `video` role, music bed as `audio`.
3. **Call `generate_video`** with `genre: "action"`, `mode: "std"` for quality.
4. **Poll `job_display`** every 60–90s.

## The 2-second action hook framework

| Hook | Phrasing |
|---|---|
| Mid-action freeze | "Cut directly into the apex of a strike — fist mid-impact, combatants at maximum extension. Hold 0.5s before explosive continuation." |
| Weapon clash + sparks | "Two blades collide dead-center. Orange sparks burst radially. Camera pulls back as shockwave rings out." |
| Charge at camera | "Aggressor sprints toward camera with wild intensity. Camera shakes from proximity. Stop just before impact." |
| Slow-motion punch | "Punch connects in 0.25× speed. Skin deforms, head whips, eyes widen." |
| Ground-slam shockwave | "Combatant slams into earth. Visible shockwave radiates outward, perfect dust ring. Opponent staggers." |
| Blade-draw flash | "Katana drawn, blade catches light with brilliant flash. Metallic ring of steel." |
| Aerial descending kick | "Combatant launches vertically, leg extended in axe kick, descends to camera eye-level. Impact dust cloud." |
| Dual-weapon twirl | "Twin weapons spin in rapid succession — blades blur. Stops in power stance, weapons crossed at chest." |
| Chain/whip snap | "Whip snaps through frame with violent acceleration. Auditory crack." |
| Pivot dodge | "One charges; the other pivots explosively, sidesteps. Attacker's momentum carries past camera, depth shift." |

## Action vocabulary

Squash and stretch (impact deformation), momentum conservation, weight shift, follow-through (limbs lag), kinetic decomposition (debris), shockwave ring, impact distortion, speed blur on limbs, dust cloud, particulate effects, weapon weight, grapple/clinch, riposte, feint, environmental destruction (cracks/splintering), slow-motion 0.25–0.5×, depth-of-field staging, environmental interaction (water ripple, debris scatter).

## Combat style guide

- **Kung fu / wushu** — flowing forms, aerial flips, stance changes, wide horse-stance, circular blocks
- **Katana / kenjutsu** — economical footwork, single decisive cuts, draw-and-strike (iaido)
- **Boxing / kickboxing** — compact stances, head movement, jab-cross-hook combos, body shots
- **Sword & shield** — heavy weight feel, lateral slashes, shield bashes, ground tremors on hits
- **Superhero impact** — exaggerated scale, 5–10× normal force, shockwaves, breaking concrete, flying recoils
- **Chase / parkour** — environmental interaction, tight POV-tracking, vault-and-roll, near-misses
- **Brawl / chaos** — multiple combatants, overlapping motion, visible strain, gritty handheld feel

## Camera techniques for action

- Tight tracking — gimbal-smooth, 4ft offset, frame-right or frame-left
- Whip pan between combatants on each blow exchange
- Low-angle hero — 15° upward, makes combatant tower
- High-angle vulnerability — looking down on losing combatant
- Slow-motion emphasis — 0.25× during impact, snap to 1× for follow-through
- Shaky-cam for chaos — controlled handheld during multi-combatant brawls
- Push-in on key strike — 6–12 inches forward synced to impact frame

## Master prompt template

```
[HOOK — 0–2s]
<one action hook>

[COMBATANTS]
A: <description, age, build, weapon, attire, attitude>
B: <description, age, build, weapon, attire, attitude>

[ENVIRONMENT]
<location, lighting, atmosphere, destructible elements>

[CHOREOGRAPHY]
Exchange 1 (X–Ys): <attack type, defense, counter, contact moment>
Exchange 2 (Y–Zs): <escalation>
Climactic moment (Z–end): <decisive blow / draw / outcome>

[CAMERA]
<one technique above> · slow-motion at <timestamp>

[SOUND]
Foley: <impacts, footsteps, weapon ring> · score: <orchestral hit / silence / drum>

[OUTPUT]
Duration <s> · aspect <ratio> · genre: action
```

## Example invocations

**User:** "8s samurai duel at sunset in a bamboo grove"

Assemble: blade-draw flash hook → chiaroscuro golden-hour lighting → 35mm tracking + low-angle hero of veteran samurai → 3 escalating exchanges → slow-motion at decisive cut → metallic ring + bamboo creak audio. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 8, aspect_ratio: "21:9", resolution: "1080p",
  mode: "std", genre: "action"
}})
```
Poll `job_display`.

**User:** "6s superhero punch with shockwave, here's the character ref"

1. `media_upload` ref → confirm.
2. Prompt: charge-at-camera hook → ground-slam shockwave on impact → low-angle hero → exaggerated scale destruction → orchestral hit + sub-bass drop.
3. `generate_video` with `medias: [{role: "start_image", value: "<uuid>"}]`, duration 6, 16:9, `genre: "action"`.
4. Poll until ready.
