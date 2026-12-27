# Changelog .github Repo

All notable changes to this project will be documented in this file.

---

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

## [2.0.24] - 2026-12-23 - README Link Check: Rate-Limited Links Accepted

### Summary

The `v2.0.23` validation failed on GitHub because `github.com` answered one README link with status 429 (too many requests). The link check counted that answer as a dead link. It now accepts status 429, and links that do not exist still fail.

### Fixed

- **README link check (`.validate/.mlc_config.json`)**: Status 429 counts as a working link.

## [2.0.23] - 2026-12-23 - Release Workflow: Theme Download Asset Removed

### Summary

`v2.0.22` added a theme mode that attached the theme YAML to each release for a download count. The Home Assistant Marketplace never downloads that file, so the count would have missed Marketplace installs. The theme mode is removed, and the release workflow serves integrations only. All other `v2.0.22` updates remain.

### Removed

- **Theme releases (`release.yaml`)**: Removed the `category` input and the job that attached the theme YAML. Integration releases work as before.

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.6 to 4.39.7 (#97)
- Bump github/codeql-action/init from 4.39.6 to 4.39.7 (#96)

### Documentation

- **Release workflow (`README.md`)**: Describes integrations only, with an integration example.

## [2.0.22] - 2026-12-23 - Release Workflow: Theme Mode for the HACS Download Asset

### Summary

The shared release workflow attached a download file for integrations only, so theme releases carried no asset and HACS showed no download count for the theme. `release.yaml` now has a `theme` category that attaches the theme YAML to the release. This release also updates the shared CI pins.

### Added

- **Theme releases (`release.yaml`)**: `category: theme` attaches the theme YAML named by `filename` in `hacs.json`. The default, `integration`, builds the component zip as before.

### Bumps

- **CI Bump**: Update `zizmor` from `1.32.0` to `1.33.1`
- **CI Bump**: Update `ruff` from `0.17.5` to `0.17.7`
- **CI Bump**: Update `check-jsonschema` from `0.39.0` to `0.40.0`
- **CI Bump**: Update `mypy` from `2.4.1` to `2.5.0`
- **Validate Bump**: Update `prettier` from `3.10.1` to `3.10.3`
- **Validate Bump**: Update `prettier-plugin-sort-json` from `4.2.0` to `4.3.0`

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.39.3 to 4.39.6 (#97)
- Bump github/codeql-action/init from 4.39.3 to 4.39.6 (#96)
- Bump home-assistant/actions/hassfest from 86d4564712fa02543c808e3a693dd04f9d3f8361 to 9e9565e68f5a70d874202871f4c4064d23814235 (#91)

### Changed

- **Shared Ruff Floor (`.validate/pyproject_common.toml`)**: Raised `required-version` to `">=0.17.7"`.

### Documentation

- **Release workflow (`README.md`)**: Added `release.yaml`, its inputs and a theme example.

## [2.0.21] - 2026-11-22 - Tooling & CI: Ruff and Prettier Bumps, Queue Format Task, and Profile Copy

### Summary

Synced host validation task updates from `dev-workbench` v324, bumped `ruff` and `prettier` validation pins, and updated the PlayFaster organization profile copy.

### Bumps

- **CI Bump**: Update `ruff` from `0.17.4` to `0.17.5`
- **Validate Bump**: Update `prettier` from `3.9.10` to `3.10.1`

### Changed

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

## [2.0.14] - 2026-08-21 - Release - CI Bump ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.2 to 0.16.3

## [2.0.12] - 2026-08-16 - Release - CI Bump ruff codeql hassfest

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

## [2.0.10] - 2026-08-07 - Release - Zip Releases

### Added

- **Release Workflow**: New shared `release.yaml` packages an integration's `custom_components/<name>/` directory into a zip and attaches it to a published GitHub release, so HACS downloads one release asset instead of individual files. This makes GitHub's asset `download_count` a usable install signal — with per-file downloads there was nothing to count. Called via `workflow_call` with `component_name` and `tag`; the asset defaults to `<component_name>.zip`. It refuses to publish if `manifest.json` disagrees with the release tag, or if `hacs.json` is not configured for zip releases.

### Action Required

- **Consuming projects must opt in** — nothing changes until they do. Add a `release.yaml` stub triggered on `release: [published]`, grant that job `contents: write` (every other shared workflow needs only `contents: read`, so this block is easy to forget and the run fails without it), and add `zip_release: true` and `filename` to `hacs.json`. No new secret is needed; the automatic `GITHUB_TOKEN` covers it. Releases published before opting in are unaffected and keep installing normally.

### Changed

- **Local CI**: Shared sync changes with no effect on this repo's own validation — `.validate/pyproject_common.toml` gained in-line comments warning against local edits of synced files plus the latest HA `ruff` inclusions and exclusions, `.gitignore` now ignores `mutants/` for `mutmut`, and `tasks.json` reports branch coverage for `pytest`.

## [2.0.9] - 2026-08-02 - Release

### Dependabot Bumps

- Bump github/codeql-action/analyze from 4.37.1 to 4.37.3 - #48
- Bump home-assistant/actions/hassfest from e3fb68ebda13d88a0d695082f471ba2c83d025fb to ab22029681aa532bfe7de5774a9972d67bfbd2c0 - #47
- Bump github/codeql-action/init from 4.37.1 to 4.37.3 - #46
- Bump actions/setup-python from 6.3.0 to 7.0.0 - #45

### Changed

- **`changelog_local` ToC**: Added table of contents to `changelog_local` (top-of-file) and to the end of `CHANGELOG` and updated release headers in `changelog_local` for readability.

## [2.0.8] - 2026-08-01 - Release

### Bumps

- **Validate Bump**: Update `ruff` from 0.15.21 to 0.16.0
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0

### Changed

- **Docs**: Updated README.md and AGENTS.md to bring them into sync and remove reference to inactive projects.

## [2.0.7] - 2026-07-26 - Release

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

## [2.0.6] - 2026-07-06 - Release

### Changed

- **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range.

### Bumps

- **Validate Bump**: Update Ruff from 0.15.19 to 0.15.20
- **Dependabot Bump**: Bump Setup-Python via SHA from v6.2.0 to v6.3.0 (PR #6)

## [2.0.5] - 2026-07-02 - Release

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

## [2.0.4] - 2026-06-20 - Release

### Added

- **Validate-Self**: Added a Standard validation category for basic validation, and validate-self.yaml to run this internally on this repo.

### Changed

- **Dependabot**: Bump CodeQL from 3.36.2 to 4.36.2 (PR #27)

## [2.0.3] - 2026-06-15 - Release

### Changed

- **Permissions simplified**: Removing `MishaKav/pytest-coverage-comment` eliminated the need for `pull-requests: write` across the entire call chain. `test_val` now declares only `contents: read`. The `specific` job in `validate.yaml` likewise reverts to `contents: read` only. All 5 integration stubs no longer need a job-level permissions block — the workflow-level `permissions: contents: read` is sufficient.

### Removed

- **Coverage Report**: Removed the coverage report as it required extra permissions and is separate to the coverage badge, which is what is really required.
- **`MishaKav/pytest-coverage-comment`**: Removed from `test_val`. This action posted a formatted coverage report as a PR/commit comment using the GITHUB_TOKEN, requiring `pull-requests: write` through the entire call chain and generating commit comment emails on push events. The Gist-backed README badge (`schneegans/dynamic-badges-action`) is unaffected and continues to work. See `docs/pytest_coverage_comment_mail.md` for re-enablement details.
- **`--cov-report=xml` and `--junitxml=pytest.xml`** from the pytest command — these flags only existed to feed `pytest-coverage-comment`.

## [2.0.2] - 2026-06-15 - Release

### Added

- **Local Zizmor**: Added local Zizmor audit which flagged several issues requiring permissions changes or clarifications.

### Changed

- **Permissions**: Added explicit `permissions: contents: read` at workflow level to both `validate.yaml` and `validate-specific.yaml`. Added job-level `permissions: contents: read` to all 9 jobs in `validate-specific.yaml`; `test_val` additionally declares `pull-requests: write` (required by `MishaKav/pytest-coverage-comment` for posting PR comments). The `specific` job in `validate.yaml` declares `contents: read, pull-requests: write` to pass that permission through to `test_val`. Eliminates all zizmor `excessive-permissions` and `undocumented-permissions` findings on the shared workflows.

## [2.0.1] - 2026-06-15 - Release

### Changed

- Modified permissions to avoid zizmor failures.

## [2.0.0] - 2026-06-15 - Release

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

## [1.1.3] - 2026-06-14 - Release

### Changed

- **CodeQL**: Clarified CodeQL permissions, required for ZizMor

## [1.1.2] - 2026-06-14 - Release

### Changed

- **CodeQL**: Added a shared CodeQL validation config, to be called used by each project

## [1.1.1] - 2026-06-14 - Release

### Changed

- **Validation Config**: Fixed use of .prettierrc.json

## [1.1.0] - 2026-06-14 - Release

### Changed

- **Link Check**: Updated markdown-link-check to ignore .notes/ and .shared/ links in projects as these are excluded.
- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors

## [1.0.9] - 2026-06-14 - Release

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

## [1.0.8] - 2026-06-11 - Release

### Changed

- **DependaBot**: Bumped HASSFest correctly

## [1.0.7] - 2026-06-10 - Release

### Changed

- **DependaBot**: Bumped HASSFest

## [1.0.6] - 2026-06-10 - UNreleased

### Changed

- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.15

## [1.0.5] - 2026-05-27 - UNreleased

### Changed

- **Pins**: Pinned versions for ruff, mypy and jsonschema. UNclear whether they should be deployed. For review.

## [1.0.4] - 2026-05-24

### Changed

- **DependaBot**: Bump zizmor from 1.24.1 to 1.25.2

## [1.0.3] - 2026-05-24

### Changed

- **Continue on Error**: This was ON for MyPy and ZizMor. Now OFF, errors will be flagged and stop.
- **DependaBot**: Bump codespell-project/actions-codespell from 2.1 to 2.2
- **DependaBot**: Bump schneegans/dynamic-badges-action from 1.7.0 to 1.8.0

## [1.0.2] - 2026-05-09

### Changed

- **Hashes**: Moved from action tags to hashes for security.

## [1.0.1] - 2026-05-09

### Added

- **Initial Release**: Shared validation

---

### Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

- [Changelog .github Repo](#changelog-github-repo)
  - [\[2.0.25\] - 2026-12-27 - Release: Test Package Version Limits and Ruff Bump](#2025---2026-12-27---release-test-package-version-limits-and-ruff-bump)
  - [\[2.0.24\] - 2026-12-23 - README Link Check: Rate-Limited Links Accepted](#2024---2026-12-23---readme-link-check-rate-limited-links-accepted)
  - [\[2.0.23\] - 2026-12-23 - Release Workflow: Theme Download Asset Removed](#2023---2026-12-23---release-workflow-theme-download-asset-removed)
  - [\[2.0.22\] - 2026-12-23 - Release Workflow: Theme Mode for the HACS Download Asset](#2022---2026-12-23---release-workflow-theme-mode-for-the-hacs-download-asset)
  - [\[2.0.21\] - 2026-11-22 - Tooling \& CI: Ruff and Prettier Bumps, Queue Format Task, and Profile Copy](#2021---2026-11-22---tooling--ci-ruff-and-prettier-bumps-queue-format-task-and-profile-copy)
  - [\[2.0.20\] - 2026-11-19 - Profile README plus tasks.json](#2020---2026-11-19---profile-readme-plus-tasksjson)
  - [\[2.0.19\] - 2026-11-16 - Maintenance: Shared CI Tool Bumps and Ruff HA Core Alignment](#2019---2026-11-16---maintenance-shared-ci-tool-bumps-and-ruff-ha-core-alignment)
  - [\[2.0.18\] - Release - 2026-11-09 - CI Bumps; Dependabot CI Bumps; Host-Tooling Sync With a 7-Day Release Wait; CI Test Harness Now pytest-homeassistant](#2018---release---2026-11-09---ci-bumps-dependabot-ci-bumps-host-tooling-sync-with-a-7-day-release-wait-ci-test-harness-now-pytest-homeassistant)
  - [\[2.0.17\] - 2026-10-04 - CI Bump ruff, mypy, zizmor, jsonschema. Dependabot Bump CodeQL](#2017---2026-10-04---ci-bump-ruff-mypy-zizmor-jsonschema-dependabot-bump-codeql)
  - [\[2.0.16\] - 2026-09-13 - Drop Prettier Formatting of Markdown Files](#2016---2026-09-13---drop-prettier-formatting-of-markdown-files)
  - [\[2.0.15\] - 2026-09-12 - Release - Self-Repository Syntax, Toolchain Bumps \& HA Ruff Alignment](#2015---2026-09-12---release---self-repository-syntax-toolchain-bumps--ha-ruff-alignment)
  - [\[2.0.14\] - 2026-08-21 - Release - CI Bump ruff](#2014---2026-08-21---release---ci-bump-ruff)
  - [\[2.0.12\] - 2026-08-16 - Release - CI Bump ruff codeql hassfest](#2012---2026-08-16---release---ci-bump-ruff-codeql-hassfest)
  - [\[2.0.11\] - 2026-08-14 - Release - CI Bumps zizmor mypy ruff jsonschema](#2011---2026-08-14---release---ci-bumps-zizmor-mypy-ruff-jsonschema)
  - [\[2.0.10\] - 2026-08-07 - Release - Zip Releases](#2010---2026-08-07---release---zip-releases)
  - [\[2.0.9\] - 2026-08-02 - Release](#209---2026-08-02---release)
  - [\[2.0.8\] - 2026-08-01 - Release](#208---2026-08-01---release)
  - [\[2.0.7\] - 2026-07-26 - Release](#207---2026-07-26---release)
  - [\[2.0.6\] - 2026-07-06 - Release](#206---2026-07-06---release)
  - [\[2.0.5\] - 2026-07-02 - Release](#205---2026-07-02---release)
  - [\[2.0.4\] - 2026-06-20 - Release](#204---2026-06-20---release)
  - [\[2.0.3\] - 2026-06-15 - Release](#203---2026-06-15---release)
  - [\[2.0.2\] - 2026-06-15 - Release](#202---2026-06-15---release)
  - [\[2.0.1\] - 2026-06-15 - Release](#201---2026-06-15---release)
  - [\[2.0.0\] - 2026-06-15 - Release](#200---2026-06-15---release)
  - [\[1.1.3\] - 2026-06-14 - Release](#113---2026-06-14---release)
  - [\[1.1.2\] - 2026-06-14 - Release](#112---2026-06-14---release)
  - [\[1.1.1\] - 2026-06-14 - Release](#111---2026-06-14---release)
  - [\[1.1.0\] - 2026-06-14 - Release](#110---2026-06-14---release)
  - [\[1.0.9\] - 2026-06-14 - Release](#109---2026-06-14---release)
  - [\[1.0.8\] - 2026-06-11 - Release](#108---2026-06-11---release)
  - [\[1.0.7\] - 2026-06-10 - Release](#107---2026-06-10---release)
  - [\[1.0.6\] - 2026-06-10 - UNreleased](#106---2026-06-10---unreleased)
  - [\[1.0.5\] - 2026-05-27 - UNreleased](#105---2026-05-27---unreleased)
  - [\[1.0.4\] - 2026-05-24](#104---2026-05-24)
  - [\[1.0.3\] - 2026-05-24](#103---2026-05-24)
  - [\[1.0.2\] - 2026-05-09](#102---2026-05-09)
  - [\[1.0.1\] - 2026-05-09](#101---2026-05-09)
