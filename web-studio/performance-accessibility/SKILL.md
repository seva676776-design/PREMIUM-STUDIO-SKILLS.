---
name: performance-accessibility
description: Improve web loading speed, responsiveness, stability, accessibility and reduced-motion support. Use for every production website and for performance or WCAG audits.
---

# Web Performance and Accessibility

## Evidence-first workflow
1. If the site can run, measure before changing it. Use browser DevTools, Lighthouse, PageSpeed Insights, axe or equivalent tools when available.
2. Record device, viewport, network conditions and test URL.
3. Prioritize measured user-facing problems; do not present guesses as measured results.
4. Change only the assets or code related to the issue.
5. Re-run the same tests and report before/after results. If field data is not available, say so.

## Core Web Vitals
Use current official definitions and thresholds. As a starting reference, the commonly used "good" thresholds at the 75th percentile are:
- LCP: 2.5 seconds or less.
- INP: 200 milliseconds or less.
- CLS: 0.1 or less.

Do not claim these scores without measurement.

## Loading and asset strategy
- Prioritize the real above-the-fold hero content.
- Set image dimensions or aspect ratios to prevent layout shifts.
- Use responsive images and modern formats where supported.
- Lazy-load below-the-fold images and heavy 3D modules.
- Avoid loading large models, fonts, video and animation libraries before they are needed.
- Subset fonts and use sensible font-display behavior.
- Split code by route or feature where it materially reduces initial work.
- Remove unused packages, duplicate scripts and unnecessary third-party embeds.
- Use caching and compression appropriate to the deployment platform.

## Animation performance
Prefer transform and opacity for common motion. Avoid layout-triggering animations and expensive effects on large surfaces. Pause idle canvas rendering and reduce scene quality on constrained devices.

## Accessibility baseline
Aim for WCAG 2.2 AA:
- semantic HTML and a logical heading hierarchy;
- descriptive links and accessible names for icon-only buttons;
- keyboard access and visible focus;
- sufficient text and control contrast;
- useful alt text, with empty alt for purely decorative images;
- labelled forms and understandable error messages;
- captions or transcripts for meaningful media;
- touch targets with comfortable spacing;
- no keyboard traps;
- reduced-motion support;
- content remains available if animation or WebGL is disabled.

Automated scores are not proof of full conformance. Perform manual keyboard and interaction checks.

## Required output
Report actual test results, tools used, conditions, remaining issues and untested areas. Never invent Lighthouse scores, Core Web Vitals or WCAG compliance.
