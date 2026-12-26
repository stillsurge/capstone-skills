# Capstone Viva & Defense Prep

Walk into your viva with ammunition for six question categories — and honesty scripts for the unknowns.

Part of the **Capstone Mentor suite** for engineering students (embedded / electronics / mechatronics / IoT). This package also works standalone.

## What it does

Customizes six question categories from your real topic with three-layer follow-up chains, per-topic specialist banks, program-shape oral formats, committee pressure rounds, concrete 1–5 scoring anchors, re-drill loops and honesty scripts.

## Scope & Boundaries

We coach structure, timing, questions and consistency — **we never ghostwrite assessed prose, never fabricate data or references, and never promise a passing grade**. Your institution's AI policy tier (Prohibited / Allowed-with-disclosure / Encouraged) and official template always govern.

## Requirements

Any AI agent supporting Agent Skills (`SKILL.md`). Pure prompt drill — no Python runtime, API keys or network needed.

## Install

The zip is **flat** (`SKILL.md` at the archive root). Unzip it into a dedicated folder inside your agent's skills directory:

```bash
unzip capstone-viva-prep-1.4.0.zip -d <skills-root>/capstone-viva-prep/
```

For example `<skills-root>` can be `~/.claude/skills` or your agent's configured skills folder. Restart the session so the loader picks up `<skills-root>/capstone-viva-prep/SKILL.md`.

## Self-Test & Real Output Examples

Run from the unzipped skill folder:

Command:

```bash
python scripts/drill_tracker.py --demo --lang en
python -B tests/test_drill_tracker.py
```

Real output of the first command (exit code 0):

```text
# Mock-Defense Re-drill Pool Tracker

- Log file: examples/demo_drill_history.csv

## Current re-drill pool (weakest first): Q2
## Per-question status (3)
- Q1: not in pool | consecutive cleared = 0 | last R5 4/4/5 (avg 4.33)
- Q2: in pool | consecutive cleared = 0 | last R3 2/4/4 (avg 3.33)
- Q3: not in pool | consecutive cleared = 0 | last R2 4/5/4 (avg 4.33)

Summary: pool=1 / WARN 0 / FAIL 0
```

## Capabilities (能力一览)

| Capability | Entry point |
|---|---|
| 六类题库与三层追问链演练 | 对话触发 Drill Mode（一次只问一题） |
| 题型专项题库与通识自查 | `references/specialist-question-bank.md`、`references/fundamentals-self-check.md` |
| 候场 A4 卡片 | `templates/exam-morning-card-template.md` |
| Re-drill pool tracker (exact totals, no 0.5 rounding) | `scripts/drill_tracker.py` + `examples/demo_drill_history.csv` |

## Companion Skills

`capstone-topic-advisor` (topic/BOM) · `capstone-proposal-coach` (proposal) · `capstone-report-reviewer` (report) · `capstone-presentation-coach` (slides) · `capstone-viva-prep` (oral drill). Ignore any skill not installed.

## Version History (版本记录 / CHANGELOG)

- **1.2.0** — 1.2.0: added concrete 1–5 scoring anchors (clear conclusion / solid evidence / no new mines) and two-round >=4 clear rule, Quick Start (one question per turn), unified error table, full drill-loop worked example and FAQ; offloaded specialist bank and profiles to `references/`.
- **1.1.x** — international release line (program-shape variants, ethics/IRB gate, honesty rules).

## 中文使用说明与定位边界

- **定位边界（不用于什么）**：**不代答、不让你背诵 AI 生成的现成答案、不编造数据**；答不上来时先给方向提示，再教诚实话术。 本包**不用于**研究生课题评审标准，也**不用于**与嵌入式/电子信息无关的纯文科或纯商业课题。
- **标签体系**：输出带 `[FILL IN: ...]`（需自填）、`[VERIFY: ...]`（需自查）、`[SUPERVISOR: ...]`（需导师确认）三类标签，转写为正文前逐条处理。
- **复核与输出示例**：见上文「Self-Test & Real Output Examples」，所有复核命令与输出均实测可复现；完整输入→输出示例另见 `SKILL.md` 的 Worked Example 与 Quick Start。

## Author & License

Author: fangcun. License: MIT.

| Version | Changes |
|---|---|
| 1.4.0 | Aligned re-drill and ledger conventions; embedded in mentor end-to-end metric handoff walkthrough. |
| 1.3.0 | `drill_tracker.py` re-drill pool tracker plus `--from-refs` citation familiarity scanner; team cross-questioning and three-stage defense reference added. |
