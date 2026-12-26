# Capstone Proposal Coach

Turn a blank proposal page into a plan your supervisor can approve — without crossing academic-integrity lines.

Part of the **Capstone Mentor suite** for engineering students (embedded / electronics / mechatronics / IoT). This package also works standalone.

## What it does

Five coaching modes (outline / route / schedule / refs / ai-statement), backward-planned milestones with acceptance artifacts, zero-fabrication reference search strategies (IEEE Xplore / Google Scholar and China databases CNKI / Wanfang / VIP), proposal-defense prep and AI Use Declaration drafts.

## Scope & Boundaries

We coach structure, timing, questions and consistency — **we never ghostwrite assessed prose, never fabricate data or references, and never promise a passing grade**. Your institution's AI policy tier (Prohibited / Allowed-with-disclosure / Encouraged) and official template always govern.

## Requirements

Any AI agent supporting Agent Skills (`SKILL.md`). Pure prompt skill — no Python runtime, API keys or network needed.

## Install

The zip is **flat** (`SKILL.md` at the archive root). Unzip it into a dedicated folder inside your agent's skills directory:

```bash
unzip capstone-proposal-coach-1.4.0.zip -d <skills-root>/capstone-proposal-coach/
```

For example `<skills-root>` can be `~/.claude/skills` or your agent's configured skills folder. Restart the session so the loader picks up `<skills-root>/capstone-proposal-coach/SKILL.md`.

## Self-Test & Real Output Examples

Run from the unzipped skill folder:

Command:

```bash
python scripts/brief_check.py --demo --lang en
python -B tests/test_brief_check.py
```

Real output of the first command (exit code 0):

```text
# Assignment Brief Requirements & Proposal Coverage Check

- Brief file: demo_brief.md
- Plan file: demo_plan.md

## Hard requirements extracted from brief (5)
- [OK] B1: Students must submit a project proposal by week 3 for supervisor approval. | Numeric constraint: 3 -> Signal found in plan
- [OK] B2: The system shall implement at least 3 core features with a documented architecture design. | Numeric constraint: 3 -> Signal found in plan
- [OK] B3: The final report must be at least 8000 words and cite no fewer than 12 peer-reviewed references. | Numeric constraint: 8000, 12 -> Signal found in plan
- [OK] B4: Students must conduct system testing and evaluation against measurable metrics. -> Signal found in plan
- [OK] B5: Final submission shall include source code and a working prototype demonstration. -> Signal found in plan

- Repeat deliverable names and numeric thresholds from the brief verbatim in your proposal objectives and milestones.
Summary: 5 requirements / 5 with matching signals / 0 potential gap(s) / WARN 0
```

## Capabilities (能力一览)

| Capability | Entry point |
|---|---|
| 五模式开题辅导 | 对话触发 outline / route / schedule / refs / ai-statement |
| 框架骨架模板 | `templates/proposal-framework-template.md` |
| 分模式细则 | `references/proposal-modes-detail.md` |

## Companion Skills

`capstone-topic-advisor` (topic/BOM) · `capstone-proposal-coach` (proposal) · `capstone-report-reviewer` (report) · `capstone-presentation-coach` (slides) · `capstone-viva-prep` (oral drill). Ignore any skill not installed.

## Version History (版本记录 / CHANGELOG)

- **1.2.0** — 1.2.0: added Quick Start, unified error-handling table, complete worked example and FAQ; added CNKI (知网) / Wanfang (万方) / VIP (维普) search guidance and failure-fix pairs; consolidated detail into `references/proposal-modes-detail.md`.
- **1.1.x** — international release line (program-shape variants, ethics/IRB gate, honesty rules).

## 中文使用说明与定位边界

- **定位边界（不用于什么）**：**不代写可提交的开题成品、绝不编造文献条目**（只给检索式并整理你找到的真实文献），提交前须经导师审阅。 本包**不用于**研究生课题评审标准，也**不用于**与嵌入式/电子信息无关的纯文科或纯商业课题。
- **标签体系**：输出带 `[FILL IN: ...]`（需自填）、`[VERIFY: ...]`（需自查）、`[SUPERVISOR: ...]`（需导师确认）三类标签，转写为正文前逐条处理。
- **复核与输出示例**：见上文「Self-Test & Real Output Examples」，所有复核命令与输出均实测可复现；完整输入→输出示例另见 `SKILL.md` 的 Worked Example 与 Quick Start。

## Author & License

Author: fangcun. License: MIT.

| Version | Changes |
|---|---|
| 1.4.0 | `brief_check.py` adds `--ledger` offline four-tier progress risk from CSV/Markdown commitments with evidence checks; bundled ledger demos. |
| 1.3.0 | Adds `scripts/brief_check.py` (assignment brief obligation and numeric-threshold coverage) and scope-baseline reference manual. No longer prompt-only. |
