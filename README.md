# Capstone Skills for Embedded Engineering

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Install](https://img.shields.io/badge/install-npx%20skills%20add-blue)](https://skills.sh/stillsurge/capstone-skills)

Coaching skills for embedded/Electronic Engineering capstone & final-year projects. English content, built for US (capstone), UK (dissertation/FYP) and EU (bachelor final project) academic systems.

**Coaching only — never ghostwrites.** Every skill enforces academic integrity: zero fabricated references, mandatory AI-use disclosure, and honest-evidence output rules.

> **中文简介**：面向电子信息/嵌入式专业毕业设计的辅导技能集，覆盖美/英/欧三套学制的毕设流程。只教方法、只做审查、绝不代写——强制学术诚信（参考文献零编造、AI 使用声明、证据分级输出）。中国留学生可直接用中文提问，技能内置中文触发词。

## Install

```bash
npx skills add stillsurge/capstone-skills
```

Or install a single skill:

```bash
npx skills add stillsurge/capstone-skills --skill capstone-topic-advisor
```

Claude Code plugin marketplace:

```bash
/plugin marketplace add stillsurge/capstone-skills
/plugin install capstone-skills@capstone-skills
```

Codex plugin marketplace:

```bash
codex plugin marketplace add stillsurge/capstone-skills
codex plugin add capstone-skills@capstone-skills
```

## The Five Skills

| Skill | When to use (example prompt) | What it does |
|---|---|---|
| **capstone-topic-advisor** | *"My budget is ¥150 and I have an STM32 board — give me capstone topic ideas"* | Three-tier ranked topic candidates with difficulty, timeline, BOM and risk; cliche-topic blacklist with increment fixes; recommend / check / compare / budget modes |
| **capstone-proposal-coach** | *"Help me structure my FYP proposal and timeline"* | Proposal section frameworks, system diagram and task split, milestones with acceptance artifacts, zero-fabrication references, AI-declaration draft |
| **capstone-report-reviewer** | *"Review my report's test chapter — is the evidence chain complete?"* | Evidence-chain chapter review, spec consistency, test tables, originality self-check, AI-disclosure rules |
| **capstone-presentation-coach** | *"My defense demo is 8 minutes — how should I allocate slides?"* | Reviewer-perspective 8-12 slide structure scaled to time, demo anti-failure checklist, backup slides |
| **capstone-viva-prep** | *"Drill me on viva questions — my committee will probe the PID tuning"* | Six question categories with follow-up chains, committee simulation, pressure rounds, honesty scripts |

## Design Principles

- **Evidence over claims** — every conclusion carries a tag: verified / check-datasheet / needs-testing / undetermined
- **Increment over cliché** — cliché topics (line-following car, smart trash bin...) are not rejected; students get "classic + one new thing" upgrade paths
- **Honest scope** — each skill states what it does NOT cover; analog-heavy designs are explicitly out of scope

## License

MIT
