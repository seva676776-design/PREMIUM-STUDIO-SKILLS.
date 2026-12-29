# Upstream research audit — ESSENCE video workflow

Дата проверки: 27 декабря 2026.

Этот документ фиксирует источники, из которых были взяты общие инженерные практики. Тексты upstream Skills не копировались целиком; правила переформулированы и адаптированы под ESSENCE, iPad-first и проверяемую доступность инструментов.

## 1. HyperFrames — основной технический ориентир
Repository: https://github.com/heygen-com/hyperframes
License: Apache-2.0.
What is useful:
- HTML/CSS/JavaScript as editable video composition;
- deterministic frame-by-frame timeline;
- separate scene compositions and reusable components;
- explicit render contract and lint/check;
- preview before delivery render;
- frame inspection and quality review;
- vertical/social-video and character-story references;
- audio tracks and captions as timed media.
Adopted in:
- essence-code-animation-engine;
- essence-one-command-director;
- essence-animation-production.
Important limitation:
- CLI rendering requires a compatible runtime (Node.js and FFmpeg). Browser Studio is a separate hosted product with its own account, plan, AI-credit and export rules. Do not assume its Free browser export is identical to unlimited local export.

## 2. Remotion official Skills
Repository: https://github.com/remotion-dev/skills
License and usage: follow current upstream repository and Remotion licensing/docs.
What is useful:
- reusable React-based video components;
- frame-based timing;
- motion, audio, captions and composition guidance;
- explicit render and inspect loop.
Adopted as an alternative architecture only when a working Node/React/Remotion runtime exists. Not the default for an iPad-only browser workflow.

## 3. Claude Remotion Skill
Repository: https://github.com/haidrrrry/claude-remotion-skill
License: MIT.
What is useful:
- motion choreography rather than flat fades;
- staggered entrances and intentional exits;
- layered backgrounds and foregrounds;
- motion presets and design tokens;
- mandatory render → inspect → fix → re-render loop.
Adapted conceptually in ESSENCE visual direction and QC; no source files or demo assets copied.

## 4. Awesome Claude Video Skills catalog
Repository: https://github.com/zhuyansen/awesome-claude-video-skills
Purpose: discovery catalog of video-generation/editing skills and frameworks. Its own end-to-end comparisons use Claude Code and a controlled runtime; they are not proof that ordinary Claude Free can render MP4.
Useful conclusion:
- skills improve repeatability and craft, but do not grant an execution environment;
- compare tools by a playable output and QC evidence, not stars alone;
- a skill is valuable when it adds a distinct workflow, style or verifiable quality gate.

## 5. Selection criteria for ESSENCE
A source skill/tool is adopted only if it contributes at least one of:
1. repeatable character/story continuity;
2. deterministic code animation;
3. exact audio/caption timing;
4. efficient reusable scene construction;
5. visual quality control;
6. platform-ready vertical export.

Popularity is a discovery signal, not proof of fit. No third-party skill is assumed installed merely because its repository is referenced here.
