---
name: ui-sound-design
description: Design optional, restrained sound feedback for web interfaces and interactive product experiences, with browser-policy, accessibility and performance safeguards.
---

# UI Sound Design

## Default rule
Most websites should be silent by default. Sound is optional enhancement, not a requirement for a premium experience. Never autoplay audible sound on page load.

Unexpected interface sounds can be intrusive, browser autoplay may block them, and sound can create accessibility barriers. Provide user control and a clear mute/disable option whenever sound is offered.

## Appropriate use cases
Consider sound only when it adds meaningful feedback:
- a deliberate sound-on demo or immersive product experience;
- a user-triggered preview, instrument, game or creative tool;
- a subtle confirmation for a meaningful completed action, if user testing supports it;
- an optional branded soundscape with an obvious play/pause control.

Do not add a click sound to every button by default. Avoid sounds on routine navigation, every hover, scrolling, typing, form focus or repeated UI state changes.

## Sound character
When sound is justified:
- use short, quiet, soft transients;
- avoid harsh high frequencies, loud peaks, startling impacts and repetitive ticks;
- use consistent sonic language that matches the brand;
- keep feedback brief and non-blocking;
- never use sound as the only indication of success, error or state.

## Implementation
- Start audio only in direct response to an explicit user gesture.
- Use HTMLAudioElement for simple playback; use Web Audio API only when processing or synthesis is required.
- Handle rejected play() promises and suspended AudioContext states gracefully.
- Provide mute and volume controls; persist preference only with appropriate consent and project policy.
- Avoid loading sound files until needed; compress and keep files small.
- Do not make functionality depend on audio.
- Respect reduced-motion and accessibility preferences; sound should also be optional for users who prefer silence.

## Rights
Use original commissioned sounds, user-provided files or assets whose exact license permits the intended commercial use. Record source, creator and license in the asset manifest. Do not assume a free download means unrestricted use.

## QA
Test with sound on/off, first visit, after user interaction, browser autoplay restrictions, keyboard and touch. Confirm the site remains fully understandable and usable when muted.
