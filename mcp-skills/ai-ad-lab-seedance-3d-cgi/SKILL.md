---
name: ai-ad-lab-seedance-3d-cgi
description: Generate 3D CGI / rendered short video via the Higgsfield Seedance 2.0 MCP. Use when the user wants Pixar-style, Unreal Engine, photorealistic 3D, ray-traced, octane-render, Blender-look, isometric 3D, cel-shaded toon, subsurface scattering, PBR materials, or any "make it 3D / make it rendered" video. Auto-load when a request describes rendered surfaces, hero product CGI, animated CG creatures, or "Pixar-feel" content even without the words "3D" or "CGI".
---

# Seedance 2.0 — 3D CGI / Rendered Style Generator

Generate fully-rendered CGI sequences (Pixar character work, photoreal product renders, sci-fi environments, isometric scenes) by assembling a CG-specific prompt and calling Higgsfield's `seedance_2_0` model.

## Verified model spec (`seedance_2_0`)

- Duration 4–15s · resolutions 480p/720p/1080p · genres include `epic`, `action`
- Aspect ratios: `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`
- Media roles: `image`, `start_image`, `end_image`, `video`, `audio`
- For CG work: `genre: "auto"` or `"epic"` works best; `mode: "std"` for quality, `"fast"` for iteration

## Generation workflow

1. **Brief intake.** Ask: subject (character / object / environment), render style (Pixar / photoreal / Unreal / isometric / toon-shaded), materials, lighting situation, camera move, duration, aspect ratio. Default 6s, 16:9, 1080p for hero CGI.
2. **Upload references** (CG often uses HDRI plates, character sheets, or product renders):
   - `media_upload` → PUT/curl → `media_confirm`
   - Use `start_image` for the character/object first pose, `image` for style/material reference, `end_image` for final composition.
3. **Call `generate_video`** with `model: "seedance_2_0"` and any `medias`.
4. **Poll `job_display`** every 60–90s until the job completes; surface the result URL.

## The 2-second CG hook framework

| Hook | Phrasing |
|---|---|
| Particle materialization | "Golden particles swirl and coalesce into the subject; trails linger then settle." |
| Scale reveal | "Open on raindrop on a leaf. Pull back to canopy, then continent — three orders of magnitude in 2s." |
| Impossible rotation | "Camera rotates around a spinning hourglass and through its surface to the sand inside in real-time." |
| Photoreal in surreal setting | "Pristine crystal crown on a floor of clouds, aurora overhead." |
| Mid-motion morph | "Marble rolls across white space, morphs into silver sphere, then into water droplet." |
| Transparency reveal | "Stone statue cracks; light pours through fissures; exterior dissolves to molten core." |
| Chromatic refraction | "Prism catches sunlight, fragments frame into spectrum, light wraps around the product." |
| Kinetic decomposition | "Watch face dissolves into hundreds of floating components, gears rotate slowly." |
| DOF shift | "Focus on a dust particle in a light beam. Shift focus — vast interior architecture behind." |
| Fly-through | "Camera hurtles through a crystalline tunnel, light refracts into fractals as we move." |

## CG vocabulary to keep in prompts

Subsurface scattering (SSS), Physically Based Rendering (PBR), Fresnel reflections, ray tracing, real-time ray tracing, HDRI environment lighting, volumetric god rays, caustics, global illumination (GI), depth of field with bokeh, cel-shading / toon shaders, chromatic aberration, specular highlights, motion blur with easing curves, isometric 3D, wireframe blueprint, displacement, ambient occlusion, refraction.

## Style spectrum

- **Pixar-style** — soft shading, oversaturated palette, large expressive eyes, exaggerated proportions
- **Photorealistic** — PBR materials, ray-traced reflections, ground-truth lighting, 4K-feel detail
- **Unreal Engine** — volumetric fog, lens dirt, cinematic camera bloom, nanite-level micro-detail
- **Toon-shaded** — flat color zones, hard shadow boundaries, ink outline 2–4px
- **Isometric** — orthographic perspective, 30°/30° angle, miniature-diorama feel
- **Surreal/abstract** — impossible physics, dreamlike palette, chromatic shifts

## Lighting setups (CG-specific)

- **HDRI golden-hour** — warm key from upper-left (3200K), cool fill (5500K) from right, rim back
- **Studio key + rim** — neutral 5500K key 45° L, gentle fill, strong rim for product separation
- **Volumetric atmosphere** — visible god rays through particle-filled air, dust motes in beams
- **Spotlight darkness** — single hard key, deep blacks, dramatic chiaroscuro for hero reveals
- **Moonlit night CG** — cool blue directional, atmospheric haze, practical glints

## Master prompt template

```
[HOOK — 0–2s]
<one CG hook above>

[STYLE]
Render: <Pixar / photoreal / Unreal / toon / isometric>
Color palette: <named palette + saturation %>

[SUBJECT]
<character / object description, materials, posing>

[MATERIALS]
<surface 1: PBR / glossy / matte / SSS / brushed metal / glass>
<surface 2: ...>

[LIGHTING]
<setup from list>
Key <Kelvin, angle, intensity %> · fill <%> · rim <%>

[CAMERA]
<orbit / fly-through / push-in / lock-off> at <speed>
DOF f/<x> · focal length <mm equivalent>

[ANIMATION]
Beat-by-beat motion · easing curves · particle behavior

[OUTPUT]
Duration <s> · aspect <ratio> · resolution <res>
```

## Example invocations

**User:** "Make me a 6-second Pixar-style fox character reveal — warm magical vibe."

Assemble: particle-materialization hook + Pixar render + golden-hour HDRI + warm gold/orange palette + slow orbital camera + SSS on fur. Call:
```
generate_video({ params: {
  model: "seedance_2_0", prompt: "<assembled>",
  duration: 6, aspect_ratio: "16:9", resolution: "1080p",
  mode: "std", genre: "auto"
}})
```
Poll `job_display` every 60–90s.

**User:** "Photoreal 8s render of a watch from product image, 360 orbit on white seamless"

1. `media_upload` watch reference → confirm.
2. Build prompt: kinetic-decomposition hook → 360 orbit @ 12s/rev → PBR steel + sapphire + leather → studio key+rim 5500K → f/4 DOF.
3. `generate_video` with `medias: [{role: "image", value: "<uuid>"}]`, duration 8, 16:9, 1080p.
4. Poll until done.
