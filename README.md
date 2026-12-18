# AI Literacy for the Modern Workforce

[![Code license: MIT](https://img.shields.io/badge/code-MIT-yellow.svg)](LICENSE)
[![Content license: CC BY-NC-SA 4.0](https://img.shields.io/badge/content-CC_BY--NC--SA_4.0-lightgrey.svg)](licenses/LICENSE-CONTENT)

A four-module interactive learning platform that teaches AI literacy to mid-career knowledge workers. Built as a portfolio piece, it shows end-to-end L&D program development, from needs analysis and instructional design through custom platform engineering and Kirkpatrick evaluation architecture.

Status: closed and archived. The October 2026 update was the last. The course stays live, and this repository is read-only.

Live: [ritchot.me/courses/ai-literacy](https://ritchot.me/courses/ai-literacy/)

For reviewers: the [needs analysis](https://ritchot.me/courses/ai-literacy/#/needs-analysis) sets out the business problem and its evidence, the [evaluation framework](https://ritchot.me/courses/ai-literacy/#/evaluation) defines how results are measured at Kirkpatrick Levels 1 to 4 (with a live ROI model), and [behind the build](https://ritchot.me/courses/ai-literacy/#/build) records the learning architecture, budget, timeline, and QA. Open [ritchot.me/courses/ai-literacy/?portfolio=true](https://ritchot.me/courses/ai-literacy/?portfolio=true) to move through every module without the learner gates; the analytics dashboard is then at `/#/dashboard`.

Best viewed on desktop. Mobile is fully functional, but the data dashboards and multi-panel practice activities are designed for larger screens.

## Program structure

The curriculum grew out of my M.Ed. in Education Technology and Instructional Design, where I built a module that teaches AI through one of its mechanics, tokenization, and through the errors that mechanic predicts. The four modules:

| Module | Focus | Sections | Duration |
|--------|-------|----------|----------|
| 1: Why AI Literacy Matters Now | Business case and adoption landscape | 8 | 35–45 min |
| 2: How AI Is Actually Being Used at Work | Real-world task patterns and productivity data | 8 | 45–60 min |
| 3: Understanding How Language Models Work | Tokenization, prediction, attention, steerability | 11 | 50–65 min |
| 4: Evaluating AI Outputs and Working Responsibly | Delegation, prompting, verification, diligence | 10 | 70–105 min |

The program has 37 sections, 12 practice activities numbered P1–P12, 7 downloadable reference items numbered R1–R7, and 16 scenario-based knowledge checks. It takes 230–315 minutes end to end, including the 12-item pre/post assessments at 15–20 minutes each.

## Platform modes

The platform supports two access modes, activated via URL parameter or keyboard shortcut and persisted in localStorage:

- **Learner** (default): sequential section gating, inline sources hidden until the learner turns them on, no dashboard access
- **Portfolio** (`?portfolio=true` or Ctrl/Cmd+Shift+A): free navigation, inline sources shown by default, analytics dashboard at `/#/dashboard` with demo data by default and a live-data toggle

## Research corpus

Content traces to specific findings from:

- Handa et al. (2025) — task-level AI adoption patterns
- Appel, McCrory & Tamkin (2025) — geographic adoption disparities
- Tamkin & McCrory (2025) — productivity gains measurement
- Appel, Massenkoff & McCrory (2026) — Economic Primitives: task complexity, success rates, and the November 2025 adoption wave
- Massenkoff & McCrory (2026) — observed AI exposure and early labor-market evidence
- Handa et al., Dec 2025 — Anthropic Interviewer: professional attitudes and stigma
- Huang et al. (Dec 2025) — How AI Is Transforming Work at Anthropic: what its engineers delegate and what stays human
- WEF Future of Jobs Report (2025) — skill demand projections, employer transformation barriers, AI workforce strategies, and GenAI substitution capacity
- Tinkoff et al., McKinsey (2026) — The state of AI in 2026: enterprise adoption, returns, and impact measurement
- Yee et al., McKinsey Global Institute (2025) — Agents, robots, and us: skill partnerships in the age of AI (United States)
- Johansson et al., McKinsey Global Institute (2026) — Agents, robots, and us: how AI reshapes work and skills in Europe
- Chatterji et al., OpenAI (2026) — How Organizations Use AI: enterprise adoption evidence from ChatGPT
- MIT Ad Hoc Committee (2026) — AI use in teaching, learning, and research training: institutional policy, disclosure, and acceptable-use precedent
- Aubakirova et al., OpenRouter and a16z (2025) — routed-usage telemetry: prompt length, reasoning-model share, programming share
- Evans (2025–2026) — *AI eats the world* slide decks; analyst commentary used for industry framing, with each chart's primary source named in the citation registry
- Ritchot (2025) — Token-Level Abstraction: the WGU capstone module this program grew from
- Dakan & Feller (2025) — Framework for AI Fluency, Version 1.1, as taught in Anthropic's AI Fluency: Framework & Foundations course
- Reuters/UBS (Feb 2023) — ChatGPT's early user-growth estimate
- Bick, Blandin & Deming (NBER 2024) — The Rapid Adoption of Generative AI: workforce adoption survey
- Hsieh et al. (2024) — RULER: effective versus claimed context length
- Modarressi et al. (2025) — NoLiMa: long-context evaluation beyond literal matching
- OpenAI tiktoken documentation — tokenizer reference for Module 3
- Zell & Krizan (2014) — metasynthesis of self-insight into one's own abilities
- Kruger & Dunning (1999) — overestimation by the least skilled
- Gignac & Zajenkowski (2020) — the Dunning–Kruger effect as a statistical artifact
- Svenson (1981) — the better-than-average driver finding
- Barber & Odean (2001) — overconfidence in common stock investment
- Vendor model documentation (Anthropic, OpenAI, Google, 2026) — current model and context-window specifications
- Qwen Team (2025) — Qwen3-8B model card
- Hardman — transfer research and practice-based methods
- Ford, Yelon & Billington (2011); Saks & Belcourt (2006); Saks & Burke (2012) — peer-reviewed evidence on training transfer: the contested 10% figure, decay over a year, and the link between evaluation and transfer
- Phillips & Phillips, ROI Institute (2009) — the ROI Methodology's guiding principles, applied to government training programs

These are the anchor sources; the in-module citation registry and the artifact pages' linked bibliographies extend the set (Lee et al. CHI 2025, Mollick 2012, the Anthropic Economic Index reports, and others).

## License

This project uses a dual license:

- **Code** (`LICENSE`): MIT License
- **Content** (`licenses/LICENSE-CONTENT`): CC BY-NC-SA 4.0

The competency taxonomy is adapted from Anthropic's [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) course (2025, CC BY-NC-SA 4.0; Copyright 2025 Rick Dakan, Joseph Feller, and Anthropic), which teaches the [4D AI Fluency Framework](https://ringling.libguides.com/ai/framework) (Dakan & Feller, 2025, CC BY-NC-ND 4.0). Commercial use of course content requires a separate agreement. Contact michael@ritchot.me.

AI diligence: [DILIGENCE.md](DILIGENCE.md).

## Author

Michael Ritchot — [ritchot.me](https://ritchot.me) — [LinkedIn](https://www.linkedin.com/in/mritchot/) — [X](https://x.com/MichaelRitchot)
