---
name: responsive-qa
description: Verify website layout, functionality and visual quality across mobile, tablet and desktop. Use before presenting or shipping any website or major frontend change.
---

# Responsive and Functional QA

## Test matrix
At minimum, inspect:
- narrow phone: approximately 360–375 CSS px;
- common phone: approximately 390–430 CSS px;
- tablet: approximately 768–1024 CSS px, including iPad-sized layouts;
- desktop: approximately 1280–1440 CSS px.

Use actual browser screenshots or device emulation where available. Record exact viewports used.

## Visual checks
- no horizontal overflow or clipped content;
- no overlapping text, buttons, menus or images;
- readable type and line lengths;
- sensible image crops and focal points;
- hero composition adapts rather than merely shrinking;
- menus and sticky elements do not cover content;
- 3D scenes reframe for touch devices;
- no large blank areas caused by failed media;
- footer and long-page sections remain aligned.

## Functional checks
Exercise:
- logo and navigation links;
- primary and secondary CTAs;
- menu open/close;
- forms, validation and confirmation;
- product selectors, galleries and 3D controls;
- keyboard navigation and focus return;
- browser back/forward;
- reduced-motion mode;
- error, loading and empty states.

A visible control must have a real action. Remove inert buttons or implement them.

## Technical checks
- inspect console and network errors;
- verify assets and fonts load;
- verify route refresh and direct URL access;
- check 404 and fallback behavior;
- check that no secrets or private keys are exposed in client code.

## Honest reporting
Separate:
- tested and passed;
- tested and failed;
- not tested because the environment/tool was unavailable.

Do not say "fully responsive", "production-ready" or "tested on iPad" unless those checks were actually performed.
