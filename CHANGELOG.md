# Changelog

This changelog shows the current release only.
Older releases are available as git tags on GitHub Releases.
## [3.1.0] - 2026-12-13

### Added

- *(dx)* Add standard install/uninstall scripts, AGENTS.md, and vision-arwaky bin symlink
- *(cli)* Ensure vision-arwaky and va script entrypoints

### Fixed

- Retry transient VLM HTTP 400 (5s pause) + cap VLM concurrency at 4
- *(uninstall)* Clean XDG config/cache/state dirs
- Add trailing newline to DESIGN.md
- Resolve 17 lint-arwaky AES605/MD047 violations
- *(docs)* Remove Health column and vocabulary from module BACKLOG docs
- Resolve all AES violations (274 → 0)
- Resolve AES609, AES403, AES704 violations across modules

### Other

- Revert "chore(ci): add .mergify.yml and Mergify agent skills"

This reverts commit 31a1bbf9517ae159c6a2af222a3e00f1d0fe8b04.
- The user asked me to generate a commit message based on the staged changes. The staged change is the deletion of SKILL.md. Let me generate an appropriate commit message

The SKILL.md file was deleted but the code still references it via `EMBEDDED_SKILL_MD` constant and `VISION_PROJECT / "SKILL.md"`. The deletion is of the root-level SKILL.md file. The code in `surface_mcp_command.py` at line 177 reads `Path(VISION_PROJECT) / "SKILL.md"` with a fallback to `EMBEDDED_SKILL_MD`. So the root SKILL.md file is being removed because its content is now embedded in the code as `EMBEDDED_SKILL_MD`.

The commit message should reflect this: the root-level SKILL.md was removed because its content is now embedded as a constant in the shared taxonomy module, making the standalone file redundant.

Remove root SKILL.md now embedded in shared taxonomy constant

- The SKILL.md content is written to workspaces from the
  EMBEDDED_SKILL_MD constant in modules/shared; the root-level
  copy is no longer needed and can drift from the embedded source.
- MCP and CLI init paths already fall back to the embedded constant
  when the file is missing, so removing it is safe.
- Drop .codacy and .repowise configs and slim lint_arwaky config

- remove external tool configs (.codacy.yaml, .repowise/bot.yaml)
- remove thresholds, markdownlint adapter, and ignored_rules from lint config
- drop markdown-related prose and the JS comment, keeping TS-only scope
- enable new AES rules (AES103, AES606-610, AES704-706) in the architecture section
- Remove .repowiseIgnore file
- Point external vision config at myomnivision

- Update the default endpoint URL and model name to match the
  currently available OpenAI-compatible service
- Keeps operator-visible behavior in sync without touching credential
  handling
- Simplify CLI surface to three public commands

- Reduce public commands from 11 to three: init, image, and video, so the
  CLI and MCP expose a smaller documented surface
- Remove OCR, screenshot comparison, deterministic video operations, and
  object tracking, keeping image VLM analysis and bounded smart-video
  understanding
- Update contracts, orchestration, DI wiring, and shared VOs so image and
  video features expose only analysis and understanding paths
- Drop SKILL.md provisioning from workspace init and update docs, tests,
  and MCP tool metadata to match the reduced command surface
- Clean up all legacy utilities and barrel exports

Remove orphaned utility modules (async_runner, frame_extractor,
system_utils) that had no consumers outside the shared barrel.
Trim the shared __init__ barrel: drop dead re-exports, sort imports
(I001), and add kept symbols to __all__ (F401).
Drop dead VLM constants and unused OpenCV helpers references.
Replace OCR TUI test step with image-analysis smoke check.
Drop unused legacy dependency-checker exports.
Fix video analyzer llm type to non-optional (matches wired behavior).
- Remove SKILL.md provisioning from init

- Drop EMBEDDED_SKILL_MD constant from taxonomy_vision_constant.py
  and the shared barrel (__init__.py)
- vision_help now falls back to a concise built-in summary when no
  SKILL.md file is present on disk
- Delete the standalone .agents/skills/vision-arwaky/SKILL.md file
- Update FRD docs (cli, mcp, system, shared) and PRD.md to drop
  references to skill-guide provisioning during workspace init
- *(modules)* Apply deep-clean findings across 22 audit items
- Consolidate install script and drop unused export scripts

- Inline the XDG-compliant installer into scripts/install.sh so the entrypoint no
  longer depends on a separate helper, then remove scripts/install.local.sh
- Remove the feature, file, and skill export scripts (export_feature.py,
  export_file.py, export_skill.py), which are unused development utilities
- Make image and video paths positional CLI arguments

- Drop `--image`/`--video` flags so `va image photo.png` and `va video recording.mp4` read like shell commands; update the MCP `vision_help` docs and README quick-start to match.
- Rewrite install.sh around `uv sync` targeting the XDG venv (via `UV_PROJECT_ENVIRONMENT`) instead of mixing `python -m venv` with `uv pip`, so entry points land predictably and install failures abort instead of falling through.
- Add uv availability check, 0700/0600 permissions for XDG dirs/config/.env, and strict checks on missing CLI executables and the post-install smoke test.
- Add `vat` symlink to installer

- Register `vat` → `vision-arwaky-tui` in the symlink map so the TUI gets the short alias alongside `va`
- Include `vat` in the missing-executable check loop to keep verification in sync
- Add `va doctor` readiness check and optional FFmpeg install

- Wire a new `doctor` command through the CLI surface, system orchestrator,
  and container so users can verify dependencies, config, and LLM endpoint
  connectivity before relying on analysis commands.
- Introduce the `ISystemDoctorProtocol` contract and
  `CapabilitiesSystemDoctor` capability that produce a structured
  readiness report (dependencies, capabilities, failed checks).
- Extend `SYSTEM_COMMANDS` taxonomy so the CLI accepts `doctor`.
- Make FFmpeg an optional install step in `scripts/install.sh` with
  `--yes-ffmpeg` / `--no-ffmpeg` flags instead of treating it as a hard
  prerequisite, since only the video pipeline needs it.
- Refactor shared modules into common subpackage

- Move shared taxonomy VOs, constants, errors, and utilities under
  modules/shared/src/common/ and update all imports across the codebase
- Replace generic MCP tools (vision_execute, vision_status, vision_help,
  vision_list_commands, vision_cancel) with domain-specific tools
  (vision_image, vision_video, vision_doctor)
- Add unit tests for new MCP tool dispatch behavior
- Simplify vision_arwaky_local.json to use a single command entry
- Consolidate per-domain contract protocols into single `_protocol` files and add `_aggregate` entry-point contracts

Split each domain's protocol files (image, system, video) into one consolidated contract module and introduce a matching aggregate contract as the single in-process entry point per domain. Update all agent, capabilities, root, shared barrel, and test imports to reference the merged protocol contracts, removing the previous per-capability protocol files.
- Replace registry aggregate with per-domain aggregate contracts

- Remove the single `IRegistryServiceAggregate` facade and split the
  aggregate contract into `IImageAggregate`, `ISystemAggregate`, and
  `IVideoAggregate` living with each domain's protocol module
- Rebind CLI, TUI, and MCP dispatchers to the domain aggregates so
  each surface depends only on the contracts it actually invokes
- Update root entries, containers, and tests to type orchestrators
  and composite dispatchers against the new per-domain seams
- Use $HOME placeholder in TUI model directory input

Replace the hardcoded /home/raka/models example with $HOME/models so the
placeholder is portable across environments instead of user-specific.
- *(cli)* Fix main CI ruff format failure
- Vision-arwaky release pipeline
# Changelog

All notable changes to Vision Arwaky are documented in this file. The project follows a repository-level changelog rather than a strict release-automation format because package versioning and GitHub pull requests are currently managed separately.

## [Unreleased]

---

