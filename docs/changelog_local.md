# Internal Detailed Changelog: .github Repo

All changes to this project will be documented in this file. This is the detailed changelog, to include non user facing changes and intra-release changes.

> [!IMPORTANT]
>
> ## Authoring Rules for AI Agents & Maintainers (`changelog_format.md`)
>
> 1. **Header Titles (`CF-101`)**: Must be direct, technical noun phrases in the format `Subsystem: Action and Outcome`.
>    - **Banned**: Narrative riddles, poetic titles, full sentences, or literary abstractions ("Establishment", "Overhaul", "A Dead Field", "Advent").
> 2. **Bullet Points (`CF-202`)**: Lead with bold outcome/verdict first (`- **[Subject/Verdict]**: [concrete technical explanation]`).
>    - **Banned**: Conversational storytelling, journey narration ("We noticed...", "After looking into..."), or burying the fix at the end.
> 3. **Voice & Register**: Direct, objective systems engineering prose (US spelling).
> 4. **Granular Bumps Invariance**: Dependency updates must use individual bullets (`- **Validate Bump**: Update <pkg> from <v1> to <v2>`). Never collapse or summarize multiple bumps into one prose sentence.
> 5. **Standard Headings Only (`CF-201`)**: Open with `### Summary`, then use only: Added, Changed, Fixed, Removed, Security, Deprecated, Bumps, Tests, Verified, Notes, Documentation, Deferred, Declined, Known, Records. Never invent synonyms.
> 6. **Problem-First Summary (`CF-203`)**: The `### Summary` opens with what was wrong or missing and why the change was made, then what changed. A bump-only entry or a release entry (`Release:` or `Release -` in its title) is excepted.

---

- [Internal Detailed Changelog: .github Repo](#internal-detailed-changelog-github-repo)
  - [\[2.0.26-dev1\] - 2026-12-27 - Tooling \& CI: Local Link Check and Theme UI Check Task Sync](#2026-dev1---2026-12-27---tooling--ci-local-link-check-and-theme-ui-check-task-sync)
  - [\[2.0.25\] - 2026-12-27 - Release: Test Package Version Limits and Ruff Bump](#2025---2026-12-27---release-test-package-version-limits-and-ruff-bump)
  - [\[2.0.25-dev3\] - 2026-12-26 - Validation Workflow: Home Assistant Version Limits for Test Packages](#2025-dev3---2026-12-26---validation-workflow-home-assistant-version-limits-for-test-packages)
  - [\[2.0.25-dev2\] - 2026-12-26 - Tooling \& CI: Ruff Bump to 0.17.8 and Theme UI Check Task Sync](#2025-dev2---2026-12-26---tooling--ci-ruff-bump-to-0178-and-theme-ui-check-task-sync)
  - [\[2.0.25-dev1\] - 2026-12-26 - Dependabot: pre-commit Entry Removed](#2025-dev1---2026-12-26---dependabot-pre-commit-entry-removed)
  - [\[2.0.24\] - 2026-12-23 - README Link Check: Rate-Limited Links Accepted](#2024---2026-12-23---readme-link-check-rate-limited-links-accepted)
  - [\[2.0.23\] - 2026-12-23 - Release Workflow: Theme Download Asset Removed](#2023---2026-12-23---release-workflow-theme-download-asset-removed)
  - [\[2.0.22\] - 2026-12-23 - Release Workflow: Theme Mode for the HACS Download Asset](#2022---2026-12-23---release-workflow-theme-mode-for-the-hacs-download-asset)
  - [\[2.0.22-dev1\] - 2026-12-22 - Tooling \& CI: Action and Validator Bumps, Ruff Floor, and Host Tasks Sync](#2022-dev1---2026-12-22---tooling--ci-action-and-validator-bumps-ruff-floor-and-host-tasks-sync)
  - [\[2.0.21\] - 2026-11-22 - Tooling \& CI: Ruff and Prettier Bumps, Queue Format Task, and Profile Copy](#2021---2026-11-22---tooling--ci-ruff-and-prettier-bumps-queue-format-task-and-profile-copy)
  - [\[2.0.20\] - 2026-11-19 - Profile README plus tasks.json](#2020---2026-11-19---profile-readme-plus-tasksjson)
  - [\[2.0.19\] - 2026-11-16 - Maintenance: Shared CI Tool Bumps and Ruff HA Core Alignment](#2019---2026-11-16---maintenance-shared-ci-tool-bumps-and-ruff-ha-core-alignment)
  - [\[2.0.19-dev4\] - 2026-11-16 - Dependabot Bump CodeQL](#2019-dev4---2026-11-16---dependabot-bump-codeql)
  - [\[2.0.19-dev3\] - 2026-11-16 - Tooling \& CI: Ruff Bump to 0.17.4 and Shared Ruff Config HA Core Alignment](#2019-dev3---2026-11-16---tooling--ci-ruff-bump-to-0174-and-shared-ruff-config-ha-core-alignment)
  - [\[2.0.19-dev2\] - 2026-11-10 - Host Tooling Shared Local CI Updates](#2019-dev2---2026-11-10---host-tooling-shared-local-ci-updates)
  - [\[2.0.19-dev1\] - 2026-11-10 - CI Bump zizmor](#2019-dev1---2026-11-10---ci-bump-zizmor)
  - [\[2.0.18\] - Release - 2026-11-09 - CI Bumps; Dependabot CI Bumps; Host-Tooling Sync With a 7-Day Release Wait; CI Test Harness Now pytest-homeassistant](#2018---release---2026-11-09---ci-bumps-dependabot-ci-bumps-host-tooling-sync-with-a-7-day-release-wait-ci-test-harness-now-pytest-homeassistant)
  - [\[2.0.18-dev3\] - 2026-11-09 - Dependabot CI Bumps; CodeQL, HASSFest, Python](#2018-dev3---2026-11-09---dependabot-ci-bumps-codeql-hassfest-python)
  - [\[2.0.18-dev2\] - 2026-11-09 - CI Bumps; Host-Tooling Sync With a 7-Day Release Wait; CI Test Harness Now pytest-homeassistant](#2018-dev2---2026-11-09---ci-bumps-host-tooling-sync-with-a-7-day-release-wait-ci-test-harness-now-pytest-homeassistant)
  - [\[2.0.18-dev1\] - 2026-10-12 - CI Bump ruff](#2018-dev1---2026-10-12---ci-bump-ruff)
  - [\[2.0.17\] - 2026-10-04 - CI Bump ruff, mypy, zizmor, jsonschema. Dependabot Bump CodeQL](#2017---2026-10-04---ci-bump-ruff-mypy-zizmor-jsonschema-dependabot-bump-codeql)
  - [\[2.0.16\] - 2026-09-13 - Drop Prettier Formatting of Markdown Files](#2016---2026-09-13---drop-prettier-formatting-of-markdown-files)
  - [\[2.0.15\] - 2026-09-12 - Release - Self-Repository Syntax, Toolchain Bumps \& HA Ruff Alignment](#2015---2026-09-12---release---self-repository-syntax-toolchain-bumps--ha-ruff-alignment)
  - [\[2.0.15-dev5\] - 2026-09-12 - CI Adopt GitHub Self-Repository Syntax](#2015-dev5---2026-09-12---ci-adopt-github-self-repository-syntax)
  - [\[2.0.15-dev4\] - 2026-09-12 - CI Adopt GitHub Self-Repository Syntax](#2015-dev4---2026-09-12---ci-adopt-github-self-repository-syntax)
  - [\[2.0.15-dev3\] - 2026-09-12 - CI Bump ruff zizmor](#2015-dev3---2026-09-12---ci-bump-ruff-zizmor)
  - [\[2.0.15-dev3\] - 2026-09-05 - CI Bump ruff](#2015-dev3---2026-09-05---ci-bump-ruff)
  - [\[2.0.15-dev2\] - 2026-08-27 - Dependabot Bump CodeQL from 4.37.6 to 4.37.7](#2015-dev2---2026-08-27---dependabot-bump-codeql-from-4376-to-4377)
  - [\[2.0.15-dev1\] - 2026-08-27 - Bump MyPy; Ruff rules HA alignment; gitignore update; Issues Queue task](#2015-dev1---2026-08-27---bump-mypy-ruff-rules-ha-alignment-gitignore-update-issues-queue-task)
  - [\[2.0.14\] - 2026-08-21 - Release - CI Bump ruff](#2014---2026-08-21---release---ci-bump-ruff)
  - [\[2.0.14-dev3\] - 2026-08-21 - CI Bump ruff](#2014-dev3---2026-08-21---ci-bump-ruff)
  - [\[2.0.14-dev2\] - 2026-08-18 - Shared Sync Update Does Not Impact This Project](#2014-dev2---2026-08-18---shared-sync-update-does-not-impact-this-project)
  - [\[2.0.12\] - 2026-08-16 - Release - CI Bump ruff codeql hassfest](#2012---2026-08-16---release---ci-bump-ruff-codeql-hassfest)
  - [\[2.0.12-dev1\] - 2026-08-16 - Release - CI Bump ruff codeql hassfest](#2012-dev1---2026-08-16---release---ci-bump-ruff-codeql-hassfest)
  - [\[2.0.11\] - 2026-08-14 - Release - CI Bumps zizmor mypy ruff jsonschema](#2011---2026-08-14---release---ci-bumps-zizmor-mypy-ruff-jsonschema)
  - [\[2.0.11-dev2\] - 2026-08-14 - CI Bumps Zizmor MyPy JSONSchema PHACC; AGENTS.md](#2011-dev2---2026-08-14---ci-bumps-zizmor-mypy-jsonschema-phacc-agentsmd)
  - [\[2.0.11-dev1\] - 2026-08-07 - Bump `ruff`](#2011-dev1---2026-08-07---bump-ruff)
  - [\[2.0.10\] - 2026-08-07 - Release - `release.yaml` to Add zips](#2010---2026-08-07---release---releaseyaml-to-add-zips)
  - [\[2.0.10-dev3\] - 2026-08-07 - Shared Release Workflow HACS Zip](#2010-dev3---2026-08-07---shared-release-workflow-hacs-zip)
  - [\[2.0.10-dev2\] - 2026-08-06 - Tasks.json; .gitignore](#2010-dev2---2026-08-06---tasksjson-gitignore)
  - [\[2.0.10-dev1\] - 2026-08-04 - Local CI Sync Add Do Not Edit Comments](#2010-dev1---2026-08-04---local-ci-sync-add-do-not-edit-comments)
  - [\[2.0.9\] - 2026-08-02 - Release - Changelog ToC Dependabot Bumps CodeQL Python HASSFest](#209---2026-08-02---release---changelog-toc-dependabot-bumps-codeql-python-hassfest)
  - [\[2.0.9-dev2\] - 2026-08-02 - Dependabot Bumps to CodeQL Python HASSFest](#209-dev2---2026-08-02---dependabot-bumps-to-codeql-python-hassfest)
  - [\[2.0.9-dev1\] - 2026-08-02 - Changelog\_Local Table of Contents](#209-dev1---2026-08-02---changelog_local-table-of-contents)
  - [\[2.0.8\] - 2026-08-01 - Release - Docs CI Bumps Ruff Zizmor](#208---2026-08-01---release---docs-ci-bumps-ruff-zizmor)
  - [\[2.0.8-dev3\] - 2026-07-30 - CI Bump Ruff Zizmor](#208-dev3---2026-07-30---ci-bump-ruff-zizmor)
  - [\[2.0.8-dev2\] - 2026-07-26 - CI Bump Ruff](#208-dev2---2026-07-26---ci-bump-ruff)
  - [\[2.0.8-dev1\] - 2026-07-26 - Docs README and AGENTS](#208-dev1---2026-07-26---docs-readme-and-agents)
  - [\[2.0.7\] - 2026-07-26 - Release - Sync Docs CI Bumps](#207---2026-07-26---release---sync-docs-ci-bumps)
  - [\[2.0.7-dev6\] - 2026-07-26 - Dependabot Bumps](#207-dev6---2026-07-26---dependabot-bumps)
  - [\[2.0.7-dev5\] - 2026-07-23 - No Complex Emoji](#207-dev5---2026-07-23---no-complex-emoji)
  - [\[2.0.7-dev4\] - 2026-07-17 - CI Bump Ruff](#207-dev4---2026-07-17---ci-bump-ruff)
  - [\[2.0.7-dev2\] - 2026-07-12 - Dependabot Bump CodeQL](#207-dev2---2026-07-12---dependabot-bump-codeql)
  - [\[2.0.7-dev1\] - 2026-07-09 - Sync Updated](#207-dev1---2026-07-09---sync-updated)
  - [\[2.0.6\] - 2026-07-06 - Ruff Checks Extended CI Bumps](#206---2026-07-06---ruff-checks-extended-ci-bumps)
  - [\[2.0.6-dev3\] - 2026-07-06 - Ruff Checks Extended](#206-dev3---2026-07-06---ruff-checks-extended)
  - [\[2.0.6-dev2\] - 2026-07-03 - CI Bump](#206-dev2---2026-07-03---ci-bump)
  - [\[2.0.6-dev1\] - 2026-07-02 - CI Bump](#206-dev1---2026-07-02---ci-bump)
  - [\[2.0.5\] - 2026-07-02 - YAMLLint Zizmor Docs CI Bumps](#205---2026-07-02---yamllint-zizmor-docs-ci-bumps)
  - [\[2.0.5-dev6\] - 2026-07-02 - CI Bumps](#205-dev6---2026-07-02---ci-bumps)
  - [\[2.0.5-dev5\] - 2026-06-29 - CI Bump](#205-dev5---2026-06-29---ci-bump)
  - [\[2.0.5-dev4\] - 2026-06-27 - YAML Lint](#205-dev4---2026-06-27---yaml-lint)
  - [\[2.0.5-dev3\] - 2026-06-22 - Zizmor ignore adhoc-packages CI Bump](#205-dev3---2026-06-22---zizmor-ignore-adhoc-packages-ci-bump)
  - [\[2.0.5-dev2\] - 2026-06-22 - Docs README AGENTS](#205-dev2---2026-06-22---docs-readme-agents)
  - [\[2.0.5-dev1\] - 2026-06-22 - gitignore](#205-dev1---2026-06-22---gitignore)
  - [\[2.0.4\] - 2026-06-20 - Validate-Self CI Bumps](#204---2026-06-20---validate-self-ci-bumps)
  - [\[2.0.4-dev5\] - 2026-06-20 - Validate-Self](#204-dev5---2026-06-20---validate-self)
  - [\[2.0.4-dev4\] - 2026-06-20 - CI Bump](#204-dev4---2026-06-20---ci-bump)
  - [\[2.0.4-dev3\] - 2026-06-18 - Host Tooling Alignment](#204-dev3---2026-06-18---host-tooling-alignment)
  - [\[2.0.4-dev2\] - 2026-06-15 - Tasks.json Color Coding](#204-dev2---2026-06-15---tasksjson-color-coding)
  - [\[2.0.4-dev1\] - 2026-06-15 - Documentation](#204-dev1---2026-06-15---documentation)
  - [\[2.0.3\] - 2026-06-15 - Coverage Report (old) Removed Permissions Simplified](#203---2026-06-15---coverage-report-old-removed-permissions-simplified)
  - [\[2.0.2\] - 2026-06-15 - Local Zizmor and Permissions](#202---2026-06-15---local-zizmor-and-permissions)
  - [\[2.0.1\] - 2026-06-15 - Gist Secrets Permissions](#201---2026-06-15---gist-secrets-permissions)
  - [\[2.0.0\] - 2026-06-15 - Validate Specific Separated Theme Support All Checks Blocking](#200---2026-06-15---validate-specific-separated-theme-support-all-checks-blocking)
  - [\[1.1.4-dev2\] - 2026-06-15 - Formatting](#114-dev2---2026-06-15---formatting)
  - [\[1.1.4-dev1\] - 2026-06-15 - Local Validation](#114-dev1---2026-06-15---local-validation)
  - [\[1.1.3\] - 2026-06-14 - CodeQL Permissions](#113---2026-06-14---codeql-permissions)
  - [\[1.1.2\] - 2026-06-14 - Shared CodeQL](#112---2026-06-14---shared-codeql)
  - [\[1.1.1\] - 2026-06-14 - Validation Config](#111---2026-06-14---validation-config)
  - [\[1.1.0\] - 2026-06-14 - Validation Config and Link Check](#110---2026-06-14---validation-config-and-link-check)
  - [\[1.0.9\] - 2026-06-14 - Docs gitignore License CI Bumps](#109---2026-06-14---docs-gitignore-license-ci-bumps)
  - [\[1.0.9-dev2\] - 2026-06-13 - CI Bump](#109-dev2---2026-06-13---ci-bump)
  - [\[1.0.9-dev1\] - 2026-06-12 - Docs gitignore](#109-dev1---2026-06-12---docs-gitignore)
  - [\[1.0.8\] - 2026-06-11 - CI Bump Hassfest](#108---2026-06-11---ci-bump-hassfest)
  - [\[1.0.7\] - 2026-06-10 - CI Bump Hassfest](#107---2026-06-10---ci-bump-hassfest)
  - [\[1.0.6\] - 2026-06-10 - CI Bump Ruff](#106---2026-06-10---ci-bump-ruff)
  - [\[1.0.5\] - 2026-05-27 - CI Pins](#105---2026-05-27---ci-pins)
  - [\[1.0.4\] - 2026-05-24 - CI Bump Zizmor](#104---2026-05-24---ci-bump-zizmor)
  - [\[1.0.3\] - 2026-05-24 - Continue on Error OFF CI Bumps](#103---2026-05-24---continue-on-error-off-ci-bumps)
  - [\[1.0.2\] - 2026-05-09- From Tags to SHA Hashes](#102---2026-05-09--from-tags-to-sha-hashes)
  - [\[1.0.1\] - 2026-05-09 - Initial Release](#101---2026-05-09---initial-release)
  - [Document Audit Status](#document-audit-status)

---

## [2.0.26-dev1] - 2026-12-27 - Tooling & CI: Local Link Check and Theme UI Check Task Sync

### Summary

No local task reported Markdown links that do not open on the computer: a missing file, a missing heading, or a line number past the end of a file. The host task file now contains `Validate: Local Links`, synced from `dev-workbench` v390, and it reports no broken link in this repository.

### Added

- **`Validate: Local Links` (`.vscode/tasks.json`)**: Runs `.workbench/check_local_links.py` in `Validate All`, `Validate Fast (Docs & Style)` and `Fix and Validate All`, writes `.reports/local_links.txt` and always exits 0.

### Changed

- **`Theme: Run UI Check (VDBT HA)` (`.vscode/tasks.json`)**: The command is `workbench/check_theme_ui.py --vdbt`, which holds the options that the task named before (`dev-workbench` v389). The task runs in `dev-workbench` only.

### Documentation

- **Task table (`AGENTS.md`)**: Row for `Validate: Local Links` added.

## [2.0.25] - 2026-12-27 - Release: Test Package Version Limits and Ruff Bump

### Summary

- **Test and type-check stability**: Nightly validation runs across the integrations failed because `pip` installed newer transitive packages outside Home Assistant's supported versions. Test and type-check jobs now apply Home Assistant's own version constraints.
- **Ruff update**: The shared validation workflow and Ruff configuration now use and require `0.17.8`.
- **Dependabot cleanup**: Removed the unused `pre-commit` monitor that failed each week because this repository has no pre-commit configuration.

### Fixed

- **Test and type-check package versions (`test_val`, `mypy_val` in `.github/workflows/validate-specific.yaml`)**: Both jobs now run a second `pip install` using `-c` with the installed `homeassistant` package's `package_constraints.txt`, replacing packages outside Home Assistant's supported limits (for example, restoring `habluetooth` `7.2.1` instead of `10.0.1` on Home Assistant `2026.12.3`).

### Bumps

- **CI Bump**: Update `ruff` from `0.17.7` to `0.17.8` in `.github/workflows/validate-specific.yaml`.

### Changed

- **Shared Ruff floor (`.validate/pyproject_common.toml`)**: Raised `required-version` from `">=0.17.7"` to `">=0.17.8"` to match the workflow pin.

### Removed

- **Unused Dependabot monitor (`.github/dependabot.yml`)**: Removed the `pre-commit` ecosystem entry, leaving `github-actions` and `pip`.

## [2.0.25-dev3] - 2026-12-26 - Validation Workflow: Home Assistant Version Limits for Test Packages

### Summary

The nightly `Validate` runs of all four integrations failed from 2026-12-21. `pip` installed `habluetooth` 10.0.1, because `home-assistant-bluetooth` sets no upper limit, and every test stopped at setup with an `AttributeError` on `recover_adapter`. Home Assistant 2026.12.3 specifies 7.2.1 in `package_constraints.txt`, which the workflow did not use. The test and type check jobs now install the versions that the installed Home Assistant release specifies.

### Fixed

- **Test packages (`test_val`, `mypy_val` in `.github/workflows/validate-specific.yaml`)**: The requirements are installed a second time with `-c` and the `package_constraints.txt` of the installed `homeassistant` package. The first install selects the release, and the second replaces packages outside its limits.

### Verified

- **`test_val` on ZTE**: The install step, taken from the workflow file, ran in a clean Python 3.14 environment in a container. It replaced `habluetooth` 10.0.1 with 7.2.1 and ten other packages. `pip check` found no conflict, `pip install .` replaced no package, and 2136 tests passed.
- **`mypy_val` on WiFi**: The same method gave the same replacements, and Mypy found no issues in 15 files.

### Documentation

- **Version limits**: Described in `README.md`, `AGENTS.md` and `shared/SharedNotes/dev_std/validation_standards.md` §6.

### Known

- **Huawei and UniFi**: Their runs can still fail from a separate cause, `DeviceInfo` access in tests, recorded in `shared/SharedNotes/issues/x_project/device_info_dict_access_in_tests_2026_12.md`.
- **Packages without a limit**: 62 of the 148 installed packages are in no exact list from Home Assistant or the test requirements. A new release of one of these can still cause a failure.
- **GitHub Actions**: Not yet run there. Each integration receives the change when its stub is updated to the released version.

## [2.0.25-dev2] - 2026-12-26 - Tooling & CI: Ruff Bump to 0.17.8 and Theme UI Check Task Sync

### Summary

The shared Ruff CI pin, Ruff `required-version` floor, and `Theme: Run UI Check (VDBT HA)` task command had fallen behind the `ruff` `0.17.8` bump and `dev-workbench` `v386` (where `--theme` became required and stale UI reports needed deleting before a run). This entry bumps `ruff` to `0.17.8` in the workflow and common config and syncs the updated task command in `.vscode/tasks.json`.

### Bumps

- **CI Bump**: Update `ruff` from `0.17.7` to `0.17.8` in `.github/workflows/validate-specific.yaml`.

### Changed

- **Shared Ruff Floor (`.validate/pyproject_common.toml`)**: Raised `required-version` from `">=0.17.7"` to `">=0.17.8"` to match the bumped CI pin.
- **Theme UI Check Task (`.vscode/tasks.json`)**: Updated `Theme: Run UI Check (VDBT HA)` to remove `../themes/very-dark-black-ha-theme/.reports/theme_ui_check.txt` before running (so a stopped run leaves no old pass) and pass `--theme ../themes/very-dark-black-ha-theme/themes/very_dark_black_ha_theme.yaml` (`dev-workbench` `v386`).

## [2.0.25-dev1] - 2026-12-26 - Dependabot: pre-commit Entry Removed

### Summary

`dependabot.yml` listed the `pre-commit` ecosystem, but this repository has no `.pre-commit-config.yaml`. The weekly Dependabot run for that entry failed with `dependency_file_not_found`. The entry is removed.

### Removed

- **`pre-commit` entry (`.github/dependabot.yml`)**: `github-actions` and `pip` remain, with the same schedule and cooldown.

### Documentation

- **Dependabot ecosystems (`README.md`, `AGENTS.md`)**: List `github-actions` and `pip` only.

## [2.0.24] - 2026-12-23 - README Link Check: Rate-Limited Links Accepted

### Summary

The `v2.0.23` push to `dev` failed in `Validate Self`, job `File Integrity`, step `Check README Links`. `github.com` answered the README badge link `https://github.com/PlayFaster/.github/commits/main` with status 429 (too many requests), and the checker accepts status 200 only. The link works, and no `v2.0.23` change caused the failure. The link check now accepts status 429.

### Fixed

- **README link check (`.validate/.mlc_config.json`)**: Added `aliveStatusCodes: [200, 429]`. The file is a synced copy of `workbench/lint/.mlc_config.json` in `dev-workbench`, which has the same change.

### Verified

- **Checker behavior**: `markdown-link-check` `3.8.7`, the version pinned by the action, against a local server. Status 429 fails with the old configuration and passes with the new one. Status 404 fails with both.
- **`README.md`**: All 16 links pass with the new configuration.

### Declined

- **`retryOn429`**: The checker supports a retry after a delay. The delay is set by the server, so it can hold the job, and the check still fails when the limit has not reset.

### Known

- **Broken link during a rate limit**: A link that does not exist passes while the server answers 429. The next run without a rate limit reports it.
- **Other projects**: Each project uses its own copy of the configuration and has the previous behavior until the next `dev-workbench` sync.

## [2.0.23] - 2026-12-23 - Release Workflow: Theme Download Asset Removed

### Summary

The theme mode added in `v2.0.22` attached the theme YAML to each release so that HACS would show a download count. The Home Assistant Marketplace installs a theme without `zip_release` from the repository archive and never requests that file, and HACS cannot run on Home Assistant 2026.11 or later. The count would therefore have missed most installs. The theme mode is removed. The CodeQL, Hassfest and validator updates of `v2.0.22` remain.

### Removed

- **Theme job (`.github/workflows/release.yaml`)**: Removed `theme_release`, which uploaded `themes/<filename>` to the release.
- **`category` input (`.github/workflows/release.yaml`)**: Removed, because the workflow serves integrations only.

### Changed

- **`component_name` input**: Required again, as in `v2.0.21`. The file is identical to its `v2.0.21` version.

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.6 to 4.39.7 (#97)
- Bump github/codeql-action/init from 4.39.6 to 4.39.7 (#96)

### Documentation

- **`release.yaml` (`README.md`, `AGENTS.md`)**: The inputs, example and permission notes describe integrations only.

### Declined

- **Zip asset for themes**: A zip with `zip_release: true` would count Marketplace installs. It would also make each install depend on the GitHub API, which allows 60 requests an hour without a connected GitHub account, and remove the fallback to the repository.

### Notes

- **Theme stub**: The theme's own `release.yaml` calls the removed mode at the `v2.0.22` commit. It has to be deleted from the theme repository, not moved to the new pin.
- **Integration stubs**: They pass `component_name` and `tag`, so they work at either pin.

## [2.0.22] - 2026-12-23 - Release Workflow: Theme Mode for the HACS Download Asset

### Summary

The shared release workflow attached a download file for integrations only, so theme releases carried no asset and HACS showed no download count for the theme. `release.yaml` now has a `theme` category that attaches the theme YAML to the release. Integration stubs need no change other than the pin. This release also carries the bumps of `[2.0.22-dev1]`.

### Added

- **Theme job (`.github/workflows/release.yaml`)**: `theme_release` checks out the tag, reads `filename` from `hacs.json`, and uploads `themes/<filename>` with `gh release upload --clobber`. It fails when `filename` is empty or the file does not exist. HACS downloads every asset on a theme release, so only that file is attached.
- **`category` input (`.github/workflows/release.yaml`)**: `integration` (default) or `theme`. The name follows `validate.yaml`.

### Changed

- **`component_name` input**: Optional, because a theme has none. An integration call without it fails at the manifest version step.
- **`zip_release` job**: Runs only for `category: integration`. Its steps are unchanged.

### Documentation

- **`release.yaml` (`README.md`, `AGENTS.md`)**: Added the workflow, its inputs and a theme example. Neither document described it before.
- **Write permissions (`AGENTS.md`)**: Corrected the statement that `codeql.yaml` holds the only write permission. Both `release.yaml` jobs declare `contents: write`.

### Notes

- **Pin order**: Project stubs can use the theme mode only after this version is on `main`, because a stub runs the shared workflow from GitHub at its pinned commit.

## [2.0.22-dev1] - 2026-12-22 - Tooling & CI: Action and Validator Bumps, Ruff Floor, and Host Tasks Sync

### Summary

Shared CI action hashes, inline validation pins, and host task definitions had fallen behind upstream releases and `dev-workbench` tooling updates, leaving this repository without synced `Mypy`, `Suite Integrity`, upstream `IQS`, and preview-HA checks. This entry updates the Dependabot action pins (`codeql-action`, `hassfest`), bumps six inline and npm validation tool pins (`zizmor`, `ruff`, `check-jsonschema`, `mypy`, `prettier`, `prettier-plugin-sort-json`) plus the Ruff `required-version` floor, and syncs the updated `.vscode/tasks.json` task suite from `dev-workbench`.

### Bumps

- **CI Bump**: Update `zizmor` from `1.32.0` to `1.33.1` in `.github/workflows/validate-specific.yaml`.
- **CI Bump**: Update `ruff` from `0.17.5` to `0.17.7` in `.github/workflows/validate-specific.yaml`.
- **CI Bump**: Update `check-jsonschema` from `0.39.0` to `0.40.0` in `.github/workflows/validate-specific.yaml`.
- **CI Bump**: Update `mypy` from `2.4.1` to `2.5.0` in `.github/workflows/validate-specific.yaml`.
- **Validate Bump**: Update `prettier` from `3.10.1` to `3.10.3` in `package-lock.json`.
- **Validate Bump**: Update `prettier-plugin-sort-json` from `4.2.0` to `4.3.0` in `package-lock.json`.

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.3 to 4.39.6 (#97)
- Bump github/codeql-action/init from 4.39.3 to 4.39.6 (#96)
- Bump home-assistant/actions/hassfest from 86d4564712fa02543c808e3a693dd04f9d3f8361 to 9e9565e68f5a70d874202871f4c4064d23814235 (#91)

### Changed

- **Shared Ruff Floor (`.validate/pyproject_common.toml`)**: Raised `required-version` from `">=0.17.4"` to `">=0.17.7"` to match the bumped CI pin.
- **Host Validation Tasks (`.vscode/tasks.json`)**: Synced updates from `dev-workbench` (`v351`, `v354`, `v355`, `v367`, `v369`, `v375`):
  - **Added**: `Validate: Mypy`, `Check: Suite Integrity (Fix All Fast)`, `Check: Suite Integrity (Validate Fast)`, `Check: Suite Integrity (Fix and Validate)`, `Check: Suite Integrity (Validate All)`, `IQS: Check Upstream`, `Theme: Run Preview HA Check`, `Theme: Run UI Check (VDBT HA)`, and `Validate: Preview HA Check`.
  - **Rollup Wiring**: Added `Validate: Mypy` and `Validate: Preview HA Check` to `Validate All` and `Fix and Validate All`, added the matching `Check: Suite Integrity` task to all four rollup suites, and removed `Env: Check Sensor Manifest` from all four rollup suites.
  - **Coverage Scope**: Updated `Validate: Pytest Coverage` to append `--cov=ha_beta_dev` when `ha_beta_dev/` is present.

## [2.0.21] - 2026-11-22 - Tooling & CI: Ruff and Prettier Bumps, Queue Format Task, and Profile Copy

### Summary

Synced host validation task updates from `dev-workbench` v324, bumped `ruff` and `prettier` validation pins, and updated the PlayFaster organization profile copy.

### Bumps

- **CI Bump**: Update `ruff` from `0.17.4` to `0.17.5` in `.github/workflows/validate-specific.yaml`.
- **Validate Bump**: Update `prettier` from `3.9.10` to `3.10.1` in `package-lock.json`.

### Changed

- **Validation Tasks (`.vscode/tasks.json`)**: Renamed `Env: Check Queue Format` to `Validate: Queue Format` resolving `workbench/check_queue_format.py` and failing on findings (`Queue Format: FAILED`), and updated `Env: Check Sensor Manifest` to append `Sensor Manifest: PASSED`/`FAILED` to `.reports/sensor_manifest.txt` (`dev-workbench` v324 sync).
- **Profile README (`profile/README.md`)**: Reordered the availability text from `HACS / Home Assistant Marketplace` to `Home Assistant Marketplace / HACS`.

## [2.0.20] - 2026-11-19 - Profile README plus tasks.json

### Added

- **Profile README**: Added `profile/README.md` to act as the PlayFaster profile.

### Changed

- **Local Validation**: Updated local validation via `tasks.json`to allow complexity checking to run on host/toolings repos as well as integration projects.

## [2.0.19] - 2026-11-16 - Maintenance: Shared CI Tool Bumps and Ruff HA Core Alignment

Routine maintenance update refining shared CI validation pins, Ruff configuration and online CodeQL.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.31.1 to 1.32.0 in `.github/workflows/validate-specific.yaml`.
- **Validate Bump**: Update `ruff` from 0.17.3 to 0.17.4 in `.github/workflows/validate-specific.yaml`.

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.1 to 4.39.3 (#85)
- Bump github/codeql-action/init from 4.39.1 to 4.39.3 (#86)

### Changed

- **Shared Ruff Configuration (`.validate/pyproject_common.toml`)**: Aligned with Home Assistant Core by requiring Ruff `>=0.17.4`, enforcing `PLC0415` outside test suites (removed from global `ignore`), adding `known-third-party = ["hassfest"]` under `[lint.isort]`, and adding `tests/components/marketplace/fixtures/proxy` to `extend-exclude`.

## [2.0.19-dev4] - 2026-11-16 - Dependabot Bump CodeQL

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.1 to 4.39.3 (#85)
- Bump github/codeql-action/init from 4.39.1 to 4.39.3 (#86)

## [2.0.19-dev3] - 2026-11-16 - Tooling & CI: Ruff Bump to 0.17.4 and Shared Ruff Config HA Core Alignment

### Summary

Bumped the inline Ruff pin in the shared validation workflow to `0.17.4` and synced the shared Ruff configuration from `dev-workbench` (`v307`, `v310`) to align with Home Assistant Core. Removing `PLC0415` from the global ignore list enforces top-level imports outside test suites while setting `required-version = ">=0.17.4"` and matching `isort` and exclusion settings.

### Bumps

- **Validate Bump**: Update `ruff` from 0.17.3 to 0.17.4 in `.github/workflows/validate-specific.yaml`.

### Changed

- **Shared Ruff Configuration (`.validate/pyproject_common.toml`)**: Synced HA Core alignment from `dev-workbench` (`v310`), adding `required-version = ">=0.17.4"`, `known-third-party = ["hassfest"]` under `[lint.isort]`, and `extend-exclude` for `tests/components/marketplace/fixtures/proxy`, and removing `PLC0415` from the global `[lint].ignore` list.

## [2.0.19-dev2] - 2026-11-10 - Host Tooling Shared Local CI Updates

### Changed

- **Local Validation**: Updated local validation via `tasks.json`to align integration and host task group names ("Fix and Validate All" etc.), plus updated `AGENTS.md` with list of task group names.

## [2.0.19-dev1] - 2026-11-10 - CI Bump zizmor

### Bumps

- **Validate Bump**: Update `zizmor` from 1.31.1 to 1.32.0

## [2.0.18] - Release - 2026-11-09 - CI Bumps; Dependabot CI Bumps; Host-Tooling Sync With a 7-Day Release Wait; CI Test Harness Now pytest-homeassistant

### Summary

Four inline CI pins in `validate-specific.yaml` move to the dev-workbench version matrix, and the host-tooling sync brings the 7-day release-age wait, the host tools check and new summary tasks. The test harness that CI installs changes from `pytest-homeassistant-custom-component` (PHACC) to `pytest-homeassistant` (PytestHA) through each integration's synced `.validate/requirements_test.txt`; this repository's workflow files need no change for it.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.30.1 to 1.31.1
- **Validate Bump**: Update `ruff` from 0.16.10 to 0.17.3
- **Validate Bump**: Update `mypy` from 2.4.0 to 2.4.1
- **Validate Bump**: Update `check-jsonschema` from 0.38.2 to 0.39.0
- **Validate Bump**: Update `prettier` from 3.6.2 to 3.9.10

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.38.2 to 4.39.1 (#83)
- Bump github/codeql-action/init from 4.38.2 to 4.39.1 (#80)
- Bump actions/setup-python from 7.0.0 to 7.1.0 (#82)
- Bump home-assistant/actions/hassfest from 58bff37c8947f690ace498be413a9b78d6f30f93 to 86d4564712fa02543c808e3a693dd04f9d3f8361 (#81)

### Changed

- **CI Test Harness (`.github/workflows/validate-specific.yaml:148`, `:272`)**: PHACC replaced by `pytest-homeassistant`, published from home-assistant/core and versioned with HA. PHACC's last release (0.13.375) pins `homeassistant==2026.10.4` and cannot be imported on HA 2026.11. The pytest and mypy jobs install `.validate/requirements_test.txt`, which each integration receives from `dev-workbench/workbench/python/requirements_test.txt` and which now lists `pytest-homeassistant` unversioned; CI resolves the latest harness and the HA version that harness pins exactly. The workflow files are unchanged; the change reaches CI when each integration commits its synced requirements file (dev-workbench v302; `shared/SharedNotes/issues/x_project/per_project_pytest_passing_on_pyha_in_its_own_devcontainer.md`).
- **Inline CI Pins Written From the Matrix**: the four inline `pip install name==version` pins above are written by `check_tool_drift.py --apply` from `dev-workbench/workbench/matrix/version_matrix.json` (dev-workbench v302); the `Action` pins of codespell and yamllint are not touched.
- **Host Tooling**: updated via shared sync from `dev-workbench/host-tooling/`.
  - **`.vscode/tasks.json`**: new tasks `Env: Check Host Tools`, `Env: Check Local Leaks`, `Env: Check Suppressions`, `Env: Check Tasks Conformance`, `Roadmap: Generate & Check`, `Fix: Generate All Roadmaps`, `Show: Summary Statistics`, `Show: Summary Statistics (Validate All)` and `Show: Results Summary (Validate All)`; Prettier and codespell pass `--ignore-path .gitignore`, so gitignored paths are not linted.
  - **`.npmrc` (new)**: `min-release-age=7`, a 7-day release-age wait for every npm and npx resolve.
  - **`pyproject.toml`**: `[tool.uv] exclude-newer = "7 days"`, the same wait for uv resolves; codespell `skip` adds `.workbench`, `local_only`, `mutants`, `scratch`, `temp_check`, `CLAUDE.md` and `uv.lock`.
  - **`package.json` lock (`package-lock.json`)**: `prettier` and `prettier-plugin-sort-json` move from exact to caret ranges; the lock resolves `prettier` 3.9.10.

## [2.0.18-dev3] - 2026-11-09 - Dependabot CI Bumps; CodeQL, HASSFest, Python

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.38.2 to 4.39.1 #83
- Bump github/codeql-action/init from 4.38.2 to 4.39.1 #80
- Bump actions/setup-python from 7.0.0 to 7.1.0 #82
- Bump home-assistant/actions/hassfest from 58bff37c8947f690ace498be413a9b78d6f30f93 to 86d4564712fa02543c808e3a693dd04f9d3f8361 #81

## [2.0.18-dev2] - 2026-11-09 - CI Bumps; Host-Tooling Sync With a 7-Day Release Wait; CI Test Harness Now pytest-homeassistant

### Summary

Four inline CI pins in `validate-specific.yaml` move to the dev-workbench version matrix, and the host-tooling sync brings the 7-day release-age wait, the host tools check and new summary tasks. The test harness that CI installs changes from `pytest-homeassistant-custom-component` (PHACC) to `pytest-homeassistant` (PytestHA) through each integration's synced `.validate/requirements_test.txt`; this repository's workflow files need no change for it.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.30.1 to 1.31.1
- **Validate Bump**: Update `ruff` from 0.16.10 to 0.17.3
- **Validate Bump**: Update `mypy` from 2.4.0 to 2.4.1
- **Validate Bump**: Update `check-jsonschema` from 0.38.2 to 0.39.0
- **Validate Bump**: Update `prettier` from 3.6.2 to 3.9.10

### Changed

- **CI Test Harness (`.github/workflows/validate-specific.yaml:148`, `:272`)**: PHACC replaced by `pytest-homeassistant`, published from home-assistant/core and versioned with HA. PHACC's last release (0.13.375) pins `homeassistant==2026.10.4` and cannot be imported on HA 2026.11. The pytest and mypy jobs install `.validate/requirements_test.txt`, which each integration receives from `dev-workbench/workbench/python/requirements_test.txt` and which now lists `pytest-homeassistant` unversioned; CI resolves the latest harness and the HA version that harness pins exactly. The workflow files are unchanged; the change reaches CI when each integration commits its synced requirements file (dev-workbench v302; `shared/SharedNotes/issues/x_project/per_project_pytest_passing_on_pyha_in_its_own_devcontainer.md`).
- **Inline CI Pins Written From the Matrix**: the four inline `pip install name==version` pins above are written by `check_tool_drift.py --apply` from `dev-workbench/workbench/matrix/version_matrix.json` (dev-workbench v302); the `Action` pins of codespell and yamllint are not touched.
- **Host Tooling**: updated via shared sync from `dev-workbench/host-tooling/`.
  - **`.vscode/tasks.json`**: new tasks `Env: Check Host Tools`, `Env: Check Local Leaks`, `Env: Check Suppressions`, `Env: Check Tasks Conformance`, `Roadmap: Generate & Check`, `Fix: Generate All Roadmaps`, `Show: Summary Statistics`, `Show: Summary Statistics (Validate All)` and `Show: Results Summary (Validate All)`; Prettier and codespell pass `--ignore-path .gitignore`, so gitignored paths are not linted.
  - **`.npmrc` (new)**: `min-release-age=7`, a 7-day release-age wait for every npm and npx resolve.
  - **`pyproject.toml`**: `[tool.uv] exclude-newer = "7 days"`, the same wait for uv resolves; codespell `skip` adds `.workbench`, `local_only`, `mutants`, `scratch`, `temp_check`, `CLAUDE.md` and `uv.lock`.
  - **`package.json` lock (`package-lock.json`)**: `prettier` and `prettier-plugin-sort-json` move from exact to caret ranges; the lock resolves `prettier` 3.9.10.
  - **`.gitignore`**: adds `.hypothesis/`.
  - **`.validate/.prettierignore`**: adds `../.workbench/`.

## [2.0.18-dev1] - 2026-10-12 - CI Bump ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.9 to 0.17.0

### Changed

- **Host Tooling**: Updated via shared sync.
  - **`tasks.json`**: Updated to provide better on-screen output, and avoid false positives (that is hidden failures).

## [2.0.17] - 2026-10-04 - CI Bump ruff, mypy, zizmor, jsonschema. Dependabot Bump CodeQL

### Bumps

- **Validate Bump**: Update `zizmor` from 1.30.0 to 1.30.1
- **Validate Bump**: Update `mypy` from 2.3.1 to 2.4.0
- **Validate Bump**: Update `ruff` from 0.16.6 to 0.16.9
- **Validate Bump**: Update `check-jsonschema` from 0.38.0 to 0.38.2

### Dependabot Bumps

- Bump `github/codeql-action/init` from 4.37.9 to 4.38.2 (#71)
- Bump `github/codeql-action/analyze` from 4.37.9 to 4.38.2 (#70)

## [2.0.16] - 2026-09-13 - Drop Prettier Formatting of Markdown Files

### Changed

- **No Prettier on Markdown**: As part of the local CI process, `prettier` was used to format markdown `.md` files, as well as `JSON`, `YAML` and Python files. This caused table formatting oscillation issues, with markdownlint creating compact tables, and prettier reformatting them to fully padded. Determined that the HA core approach (which is where our local CI guidance comes from) is to exclude markdown files from `prettier`, which we have now done as well.
- **CI Prettier Check**: Updated `Prettier Format Check` step in `.github/workflows/validate-specific.yaml` to check `"**/*.{json,yaml,yml}"`, dropping `*.md` files so GitHub CI runs do not fail on markdown formatting across repositories.

## [2.0.15] - 2026-09-12 - Release - Self-Repository Syntax, Toolchain Bumps & HA Ruff Alignment

### Changed

- **Self-Repository Syntax**: Updated intra-repository workflow calls in `validate-self.yaml` and `validate.yaml` to use GitHub's dedicated `$/...` self-repository syntax instead of `./...`, ensuring reusable workflows resolve immutably against the executing commit rather than runner workspace filesystem state.
- **Ruff Rules Alignment**: Expanded shared lint configuration to align with Home Assistant Core parameter sub-tables, adding McCabe complexity checks (max 25), helper shortcut lists, and banned legacy APIs.
- **Tasks**: Added `Env: Check Queue Format` validation task to check cross-project issues queue formatting.
- **Gitignore**: Added `.mdbase/` (Obsidian) and `.coverage.*` (coverage temporary files) to `.gitignore`.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.29.0 to 1.30.0
- **Validate Bump**: Update `ruff` from 0.16.3 to 0.16.6
- **Validate Bump**: Update `mypy` from 2.3.0 to 2.3.1

### Dependabot Bumps

- Bump `github/codeql-action/init` from 4.37.6 to 4.37.9 (#62)
- Bump `github/codeql-action/analyze` from 4.37.6 to 4.37.9 (#63)
- Bump `hassfest` from a7c616ce81ccda50150bf1595786c71b1883fabb to 58bff37c8947f690ace498be413a9b78d6f30f93 #64

## [2.0.15-dev5] - 2026-09-12 - CI Adopt GitHub Self-Repository Syntax

### Dependabot Bumps

- Bump `github/codeql-action/init` from 4.37.7 to 4.37.9 (#62)
- Bump `github/codeql-action/analyze` from 4.37.7 to 4.37.9 (#63)
- Bump `hassfest` from a7c616ce81ccda50150bf1595786c71b1883fabb to 58bff37c8947f690ace498be413a9b78d6f30f93 #64

## [2.0.15-dev4] - 2026-09-12 - CI Adopt GitHub Self-Repository Syntax

### Changed

- **Self-Repository Syntax Adoption**: Updated internal reusable workflow calls to use GitHub's dedicated self-repository syntax (`$/...` instead of `./...`), resolving Zizmor `self-repository` security findings:
  - `.github/workflows/validate-self.yaml`: Changed `uses: ./.github/workflows/validate.yaml` to `uses: $/.github/workflows/validate.yaml`.
  - `.github/workflows/validate.yaml`: Changed `uses: ./.github/workflows/validate-specific.yaml` to `uses: $/.github/workflows/validate-specific.yaml`.
  - This ensures intra-repo workflow calls resolve immutably against the executing ref/commit rather than runner workspace filesystem state.

## [2.0.15-dev3] - 2026-09-12 - CI Bump ruff zizmor

### Bumps

- **Validate Bump**: Update `zizmor` from 1.29.0 to 1.30.0
- **Validate Bump**: Update `ruff` from 0.16.3 to 0.16.6

## [2.0.15-dev3] - 2026-09-05 - CI Bump ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.3 to 0.16.5

## [2.0.15-dev2] - 2026-08-27 - Dependabot Bump CodeQL from 4.37.6 to 4.37.7

### Bumps

- **Dependabot Bump**: Bump `github/codeql-action/init` from 4.37.6 to 4.37.7- #59
- **Dependabot Bump**: Bump `github/codeql-action/analyze` from 4.37.6 to 4.37.7- #58

## [2.0.15-dev1] - 2026-08-27 - Bump MyPy; Ruff rules HA alignment; gitignore update; Issues Queue task

### Bumps

- **Validate Bump**: Update `mypy` from 2.3.0 to 2.3.1

### Changed

- **Ruff Rules Alignment**: Adopted Home Assistant Core's full parameter configuration sub-tables in shared lint configuration, enabling active enforcement of HA module import aliases and banned legacy APIs. This includes:
  - McCabe complexity check, set to max 25.
  - Helper shortcut list
  - Banned APIs
- **`tasks.json`**: Added `Env: Check Queue Format` task to `Validate All`, to check cross project issues queue.
- **gitignore**: Updated `.gitignore`to add `.mdbase/` an Obsidian folder.
- **gitignore**: Updated `.gitignore`to add `.coverage.*`, to prevent commits of pytest coverage temp files.

## [2.0.14] - 2026-08-21 - Release - CI Bump ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.2 to 0.16.3

## [2.0.14-dev3] - 2026-08-21 - CI Bump ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.2 to 0.16.3

### Changed

- **Host Tooling**: Updated via shared sync. Does not affect this repo, but changes are brought over via shared sync.
  - **`tasks.json`**: Updated for Sensor Manifest Tasks
  - **`pyproject.toml`**: Updated to remove uv no python warnings

## [2.0.14-dev2] - 2026-08-18 - Shared Sync Update Does Not Impact This Project

### Changed

- **Host Tooling**: Updated via shared sync. Does not affect this repo, but changes are brought over via shared sync.
  - **`tasks.json`**: Added `Env: Check Prompt Cadence`, `Env: Check Sensor Manifest` Tasks to `Validate All`, to check last used dates of shared prompts, and to validate project sensors versus HA. Updated to ensure `pytest` & coverage run on all `script/` and `workbench/` .py files.
  - Compacted the comments section on some tool config files. Retain key info (e.g. do not edit copies of shared sync files, go to source), but more readable.

## [2.0.12] - 2026-08-16 - Release - CI Bump ruff codeql hassfest

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.1 to 0.16.2

### Dependabot Bumps

- Bump codeql from 4.37.3 to 4.37.6 #54 #55
- Bump hassfest from ab22029681aa532bfe7de5774a9972d67bfbd2c0 to a7c616ce81ccda50150bf1595786c71b1883fabb #51

## [2.0.12-dev1] - 2026-08-16 - Release - CI Bump ruff codeql hassfest

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.1 to 0.16.2

### Dependabot Bumps

- Bump codeql from 4.37.3 to 4.37.6 #54 #55
- Bump hassfest from ab22029681aa532bfe7de5774a9972d67bfbd2c0 to a7c616ce81ccda50150bf1595786c71b1883fabb #51

## [2.0.11] - 2026-08-14 - Release - CI Bumps zizmor mypy ruff jsonschema

### Bumps

- **Validate Bump**: Update `zizmor` from 1.28.0 to 1.29.0
- **Validate Bump**: Update `mypy` from 2.1.0 to 2.3.0
- **Validate Bump**: Update `ruff` from 0.16.0 to 0.16.1
- **Validate Bump**: Update `check-jsonschema` from 0.37.4 to 0.38.0

## [2.0.11-dev2] - 2026-08-14 - CI Bumps Zizmor MyPy JSONSchema PHACC; AGENTS.md

### Bumps

- **Validate Bump**: Update `zizmor` from 1.28.0 to 1.29.0
- **Validate Bump**: Update `mypy` from 2.1.0 to 2.3.0
- **Validate Bump**: Update `check-jsonschema` from 0.37.4 to 0.38.0

### Changed

- **`AGENTS.md`**: Fixed bad link and added No git section.

## [2.0.11-dev1] - 2026-08-07 - Bump `ruff`

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.0 to 0.16.1

## [2.0.10] - 2026-08-07 - Release - `release.yaml` to Add zips

### Added

- **Release Workflow**: New shared `release.yaml` packages an integration's `custom_components/<name>/` directory into a zip and attaches it to a published GitHub release, so HACS downloads one release asset instead of individual files. This makes GitHub's asset `download_count` a usable install signal — with per-file downloads there was nothing to count. Called via `workflow_call` with `component_name` and `tag`; the asset defaults to `<component_name>.zip`. It refuses to publish if `manifest.json` disagrees with the release tag, or if `hacs.json` is not configured for zip releases.

### Action Required

- **Consuming projects must opt in** — nothing changes until they do. Add a `release.yaml` stub triggered on `release: [published]`, grant that job `contents: write` (every other shared workflow needs only `contents: read`, so this block is easy to forget and the run fails without it), and add `zip_release: true` and `filename` to `hacs.json`. No new secret is needed; the automatic `GITHUB_TOKEN` covers it. Releases published before opting in are unaffected and keep installing normally.

### Changed

- **Local CI**: Shared sync changes with no effect on this repo's own validation — `.validate/pyproject_common.toml` gained in-line comments warning against local edits of synced files plus the latest HA `ruff` inclusions and exclusions, `.gitignore` now ignores `mutants/` for `mutmut`, and `tasks.json` reports branch coverage for `pytest`.

## [2.0.10-dev3] - 2026-08-07 - Shared Release Workflow HACS Zip

### Added

- **`release.yaml`**: New shared reusable workflow (`workflow_call`) that builds a HACS-compatible zip of an integration's custom component and attaches it to a published GitHub release. Added because a release asset's `download_count` is the only download signal GitHub exposes — a per-file HACS download is invisible, which is why install counts read zero.
  - **Inputs**: `component_name` (required), `tag` (required), `asset_name` (optional, defaults to `<component_name>.zip`).
  - **Permissions**: workflow-level `contents: read`; the single `zip_release` job declares `contents: write` to upload the asset. This is the first shared workflow that requires more than read, so calling stubs must grant `contents: write` at job level — a called workflow can never exceed the caller job's grant.
  - **Token**: uses the automatic `secrets.GITHUB_TOKEN`, which reaches a called workflow without being declared under `secrets:` or passed via `secrets: inherit`. No new secret is required; this is unrelated to `GIST_SECRET`, which is a real PAT because it touches a Gist outside the repo.
  - **Archive layout**: zips from inside `custom_components/<component_name>/` so `manifest.json` sits at the archive root. HACS runs `zip_file.extractall(content.path.local)` directly into `custom_components/<domain>/`, so a nested top-level folder would produce a broken install.
  - **Guards**: fails if `manifest.json` version does not equal the tag minus a leading `v`; fails if `hacs.json` lacks `zip_release: true` or its `filename` does not match the asset name; asserts `manifest.json` is at the archive root before uploading. The `hacs.json` guard matters because that misconfiguration fails silently — HACS falls back to per-file download and the asset is never requested.
  - **Conventions**: `actions/checkout` pinned by SHA with a `# Tag @v7.0.1` comment and `persist-credentials: false`; no `${{ }}` interpolation inside `run:` blocks (all values arrive via `env:`) so `zizmor --pedantic` stays clean.

### Notes

- **Consumer requirements**: a calling project adds a `release.yaml` stub triggered on `release: [published]` and adds `zip_release: true` plus `filename` to `hacs.json`. `hide_default_branch: true` should already be set, otherwise users can install from the default branch and bypass the asset entirely.
- **Existing tags are unaffected**: HACS fetches `hacs.json` per-ref (`raw.githubusercontent.com/{repo}/{target_version}/hacs.json`), so releases cut before the switch keep installing by per-file download and continue to work. Backfilling zips onto old releases is pointless — those tags' manifests never instruct HACS to look for an asset.
- **First zip release re-downloads for every current user**, since HACS treats it as an update. That produces a one-off count roughly equal to the live install base; afterwards the number tracks update velocity, not installs.

## [2.0.10-dev2] - 2026-08-06 - Tasks.json; .gitignore

### Changed

- **Local CI**: These changes do not directly impact this repo but are shared/sync changes.
  - `.gitignore`: Updated to add `mutants/`for `mutmut` testing.
  - `tasks.json`: Updated to include branch coverage for `pytest` coverage.

## [2.0.10-dev1] - 2026-08-04 - Local CI Sync Add Do Not Edit Comments

### Changed

- **Local CI**: These changes do not directly impact this repo but are shared/sync changes.
  - Local CI sync for `.validate\pyproject_common.toml` to add in-line comments to prevent local editing of sync shared files.
  - Updated with latest HA `ruff` inclusions and exclusions.

## [2.0.9] - 2026-08-02 - Release - Changelog ToC Dependabot Bumps CodeQL Python HASSFest

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.37.1 to 4.37.3 - #48
- Bump home-assistant/actions/hassfest from e3fb68ebda13d88a0d695082f471ba2c83d025fb to ab22029681aa532bfe7de5774a9972d67bfbd2c0 - #47
- Bump github/codeql-action/init from 4.37.1 to 4.37.3 - #46
- Bump actions/setup-python from 6.3.0 to 7.0.0 - #45

### Changed

- **`changelog_local` ToC**: Added table of contents to `changelog_local` (top-of-file) and to the end of `CHANGELOG` and updated release headers in `changelog_local` for readability.

## [2.0.9-dev2] - 2026-08-02 - Dependabot Bumps to CodeQL Python HASSFest

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.37.1 to 4.37.3 - #48
- Bump home-assistant/actions/hassfest from e3fb68ebda13d88a0d695082f471ba2c83d025fb to ab22029681aa532bfe7de5774a9972d67bfbd2c0 - #47
- Bump github/codeql-action/init from 4.37.1 to 4.37.3 - #46
- Bump actions/setup-python from 6.3.0 to 7.0.0 - #45

## [2.0.9-dev1] - 2026-08-02 - Changelog_Local Table of Contents

### Changed

- **`changelog_local` ToC**: Added table of contents to `changelog_local` (top-of-file) and to the end of `CHANGELOG` and updated release headers in `changelog_local` for readability.

## [2.0.8] - 2026-08-01 - Release - Docs CI Bumps Ruff Zizmor

### Bumps

- **Validate Bump**: Update `ruff` from 0.15.21 to 0.16.0
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0

### Changed

- **Docs**: Updated README.md and AGENTS.md to bring them into sync and remove reference to inactive projects.

## [2.0.8-dev3] - 2026-07-30 - CI Bump Ruff Zizmor

### Bumps

- **Validate Bump**: Update `ruff` from 0.15.22 to 0.16.0
  - Requires release. Ruff is now passing locally and failing on github because of the mismatch.
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0

## [2.0.8-dev2] - 2026-07-26 - CI Bump Ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.15.21 to 0.15.22

## [2.0.8-dev1] - 2026-07-26 - Docs README and AGENTS

### Changed

- **Docs**: Updated README.md and AGENTS.md to bring them into sync and remove reference to inactive projects.

---

## [2.0.7] - 2026-07-26 - Release - Sync Docs CI Bumps

### Changed

- **Docs**: Updated AGENTS.md to clarify the complex two-character emojis should not be used in README or similar files as it can cause issues with markdown lint and github link formatting.
- **Sync Updated**: Updated (refactored) the Shared CI sync script and added PowerShell Linting. NO effect on this repo, but did push files.

### Bumps

- **#42**: Bump home-assistant/actions/hassfest from f4ca6f671bd429efb108c0f2fa0ae8af0215986c to e3fb68ebda13d88a0d695082f471ba2c83d025fb
- **#41**: Bump actions/checkout from 7.0.0 to 7.0.1
- **#40**: Bump github/codeql-action/analyze from 4.36.2 to 4.37.1
- **#39**: Bump github/codeql-action/init from 4.36.2 to 4.37.1
- **#36**: Bump schneegans/dynamic-badges-action from 1.8.0 to 1.9.0
- **Validate Bump**: Update Ruff from 0.15.20 to 0.15.21
- **Dependabot**: Bump CodeQL from 4.36.2 to 4.36.3 (PR #34 #35)

## [2.0.7-dev6] - 2026-07-26 - Dependabot Bumps

### Bumps

- **#42**: Bump home-assistant/actions/hassfest from f4ca6f671bd429efb108c0f2fa0ae8af0215986c to e3fb68ebda13d88a0d695082f471ba2c83d025fb
- **#41**: Bump actions/checkout from 7.0.0 to 7.0.1
- **#40**: Bump github/codeql-action/analyze from 4.36.2 to 4.37.1
- **#39**: Bump github/codeql-action/init from 4.36.2 to 4.37.1
- **#36**: Bump schneegans/dynamic-badges-action from 1.8.0 to 1.9.0

## [2.0.7-dev5] - 2026-07-23 - No Complex Emoji

### Changed

- **Docs**: Updated AGENTS.md to clarify the complex two-character emojis should not be used in README or similar files as it can cause issues with markdown lint and github link formatting.

## [2.0.7-dev4] - 2026-07-17 - CI Bump Ruff

### Bumps

- **Validate Bump**: Update Ruff from 0.15.20 to 0.15.21

## [2.0.7-dev2] - 2026-07-12 - Dependabot Bump CodeQL

### Bumps

- **Dependabot**: Bump CodeQL from 4.36.2 to 4.36.3 (PR #34 #35)

## [2.0.7-dev1] - 2026-07-09 - Sync Updated

### Changed

- **Sync Updated**: Updated (refactored) the Shared CI sync script and added PowerShell Linting. NO effect on this repo, but did push files.

## [2.0.6] - 2026-07-06 - Ruff Checks Extended CI Bumps

### Changed

- **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range.

### Bumps

- **Validate Bump**: Update Ruff from 0.15.19 to 0.15.20
- **Dependabot Bump**: Bump Setup-Python via SHA from v6.2.0 to v6.3.0 (PR #6)

## [2.0.6-dev3] - 2026-07-06 - Ruff Checks Extended

### Changed

- **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range.

## [2.0.6-dev2] - 2026-07-03 - CI Bump

### Bumps

- **Validate Bump**: Update Ruff from 0.15.19 to 0.15.20

## [2.0.6-dev1] - 2026-07-02 - CI Bump

### Bumps

- **Dependabot Bump**: Bump Setup-Python via SHA from v6.2.0 to v6.3.0 (PR #6)

## [2.0.5] - 2026-07-02 - YAMLLint Zizmor Docs CI Bumps

### Changed

- **YAML Lint**: Added "document-start: disable" to .yamllint rule file, to stop warns/fails for "no --- at document start", which brings it in line with Home Assistant.
- **YAML Files**: Updated YAML files to remove any "---" document starts added.
- **Doc Update**: Updated README and AGENTS with note on the self-validation
- **gitignore**: Updated .gitignore file (scratch folder)

### Bumps

- **Validate Bump**: Bumped Ruff from 0.15.16 to 0.15.19
- **Validate Bump**: Bumped check-jsonschema from 0.37.2 to 0.37.4
- **Dependabot Bump**: Bump HASSfest Master via SHA (PR #29)
- **Dependabot Bump**: Bump Checkout from v4.3.1 to v7.0.0 via SHA (PR #30)
- **Dependabot Bump**: Bump Setup-Python via SHA from v5.6.0 to v6.2.0 (PR #6)

### Added

- **zizmor ignore adhoc-packages**: Added "# zizmor: ignore[adhoc-packages]" to .github/workflows/validate-specific.yaml to ignore low risk Zizmor issue "ad-hoc installation of packages / installs a package outside of a lockfile", flagged for "npm install prettier@3.6.2 prettier-plugin-sort-json@4.2.0". Explored other options, but to change this to an action with a pinned SHA would work for Prettier but not for prettier-plugin-sort-json which is Home Assistant specific.

## [2.0.5-dev6] - 2026-07-02 - CI Bumps

### Changed

- **Validate Bump**: Bumped Ruff from 0.15.18 to 0.15.19
- **Validate Bump**: Bumped check-jsonschema from 0.37.2 to 0.37.4

## [2.0.5-dev5] - 2026-06-29 - CI Bump

### Changed

- **Validate Bump**: Bumped Ruff from 0.15.17 to 0.15.18

## [2.0.5-dev4] - 2026-06-27 - YAML Lint

### Summary

- **All about YAML Lint**: Multiple YAML Lint local validation warns/fails in the ha-dev-pf stub repo highlighted some shortcomings with YAML Lint implementation. Updated to avoid need for "---" at the top of every YAML file, which is a YAML standard, but NOT the HA standard. Also updated to only run on git tracked files (avoids linting devcon files for example).

### Changed

- **YAML Lint**: Added "document-start: disable" to .yamllint rule file, to stop warns/fails for "no --- at document start", which brings it in line with Home Assistant.
- **YAML Files**: Updated YAML files to remove any "---" document starts added.
- **Tasks.json**: Updated tasks.json, via hosts-tooling so that YAML-Lint only runs on git tracked files.

## [2.0.5-dev3] - 2026-06-22 - Zizmor ignore adhoc-packages CI Bump

### Added

- **zizmor ignore adhoc-packages**: Added "# zizmor: ignore[adhoc-packages]" to .github/workflows/validate-specific.yaml to ignore low risk Zizmor issue "ad-hoc installation of packages / installs a package outside of a lockfile", flagged for "npm install prettier@3.6.2 prettier-plugin-sort-json@4.2.0". Explored other options, but to change this to an action with a pinned SHA would work for Prettier but not for prettier-plugin-sort-json which is Home Assistant specific.

### Changed

- **Bump**: Bumped Ruff from 0.15.16 to 0.15.17

## [2.0.5-dev2] - 2026-06-22 - Docs README AGENTS

### Changed

- **Doc Update**: Updated README and AGENTS with note on the self-validation

## [2.0.5-dev1] - 2026-06-22 - gitignore

### Changed

- **gitignore**: Updated .gitignore file (scratch folder)

## [2.0.4] - 2026-06-20 - Validate-Self CI Bumps

### Added

- **Validate-Self**: Added a Standard validation category for basic validation, and validate-self.yaml to run this internally on this repo.

### Changed

- **Dependabot**: Bump CodeQL from 3.36.2 to 4.36.2 (PR #27)

## [2.0.4-dev5] - 2026-06-20 - Validate-Self

### Added

- **Validate-Self**: Added a Standard validation category for basic validation, and validate-self.yaml to run this internally on this repo.

## [2.0.4-dev4] - 2026-06-20 - CI Bump

### Changed

- **Dependabot**: Bump CodeQL from 3.36.2 to 4.36.2 (PR #27)

## [2.0.4-dev3] - 2026-06-18 - Host Tooling Alignment

### Changed

- **Host Tooling Alignment**: Updated the Host Tooling alignment/sync, removed per repo differences.

## [2.0.4-dev2] - 2026-06-15 - Tasks.json Color Coding

### Added

- **Tasks.json Color Coding**: Improved local CI tasks.json with color coded output for Validate tasks e.g. "Passed" in Green.

## [2.0.4-dev1] - 2026-06-15 - Documentation

### Changed

- **Documentation**: Updated doc files.

## [2.0.3] - 2026-06-15 - Coverage Report (old) Removed Permissions Simplified

### Changed

- **Permissions simplified**: Removing `MishaKav/pytest-coverage-comment` eliminated the need for `pull-requests: write` across the entire call chain. `test_val` now declares only `contents: read`. The `specific` job in `validate.yaml` likewise reverts to `contents: read` only. All 5 integration stubs no longer need a job-level permissions block — the workflow-level `permissions: contents: read` is sufficient.

### Removed

- **Coverage Report**: Removed the coverage report as it required extra permissions and is separate to the coverage badge, which is what is really required.
- **`MishaKav/pytest-coverage-comment`**: Removed from `test_val`. This action posted a formatted coverage report as a PR/commit comment using the GITHUB_TOKEN, requiring `pull-requests: write` through the entire call chain and generating commit comment emails on push events. The Gist-backed README badge (`schneegans/dynamic-badges-action`) is unaffected and continues to work. See `docs/pytest_coverage_comment_mail.md` for re-enablement details.
- **`--cov-report=xml` and `--junitxml=pytest.xml`** from the pytest command — these flags only existed to feed `pytest-coverage-comment`.

## [2.0.2] - 2026-06-15 - Local Zizmor and Permissions

### Added

- **Local Zizmor**: Added local Zizmor audit which flagged several issues requiring permissions changes or clarifications.

### Changed

- **Permissions**: Added explicit `permissions: contents: read` at workflow level to both `validate.yaml` and `validate-specific.yaml`. Added job-level `permissions: contents: read` to all 9 jobs in `validate-specific.yaml`; `test_val` additionally declares `pull-requests: write` (required by `MishaKav/pytest-coverage-comment` for posting PR comments). The `specific` job in `validate.yaml` declares `contents: read, pull-requests: write` to pass that permission through to `test_val`. Eliminates all zizmor `excessive-permissions` and `undocumented-permissions` findings on the shared workflows.

## [2.0.1] - 2026-06-15 - Gist Secrets Permissions

### Changed

- **Permissions**: Removed workflow-level `permissions: contents: read` from `validate-specific.yaml` and the job-level `permissions` block from `test_val`. Permissions now flow through unchanged from the calling stub. The previous declarations caused a parse-time rejection by GitHub Actions for the theme stub chain (`test_val`'s `contents: write` request exceeded the theme stub's `contents: read` grant), and silently downgraded integration stubs' `contents: write` to `contents: read` before `test_val` tried to re-escalate it. [avoids zizmor failures]
- **Secrets — integration stubs**: `secrets: inherit` replaced with explicit `secrets: GIST_SECRET: ${{ secrets.GIST_SECRET }}` in `validate.yaml` (master) and all five integration stubs. Resolves zizmor `secrets-inherit` audit warning (High confidence). Reverts the broad `secrets: inherit` pattern introduced in v2.0.0.
- **Secrets — theme stub**: `secrets: inherit` removed entirely. The theme has no secrets to pass; `GIST_SECRET` is integration-only and marked `required: false` in the shared workflow.

## [2.0.0] - 2026-06-15 - Validate Specific Separated Theme Support All Checks Blocking

### Added

- **`validate-specific.yaml`**: New workflow containing all 9 category-controlled jobs (`zizmor`, `hassfest`, `hacs_val`, `py_val`, `test_val`, `file_val`, `codespell`, `mypy_val`, `structure_val`).
- **Theme support**: `hacs_val` passes `category` input through to the HACS action. `structure_val` runs for theme projects only. `hassfest`, `py_val`, `test_val`, `mypy_val` run for integration only. `file_val`, `codespell`, `zizmor` run for all.
- **`category` input**: New optional input (default: `integration`) on `validate.yaml` and `validate-specific.yaml` to control which jobs run per project type.

### Changed

- **Workflow architecture**: Split single `validate.yaml` into two-file architecture — `validate.yaml` (master entry point) and `validate-specific.yaml` (all jobs). Project stubs continue to call `validate.yaml` only.
- **`component_name` and `gist_id` inputs**: Changed from required to optional (default `""`).
- **Secrets**: Changed from explicit `GIST_SECRET` secret declaration to `secrets: inherit` pattern. All project stubs updated accordingly.
- **YAML check**: Switched from inline `config_data: "{extends: relaxed}"` to `config_file: .validate/.yamllint` — aligns CI with local devcontainer validation.
- **Codespell**: Both project types now auto-discover config from `pyproject.toml [tool.codespell]`; removed `path_to_config_file` conditional.
- **Zizmor**: Now blocking (`continue-on-error: false`).
- **Mypy**: Now blocking (`continue-on-error: false`).
- **Integration stubs** (`ha-huawei-lte`, `ha-tplink-router-5g-monitor`): Migrated from standalone job definitions to shared workflow stubs.

## [1.1.4-dev2] - 2026-06-15 - Formatting

### Changed

- **Formatting**: Applied newly added formatting fixes (via tasks.json) to repo files.

## [1.1.4-dev1] - 2026-06-15 - Local Validation

### Added

- **Validation**: Added local tasks.json, via Shared system, for Ruff, Prettier, Codespell and Markdown Lint validation and formatting.

## [1.1.3] - 2026-06-14 - CodeQL Permissions

### Changed

- **CodeQL**: Clarified CodeQL permissions, required for ZizMor

## [1.1.2] - 2026-06-14 - Shared CodeQL

### Changed

- **CodeQL**: Added a shared CodeQL validation config, to be called used by each project

## [1.1.1] - 2026-06-14 - Validation Config

### Changed

- **Validation Config**: Fixed use of .prettierrc.json

## [1.1.0] - 2026-06-14 - Validation Config and Link Check

### Changed

- **Link Check**: Updated markdown-link-check to ignore .notes/ and .shared/ links in projects as these are excluded.
- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors

## [1.0.9] - 2026-06-14 - Docs gitignore License CI Bumps

### Changed

- **DependaBot**: Bumped HASSFest Sha to latest
- **DependaBot**: Bumped HACS Sha to Latest (v6.0.3)
- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.16
- **Documentation**: Updated README
- **.gitignore**: Multiple updates to .gitignore

### Added

- **License**: Added Apache 2.0 License
- **AGENTS.md**: Added AGENTS.md to repo root.
- **ChangeLog_Local**: Added Local ChangeLog for detailed history

## [1.0.9-dev2] - 2026-06-13 - CI Bump

### Changed

- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.16

## [1.0.9-dev1] - 2026-06-12 - Docs gitignore

### Changed

- **Documentation**: Updated README
- **.gitignore**: Multiple updates to .gitignore for Obsidian, Code Artifacts and Agent artifacts, incl. general, recommended and forward looking adds

### Added

- **License**: Added Apache 2.0 License
- **CLAUDE.md**: Added Claude.md to repo root.
- **ChangeLog_Local**: Added Local ChangeLog for detailed history

## [1.0.8] - 2026-06-11 - CI Bump Hassfest

### Changed

- **DependaBot**: Bumped HASSFest correctly

## [1.0.7] - 2026-06-10 - CI Bump Hassfest

### Changed

- **DependaBot**: Bumped HASSFest

## [1.0.6] - 2026-06-10 - CI Bump Ruff

### Changed

- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.15

## [1.0.5] - 2026-05-27 - CI Pins

### Changed

- **Pins**: Pinned versions for ruff, mypy and jsonschema. UNclear whether they should be deployed. For review.

## [1.0.4] - 2026-05-24 - CI Bump Zizmor

### Changed

- **DependaBot**: Bump zizmor from 1.24.1 to 1.25.2

## [1.0.3] - 2026-05-24 - Continue on Error OFF CI Bumps

### Changed

- **Continue on Error**: This was ON for MyPy and ZizMor. Now OFF, errors will be flagged and stop.
- **DependaBot**: Bump codespell-project/actions-codespell from 2.1 to 2.2
- **DependaBot**: Bump schneegans/dynamic-badges-action from 1.7.0 to 1.8.0

## [1.0.2] - 2026-05-09- From Tags to SHA Hashes

### Changed

- **Hashes**: Moved from action tags to hashes for security.

## [1.0.1] - 2026-05-09 - Initial Release

### Added

- **Initial Release**: Shared validation

---

### Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Document Audit Status

- **Callout Added**: 2026-12-07; canonical Authoring Rules block added (CF-101, CF-201, CF-202, CF-203)
- **Entries**: entries dated before 2026-12-07 are not rewritten (`changelog_format.md` §3, records the correction rather than erasing it)
- **Specification**: Follows `changelog_format.md` (maintainer engineering voice; zero data loss)
