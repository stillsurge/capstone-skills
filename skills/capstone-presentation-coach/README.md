# Capstone Presentation Coach

Design a defense deck for examiners who give each slide under 30 seconds — with timed budget checks.

Part of the **Capstone Mentor suite** for engineering students (embedded / electronics / mechatronics / IoT). This package also works standalone.

## What it does

Reviewer-perspective 8–12 slide structure (10-minute default totals 550s leaving a 50s buffer, testing+demo 43.6%), per-topic emphasis, visual and density rules, live-demo anti-failure checklist and backup slides, plus `scripts/deck_check.py` for offline outline checks.

## Scope & Boundaries

We coach structure, timing, questions and consistency — **we never ghostwrite assessed prose, never fabricate data or references, and never promise a passing grade**. Your institution's AI policy tier (Prohibited / Allowed-with-disclosure / Encouraged) and official template always govern.

## Requirements

Python 3.8+ standard library only for `scripts/deck_check.py` (optional). Never produces `.pptx` files.

## Install

The zip is **flat** (`SKILL.md` at the archive root). Unzip it into a dedicated folder inside your agent's skills directory:

```bash
unzip capstone-presentation-coach-1.4.0.zip -d <skills-root>/capstone-presentation-coach/
```

For example `<skills-root>` can be `~/.claude/skills` or your agent's configured skills folder. Restart the session so the loader picks up `<skills-root>/capstone-presentation-coach/SKILL.md`.

## Self-Test & Real Output Examples

Run from the unzipped skill folder:

Command:

```bash
python scripts/deck_check.py --demo --max-words 90 --lang en
```

Real output (exit code 0):

```text
# Defense Deck Outline Offline Check Report

## Outline file: examples/demo_deck_outline_en.md (Slides parsed: 10)
### Time budget
- [INFO][TIME_OK] Total time fits the limit with sufficient buffer: 9m10s / 10m00s (50s buffer)
- [INFO][SHARE_OK] Testing + demo share meets the minimum: 43.6% (4m00s, minimum 35%)
- [INFO][DENSITY_OK] All slides are within bullet and text thresholds

Summary: FAIL 0 / WARN 0 / INFO 3
```

Command:

```bash
python tests/test_deck_check.py
```

Real output (exit code 0):

```text

```

## Capabilities (能力一览)

| Capability | Entry point |
|---|---|
| 10 分钟 550s 标准大纲与按题型侧重 | `SKILL.md` + `templates/defense-deck-outline-template.md` |
| 大纲时长/占比/密度离线核查 | `scripts/deck_check.py`（严格时长格解析、跨页指标冲突 WARN，支持 `--no-demo` 与 `--thesis`） |
| 随包回归测试 | `tests/test_deck_check.py`（10 项） |

## Companion Skills

`capstone-topic-advisor` (topic/BOM) · `capstone-proposal-coach` (proposal) · `capstone-report-reviewer` (report) · `capstone-presentation-coach` (slides) · `capstone-viva-prep` (oral drill). Ignore any skill not installed.

## Version History (版本记录 / CHANGELOG)

- **1.2.0** — 1.2.0: added `deck_check.py` and 10 tests; fixed the old SKILL table (595s, only 5s margin) and template (625s, over 10 min) to 550s with a 50s buffer; added Quick Start, error table, real worked example and FAQ; set English slide guideline to ≤90 words.
- **1.1.x** — international release line (program-shape variants, ethics/IRB gate, honesty rules).

## 中文使用说明与定位边界

- **定位边界（不用于什么）**：**只出大纲、讲稿要点与防翻车预案，不代做 PPT 文件、不编造图表数据**；幻灯片数值必须与报告一致。 本包**不用于**研究生课题评审标准，也**不用于**与嵌入式/电子信息无关的纯文科或纯商业课题。
- **标签体系**：输出带 `[FILL IN: ...]`（需自填）、`[VERIFY: ...]`（需自查）、`[SUPERVISOR: ...]`（需导师确认）三类标签，转写为正文前逐条处理。
- **复核与输出示例**：见上文「Self-Test & Real Output Examples」，所有复核命令与输出均实测可复现；完整输入→输出示例另见 `SKILL.md` 的 Worked Example 与 Quick Start。

## Author & License

Author: fangcun. License: MIT.

| Version | Changes |
|---|---|
| 1.4.0 | `deck_check.py` adds trace `--baseline` cross-check (Must missing/target miss/drift, backup slides included) alongside backup-slide handling. |
| 1.3.0 | `deck_check.py` strict time-column parsing and cross-slide metric conflict warning; poster and recorded demo-video checklists added. |
