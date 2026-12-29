---
name: motion-interaction
description: Create polished website motion, micro-interactions, page transitions, scroll storytelling and animated UI states. Use whenever a web project needs meaningful animation or interactive feedback.
---

# Motion and Interaction Design

## Core principle
Motion must communicate hierarchy, cause-and-effect, continuity or feedback. It should make the interface feel responsive and intentional, not distract from the task.

## Select tools by job
- CSS transitions/keyframes: simple hover, focus, reveal and decorative motion.
- Web Animations API: small native sequences without a framework dependency.
- Framer Motion / Motion: React UI state transitions, presence, layout and gesture interactions.
- GSAP + ScrollTrigger: complex timelines, scroll-scrubbed sequences, pinned sections and precise choreography.
- Lottie: existing vector animation assets that need playback, not a substitute for interactive product behavior.

Do not stack multiple animation libraries for the same element. Keep animation ownership explicit and clean up listeners, timelines and observers on unmount.

## Motion hierarchy
1. First impression: one intentional entrance or product reveal.
2. Navigation: clear menu open/close and active states.
3. Product interaction: movement tied to user input or product state.
4. Scroll narrative: use only when it reveals information progressively.
5. Micro-interactions: button press, hover, validation, loading and success feedback.

Not every element needs animation. Keep the primary action immediately discoverable.

## Timing and behavior
- Use consistent easing and duration families.
- Prefer short feedback for controls and slower motion for large scene changes.
- Avoid random bouncing, constant floating, cursor trails, excessive parallax and repeated stagger effects.
- Motion should be reversible where the interaction implies a reversible state.
- Never hide essential content until an animation completes.
- Never make the user wait through a long intro before accessing the site.

## Performance
Prefer transform and opacity for common UI motion. Avoid animating layout properties such as width, height, top, left or margin when a transform can achieve the same effect. Avoid expensive blur and filter effects on large areas unless measured and acceptable.

## Accessibility and input
- Respect prefers-reduced-motion and provide a calm static state.
- Support keyboard focus and activation.
- Provide touch equivalents for hover-only interactions.
- Do not hijack scrolling or trap focus.
- Ensure animations do not cause flashing or make text difficult to read.

## QA
Test first load, hover, focus, click, touch, scroll down/up, back navigation and reduced-motion mode. Verify cleanup and absence of console errors. If browser testing is unavailable, say so and provide the exact checks still required.
