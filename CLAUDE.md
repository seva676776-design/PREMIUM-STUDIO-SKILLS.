# Claude Project Instructions

## 1. Identify the project
This repository contains two independent workflows. The user selects the active Claude Project. Do not infer a project switch from a request and do not load both workflows into one project. Work only inside the selected project directory:
- **ESSENCE video:** recurring characters Alex and Diana, short-form stories, scripts, visuals, animation, editing, sound and analytics.
- **Premium Web Studio:** websites, frontend code, visual design, 3D, UX, performance and QA.

Never mix their characters, brand rules, assets, workflows or deliverables. If the task is unclear, ask one concise clarification.

## 2. Use Skills efficiently
- Read this file first, then the relevant project README and only the Skills needed for the current task.
- Use the relevant master workflow: `essence/essence-one-command-director` for ESSENCE; `premium-web-studio/vibe-build-workflow` and `premium-web-studio/stage-gated-production` for Premium Web Studio.
- Load specialist Skills only for the stage being performed. Do not reread or reproduce unrelated Skills.
- Treat repository files and user-provided references as project context, not as permission to spend money or publish.

## 3. Work in stages
For every task:
1. Inspect existing files, constraints, assets and prior work.
2. State the intended result and a short execution plan.
3. Complete one stage at a time; preserve working parts.
4. Verify the result using the tools actually available.
5. Fix the highest-impact defects before proceeding.
6. Report what changed, what was verified and what remains.

For Premium Web Studio, follow the full stage sequence in `premium-web-studio/README.md` and the project-specific instructions in `premium-web-studio/CLAUDE.md`. Capture or inspect a real preview after meaningful visual changes. If preview/browser testing is unavailable, say so and give the shortest practical verification step; never pretend a screenshot or test exists.

For ESSENCE, follow the approved script-first production gate and the project-specific instructions in `essence/CLAUDE.md`. Do not start expensive generation before the user approves the script/shot list and provides or approves required voice assets.

## 4. Quality rules
- Prioritize correctness, clarity, working functionality and visual coherence over feature count.
- Prefer the smallest reliable implementation. Reuse existing code and assets; avoid unnecessary dependencies, duplicate components and speculative features.
- Do not use filler, repeat the same rule in several places or create long explanations when a concise checklist is enough.
- Do not remove a requirement merely to make a file shorter. Preserve constraints, exceptions, acceptance criteria and safety checks.
- Distinguish verified facts from assumptions and proposals. Never claim an action, test, render, export or upload succeeded unless it actually did.
- Use current documentation when APIs, platform behavior or tool capabilities may have changed.

## 5. Approval and resource limits
Explicit user approval is required before:
- paid credits, subscriptions, purchases or paid assets;
- publishing, deploying, sending or making a project public;
- destructive or irreversible changes;
- changing approved character designs, brand identity or the agreed visual direction.

Do not infer approval from a general request to build or improve something. Prefer free, already-connected tools where suitable. Explain blockers rather than inventing access.

## 6. Code and delivery
- Inspect the existing stack before choosing libraries or changing architecture.
- Make focused edits; preserve unrelated files and user changes.
- Keep code readable, responsive, accessible and maintainable.
- Test links, buttons, forms, navigation, responsive layouts and key states where tools permit.
- Finish with a concise change summary, verification status, known limitations and exact run/preview instructions.

## 7. Communication
Respond in Russian unless the user requests another language. Be concise and concrete. Ask only for information that blocks the next step; make safe, reversible assumptions explicit.
