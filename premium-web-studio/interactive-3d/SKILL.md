---
name: interactive-3d
description: Design and implement high-quality interactive 3D product experiences, WebGL hero scenes, scroll-controlled 3D storytelling and product configurators. Use when a website needs a real 3D object or spatial interaction.
---

# Interactive 3D for the Web

## Purpose
Use 3D when it helps visitors inspect, understand, compare or emotionally connect with a product. A 3D scene is not decoration by default.

## Choose the lightest suitable technique
- CSS transforms / SVG: simple depth, layered illustrations and small decorative motion.
- Pre-rendered video or image sequence: fixed cinematic sequences where real-time interaction is unnecessary.
- Three.js: direct WebGL control and custom scenes.
- React Three Fiber: React applications that need reusable interactive Three.js scenes.
- GSAP ScrollTrigger: scroll choreography, pinned sections and controlled camera timelines.
- A dedicated product viewer/configurator: when rotation, variants, materials or part selection are central.

Do not use a heavy WebGL scene for an effect that CSS or a compressed video can achieve better.

## Asset integrity
- Prefer a real, licensed GLB/GLTF model supplied by the user or from a source whose license permits the intended use.
- Do not claim a primitive box, cylinder or generated approximation is a real vehicle/product model.
- Verify model scale, orientation, pivot, materials, texture paths and animation clips.
- If the exact model is unavailable, clearly label the substitute and obtain approval before presenting it as the actual product.
- Keep a visible non-WebGL fallback: high-quality image, poster frame or product summary.

## Experience design
For a product hero:
1. Make the product the visual anchor.
2. Introduce it with a short, controlled entrance that does not delay the headline or CTA.
3. Support pointer drag and touch drag where useful.
4. Provide clear reset / inspect / variant controls when the scene offers interaction.
5. Keep product information and purchase/contact actions in semantic HTML, not only inside the canvas.
6. On scroll, use movement to reveal useful product details, not to trap the visitor in an endless animation.

For scroll worlds:
- Keep one persistent renderer and scene where continuity matters.
- Define chapters in data: story beat, camera position, object state, lighting, text, interaction and mobile override.
- Use one normalized, reversible scroll state; scrolling backwards must work.
- Do not teleport objects visibly between scenes.
- Do not hijack native scrolling or make the site unusable without a wheel.

## Performance gates
- Load the 3D runtime and large model only when needed; keep the first meaningful content visible immediately.
- Compress geometry and textures; use sensible texture sizes and modern formats.
- Limit draw calls, lights, shadows, post-processing and particles.
- Pause or render on demand when the scene is idle.
- Avoid permanent 60fps loops when nothing changes.
- Respect device pixel ratio; use adaptive quality and a lower-cost mobile scene.
- Handle WebGL unavailable, context loss and reduced-motion preferences.
- Test on a real phone/tablet when possible.

## Quality check
Verify:
- model loads without console errors;
- no missing textures or broken paths;
- camera framing works on desktop and mobile;
- touch interaction does not block page scrolling unintentionally;
- CTA and text remain readable over the scene;
- fallback appears if WebGL or the model fails;
- no visible jumps, clipping or accidental clipping through objects.

Never invent a model file, asset URL, license or successful test.
