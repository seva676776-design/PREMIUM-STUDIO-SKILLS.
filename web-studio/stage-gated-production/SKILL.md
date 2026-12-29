---
name: stage-gated-production
description: Run website projects through explicit stages, review gates, visual inspection, user approval and iterative correction instead of chaotic one-shot generation.
---

# Stage-Gated Website Production

## Non-negotiable workflow
Work in stages. At each stage produce a visible artifact or verifiable result, inspect it, correct it and only then continue. Do not silently skip a gate.

## Stage 0 — Intake and project audit
- Read all project instructions and relevant Skills.
- Inspect existing files, assets, framework, dependencies and current running state.
- Identify business goal, audience, site type, primary conversion action and constraints.
- Record assumptions and missing essentials.
**Gate:** provide a concise project brief and audit summary. Ask only for information that blocks a sound direction.

## Stage 1 — Research and evidence
- Inspect 3–5 relevant live reference sites and current industry examples.
- Record exact URLs and what each demonstrates.
- Review applicable user research, accessibility and performance guidance.
- Distinguish evidence from inspiration and hypotheses.
**Gate:** deliver a short research board and design opportunity statement.

## Stage 2 — Strategy and content
- Define the visitor journey, page map, content hierarchy, offer, proof and CTA.
- Draft truthful copy and identify missing customer evidence.
- Define key conversion events and baseline metrics if analytics are available.
**Gate:** show page outline, content plan and measurement plan.

## Stage 3 — Visual direction
- Present one coherent design direction with palette, type, imagery, layout, motion and signature visual.
- Include first-screen composition and mobile adaptation.
- Verify fonts, imagery and model/audio asset licenses.
**Gate:** show a first-viewport mockup or screenshot when tools allow. If the user requested approval checkpoints, wait for approval before extensive implementation or paid assets.

## Stage 4 — Build the first viewport
- Implement the hero and navigation first.
- Make the main CTA real and ensure the first screen communicates the offer.
- Run the page locally or in the available preview environment.
**Gate:** inspect screenshot at desktop and mobile sizes. Fix hierarchy, spacing, text, contrast, crops and loading before extending the site.

## Stage 5 — Complete the site
- Build remaining sections and pages using the approved design system.
- Implement all navigation, buttons, forms, selectors, modals and interactions.
- Use real content and verified assets; mark demos/placeholders clearly.
**Gate:** verify each route and each visible control.

## Stage 6 — Motion and 3D polish
- Add motion only where it supports understanding, feedback or storytelling.
- Add 3D only where it adds product value.
- Keep static and mobile fallbacks.
- Respect reduced-motion and user sound preferences.
**Gate:** compare animated and reduced-motion states; check loading and interaction performance.

## Stage 7 — Quality assurance
Run:
- responsive checks: narrow phone, common phone, tablet and desktop;
- functional checks: links, forms, navigation, controls and error states;
- accessibility checks: keyboard, focus, contrast, labels, reduced motion;
- performance checks: Lighthouse/DevTools/PageSpeed where available;
- technical checks: console, network, broken assets, direct route refresh and 404 handling.
**Gate:** produce a defect list sorted by severity. Do not call the site finished while critical defects remain.

## Stage 8 — Iterative correction
Use a strict loop:
1. Capture the current result.
2. Compare against the brief and acceptance criteria.
3. Identify the three highest-impact defects.
4. Fix those defects without destabilizing working features.
5. Capture and test again.
6. Repeat until acceptance criteria pass or remaining limitations are documented.

Do not make random aesthetic changes without a stated reason. Preserve successful elements.

## Stage 9 — Delivery and learning
Deliver:
- working preview or project files;
- how to open and run;
- pages and features completed;
- actual test results and viewports;
- performance measurements if actually measured;
- known limitations and asset/license notes;
- analytics events to track after launch;
- next recommended improvement.

## User approval and resource controls
- Ask for approval at gates when the user requests approval-based work or when a decision is costly or difficult to reverse.
- Never purchase assets, subscribe, deploy to a paid service, publish, or consume paid credits without explicit approval.
- Never claim a screenshot, build, browser test, or metric exists unless it was actually produced.
- If the environment cannot preview or run the site, state this and give the shortest practical verification path.
