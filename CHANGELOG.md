# Changelog

All notable changes to `capstone-skills` are documented here.

## [1.4.3] - 2026-12-29

### Changed

- Sync the five capstone skills from workstation `src/intl` (test-suite alignment in `capstone-report-reviewer`); aggregate plugin metadata bumped to 1.4.3.


## [1.4.2] - 2026-12-28

### Security / Fixed

- `trace_check.py --export-baseline` now honors the same explicit overwrite rule as other outputs: existing baseline files require `--force` and are never silently replaced.
- `stats_chart.py --demo` always renders a non-removable synthetic-data watermark in SVG and `syntheticDemo: true` provenance in JSON/text reports, even when a custom `--title` is supplied; mentor walkthrough guide passes `--force` explicitly when re-exporting its demo baseline.

### Changed

- `capstone-report-reviewer` / `grad-project-thesis-writer` updated to 1.4.2; aggregate plugin metadata at 1.4.2.


## [1.4.1] - 2026-12-28

### Security / Fixed

- Offline checkers refuse `--out` / `--svg-out` / `--export-baseline` destinations that overlap input sources or other outputs (even with `--force`), and refuse overwriting existing non-input output files unless `--force` is explicit; atomic writes now use unique temporary files (`tempfile.mkstemp`).
- `repo_check.py` no longer reads `.env` file contents and rejects report paths inside the inspected repository; synthetic demo data labeling and micro-unit source escaping cleaned up.

### Changed

- Skill versions unified to 1.4.1; coaching-only and academic-integrity boundaries preserved.


## [1.4.0] - 2026-12-16

### Added

- Bundled offline Python standard-library checkers (BOM and receipt check, brief/ledger risk check, report citation/spec/traceability/repo/chart checks, deck timing/baseline check, viva drill tracker) and self-contained examples in each skill.
- Metric baseline handoff: `trace_check.py --export-baseline` feeds `thesis_check.py --baseline` and `deck_check.py --baseline`.

### Changed

- Skill versions unified to 1.4.0; coaching-only and academic-integrity boundaries preserved.
- Removed `(Embedded)` suffix from international display names; descriptions cover capstone, dissertation, FYP and viva scenarios.


## [1.1.3] - 2026-12-17

- Add root `plugin.json` (Agent Plugins v1.0.0 schema).

## [1.1.2] - 2026-12-17

- Add Claude/Codex plugin marketplace metadata and icon.

## [1.1.1] - 2026-12-16

- Sync the five capstone skills to v1.1.1.

## [1.0.0] - 2026-10-28

- Initial release: five embedded capstone coaching skills.
