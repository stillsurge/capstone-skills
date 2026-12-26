# Capstone Topic Advisor

Choose a capstone / final-year project topic you can finish, afford, and defend.

Part of the **Capstone Mentor suite** for engineering students (embedded / electronics / mechatronics / IoT). This package also works standalone.

## What it does

Generates 7–10 candidates across Safe / Solid / Standout tiers with full Evaluation Cards, an 8-category prior table, a cliche blacklist with an increment-fix formula, and four modes (recommend / check / compare / budget) plus program-shape calibration and an ethics/IRB gate.

## Scope & Boundaries

We coach structure, timing, questions and consistency — **we never ghostwrite assessed prose, never fabricate data or references, and never promise a passing grade**. Your institution's AI policy tier (Prohibited / Allowed-with-disclosure / Encouraged) and official template always govern.

## Requirements

Python 3.8+ standard library only for `scripts/bom_check.py` (optional — pure chat coaching works without running any script). No API keys, no network access.

## Install

The zip is **flat** (`SKILL.md` at the archive root). Unzip it into a dedicated folder inside your agent's skills directory:

```bash
unzip capstone-topic-advisor-1.4.0.zip -d <skills-root>/capstone-topic-advisor/
```

For example `<skills-root>` can be `~/.claude/skills` or your agent's configured skills folder. Restart the session so the loader picks up `<skills-root>/capstone-topic-advisor/SKILL.md`.

## Self-Test & Real Output Examples

Run from the unzipped skill folder:

Command:

```bash
python scripts/bom_check.py --demo --lang en
```

Real output (exit code 0):

```text
# BOM Budget Range Offline Check Report

## examples/demo_bom_en.md (5 items)
- Core required range: $11.0-19.0 | Full range: $14.0-24.0
- [INFO][BUDGET_OK] Within budget $150.0 (core $11.0-19.0, full $14.0-24.0)

Summary: FAIL 0 / WARN 0 / INFO 1
```

Command:

```bash
python tests/test_bom_check.py
```

Real output (exit code 0):

```text

```

## Capabilities (能力一览)

| Capability | Entry point |
|---|---|
| 三档候选题与四模式辅导 | 对话触发 recommend / check / compare / budget |
| BOM 预算区间离线核算 | `scripts/bom_check.py`（CSV/Markdown 表格；`--reuse` 库存抵扣、`--supply-ma` 电流裕量，手册见 `references/bom-checker-manual.md`） |
| 随包回归测试 | `tests/test_bom_check.py`（6 项） |

## Companion Skills

`capstone-topic-advisor` (topic/BOM) · `capstone-proposal-coach` (proposal) · `capstone-report-reviewer` (report) · `capstone-presentation-coach` (slides) · `capstone-viva-prep` (oral drill). Ignore any skill not installed.

## Version History (版本记录 / CHANGELOG)

- **1.2.0** — 1.2.0: added `bom_check.py` offline BOM checker (`--currency`, zh/en demos, `tests/`), Quick Start, unified error-handling table, worked example and FAQ; moved long mode tables to `references/`; aligned 1.1.1 source with the 1.1.3 package metadata release.
- **1.1.x** — international release line (program-shape variants, ethics/IRB gate, honesty rules).

## 中文使用说明与定位边界

- **定位边界（不用于什么）**：只做选题辅导，**不代写报告/论文、不编造文献与价格、不承诺包过**；最终题目须导师确认。 本包**不用于**研究生课题评审标准，也**不用于**与嵌入式/电子信息无关的纯文科或纯商业课题。
- **标签体系**：输出带 `[FILL IN: ...]`（需自填）、`[VERIFY: ...]`（需自查）、`[SUPERVISOR: ...]`（需导师确认）三类标签，转写为正文前逐条处理。
- **复核与输出示例**：见上文「Self-Test & Real Output Examples」，所有复核命令与输出均实测可复现；完整输入→输出示例另见 `SKILL.md` 的 Worked Example 与 Quick Start。

## Author & License

Author: fangcun. License: MIT.

| Version | Changes |
|---|---|
| 1.4.0 | `bom_check.py` adds `--received` order-arrival checks; optional `Keywords` column and `--export-baseline` feed `--baseline` handoff. |
| 1.3.0 | `bom_check.py` adds `--reuse` inventory deduction and `--supply-ma` current margin checks; non-hardware scoping guidance added. Search title/keywords updated for final year project. |
