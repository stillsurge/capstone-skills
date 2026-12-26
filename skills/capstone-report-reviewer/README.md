# Capstone Report Reviewer

Review your report against an engineering evidence chain — with an offline consistency checker.

Part of the **Capstone Mentor suite** for engineering students (embedded / electronics / mechatronics / IoT). This package also works standalone.

## What it does

Six-chapter evidence-chain review, three-layer component justification, customizable test tables, three-place spec consistency, originality self-check and AI-disclosure rules, backed by `scripts/thesis_check.py` (`.docx` / `.md` / `.txt` parser in pure stdlib).

## Scope & Boundaries

We coach structure, timing, questions and consistency — **we never ghostwrite assessed prose, never fabricate data or references, and never promise a passing grade**. Your institution's AI policy tier (Prohibited / Allowed-with-disclosure / Encouraged) and official template always govern.

## Requirements

Python 3.8+ standard library only for `scripts/thesis_check.py`. No `python-docx`, API keys or network needed. Parses `.docx`, not `.pdf`.

## Install

The zip is **flat** (`SKILL.md` at the archive root). Unzip it into a dedicated folder inside your agent's skills directory:

```bash
unzip capstone-report-reviewer-1.4.0.zip -d <skills-root>/capstone-report-reviewer/
```

For example `<skills-root>` can be `~/.claude/skills` or your agent's configured skills folder. Restart the session so the loader picks up `<skills-root>/capstone-report-reviewer/SKILL.md`.

## Self-Test & Real Output Examples

Run from the unzipped skill folder:

Command:

```bash
python scripts/thesis_check.py --demo --lang en
```

Real output (exit code 0):

```text
# Capstone Report Offline Check Report

## File: examples/demo_thesis_en.md
### [1] Cross-section specification consistency
- [INFO][SPEC_INFO] Metric distribution (INFO for manual review, not an error): accuracy/error = ±0.5℃ (found in abstract/spec/test; design targets vs measured values shown for comparison)
- [INFO][SPEC_INFO] Metric distribution (INFO for manual review, not an error): response time = 2.1s (found in abstract/test; design targets vs measured values shown for comparison)
- [INFO][SPEC_INFO] Metric distribution (INFO for manual review, not an error): temperature range = 0.0-80.0℃ (found in spec; design targets vs measured values shown for comparison)
### [2] Figure/table and citation numbering
- [INFO][XREF_INFO] Figure/table numbering overview: 2 figure caption(s), 2 distinct in-text reference(s)
- [INFO][XREF_INFO] Figure/table numbering overview: 1 table caption(s), 1 distinct in-text reference(s)
### [3] Reference format & placeholders (authenticity still yours to verify)
- [INFO][REF_INFO] Reference overview: 2 entries (style rule: ieee)
### [4] Chapter structure outline
- [INFO][TPL_INFO] Template comparison overview: Design and Implementation of a Dormitory Electrical Safety Outlet / 1 Introduction / 2 System Design and Specifications / 3 Hardware Design / 4 Software Design / 5 Testing and Results / 6 Conclusion
... (3 more lines, full run prints all)
```

Command:

```bash
python tests/test_thesis_check.py
```

Real output (exit code 0):

```text

```

## Capabilities (能力一览)

| Capability | Entry point |
|---|---|
| 六章工程证据链审查与逐章框架 | `SKILL.md` + `references/chapter-by-chapter-framework.md` |
| 离线一致性与版面核查 | `scripts/thesis_check.py`（指标/图表/文献格式、Word 自动编号与折行合并、引用顺序；可选 `--checks layout` 版面与图表对象检查，手册见 `references/offline-report-checker-manual.md`） |
| Traceability & scope baseline | `scripts/trace_check.py` (7-column Must/Won't target vs measured checker; `SCOPE_CREEP_MUST`) plus `--style apa/harvard` and `.tex` + `--bib` support (manual: `references/traceability-matrix-manual.md`) |
| 随包回归测试 | `tests/test_thesis_check.py`（11 项） |

## Companion Skills

`capstone-topic-advisor` (topic/BOM) · `capstone-proposal-coach` (proposal) · `capstone-report-reviewer` (report) · `capstone-presentation-coach` (slides) · `capstone-viva-prep` (oral drill). Ignore any skill not installed.

## Version History (版本记录 / CHANGELOG)

- **1.2.0** — 1.2.0: added `thesis_check.py` offline checker (abstract-vs-testing `SPEC_CONFLICT` FAIL, cross-refs, IEEE/GB-T-7714 rules, `--template`), 11 tests, English demos, unified error table and FAQ; moved long chapter detail into `references/`.
- **1.1.x** — international release line (program-shape variants, ethics/IRB gate, honesty rules).

## 中文使用说明与定位边界

- **定位边界（不用于什么）**：**不代写论文、不编造测试数据、不做降重代改**；脚本只查结构与格式，不代替你核实文献真伪。 本包**不用于**研究生课题评审标准，也**不用于**与嵌入式/电子信息无关的纯文科或纯商业课题。
- **标签体系**：输出带 `[FILL IN: ...]`（需自填）、`[VERIFY: ...]`（需自查）、`[SUPERVISOR: ...]`（需导师确认）三类标签，转写为正文前逐条处理。
- **复核与输出示例**：见上文「Self-Test & Real Output Examples」，所有复核命令与输出均实测可复现；完整输入→输出示例另见 `SKILL.md` 的 Worked Example 与 Quick Start。

## Author & License

Author: fangcun. License: MIT.

| Version | Changes |
|---|---|
| 1.4.0 | Adds metric baseline export in `trace_check.py` (`--export-baseline`) and `--baseline` result checks in `thesis_check.py` (target miss FAIL for Must, drift/missing WARN). |
| 1.3.0 | Adds `trace_check.py`, `repo_check.py` and `stats_chart.py`; `thesis_check.py` gains `--style apa/harvard` and LaTeX `.tex` + `--bib` support. |
