# Changelog

All notable changes to HIC Mouse will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.11.3] - 2026-12-24

### Added

- Added interchangeable folder, folderPath, folderPaths and folders arguments with automatic scalar and array normalization.
- Added staged context previews for single-file batch edits.
- Added file sizes and modification timestamps to folder metadata entries.

### Fixed

- Fixed folder search pagination, continuation indicators, match counts and coverage reporting.
- Fixed handling of missing, empty and conflicting folder arguments.
- Fixed insertion and deletion behavior in empty files and files containing trailing newline characters.
- Fixed affected-line reporting for character-level ADJUST operations.
- Fixed batch context positioning following line shifts.
- Fixed columnar and mixed-operation replacement counts.
- Fixed batch operation labels and per-operation failure reporting.
- Fixed truncated viewport ranges and replacement-search line counts.

### Changed

- Updated tool guidance to use project-relative paths.
- Improved range, coordinate, reading-parameter and staged-edit diagnostics.

## [0.11.2] - 2026-12-16

### Changed

- HIC Mouse v0.11.2 fixes two update issues. In trusted local workspaces, Mouse now offers to back up and replace a workspace runtime that differs from the installed bundle. Save staged edits and reload after replacement. In Kiro, choosing Update Now directs you to Mouse inside the editor, with an Extensions search fallback.


## [0.11.1] - 2026-12-15

This release adds two new tools to HIC Mouse, bringing the tool inventory to thirteen. `find_in_folder` searches file contents across entire folder trees in a single call: up to eight directory roots at once, regular-expression patterns screened by an execution-bounded safety gate, paged results with configurable page sizes, byte budgets, sorting, and continuation across pages, optional bounded context lines and compact result modes, and transparent accounting of every skipped entry (symlinks, binary files, invalid UTF-8, oversized or unreadable files) so an agent always knows exactly what a search covered. `get_folder_metadata` reports folder structure and contents: entry listings with counts and kinds, recursive metadata-filtered inventories for project-scale orientation, optional symbolic-link target annotation, optional SHA-256 content digests for integrity verification, and bounded output sized for large trees. Both tools are aware of HIC Mouse's staged editing: they warn when unsaved staged changes exist under a searched folder, so agents never search stale content unknowingly.

- Added `find_in_folder` and `get_folder_metadata`, raising the tool inventory from eleven to thirteen.
- Added an opt-in compact response mode for search and read tools, reducing response size for large result sets.
- Added optional SHA-256 content digests and symbolic-link target annotation to folder metadata.
- Fixed Copilot workspace initialization to register HIC Mouse through both the workspace `.mcp.json` and the editor-managed `.vscode/mcp.json`, so GitHub Copilot sessions expose the complete thirteen-tool inventory from the installed runtime.
- Enhanced regular-expression safety screening to reject a wider family of pathological patterns, keeping every search execution-bounded.
- Improved search pagination guidance to describe multi-page result sets accurately.
- Fixed parameter validation to reject non-finite `limit` and `offset` values with a clear, coded error.
- Improved tool descriptions and in-response guidance across the toolset for clearer, more accurate agent integration.


## [0.11.0] - 2026-11-03

### Added

- Support for OpenCode CLI and Codex CLI via Mouse: Initialize Workspace

### Fixed

- Staged readers now return operation/refinement counts and a uniform note in `stagingInfo`
- `jump_to_line_n` staged responses unified to the full response envelope with breadcrumbs
- `find_in_file` state is now truthful per call; search views slimmed to count-and-location summaries
- `columnAnalysis` now included in structured output for `showColumns` searches
- Path errors unified: identical codes and messages across tools; authorization precedes argument validation; caller-supplied paths are never echoed
- Percent-encoded NUL rejected at the path gate; editors fail closed on missing validator
- One canonical path validator and staging identity (symlink-safe); staged content flushes with FILE_NOT_FOUND when the target file is deleted
- MCP protocol integrity: no plaintext diagnostics on JSON-RPC stdout; server version derived from package.json
- Deprecated ModeManager and dead code removed from the production bundle
- Agent identity unified under `HIC_AGENT_ADAPTER` (no silent fallbacks)
- Replaces affecting multiple matches now stage for review instead of writing to disk silently
- Reason threading made consume-once; stale reasons no longer appear on later calls; `save_changes` lists per-edit reasons in order and no longer duplicates the reason field
- Response deduplication: file summaries, paths, suggestions, and actions appear once per response
- Refinement banner now reports cumulative staged-edit counts
- Column discovery tip is deterministic and appears only on columnar content
- Ranged views no longer drop the first line (double-slice)
- CRLF artifacts removed from staged search results
- Config reads fail closed: malformed or unreadable client configs abort initialization without being overwritten
- ADJUST accepts nested array, JSON string, single-element string array, and split-string rect forms; batch_quick_edit accepts rect+move operations
- Rect semantics documented: search for column content, not delimiters
- Removed write-only `contentPreserved` field; relocate notes now direct agents to check staged changes


## [0.10.39] - 2026-07-07

### Changed

- Fix: find_in_file limit=0 now correctly treated as unlimited (capped at internal safety max) instead of erroring
- Fix: Compact coordinate syntax (region, lineRange, colRange) now auto-normalizes string values to integers
- Fix: Removed false 25-line cap language from read_lines, read_first_n_lines, and read_last_n_lines tool descriptions
- Refactor: Removed stale version-history comments, empty section banners, and dead metadata for pruned tools from tool-metadata.js (-309 lines)


## [0.10.38] - 2026-04-30

### Changed

- Marketplace metadata fix: homepage URL now points to https://hic-ai.com (the /mouse subpage does not exist and was 404ing). No functional change.


## [0.10.37] - 2026-04-30

### Changed

- Marketplace metadata fix: package.json repository.url and bugs.url now point to the public hic-ai-inc/mouse repository. No change in functionality to Mouse tools.


## [0.10.36] - 2026-04-30

### Changed

- Release pipeline: unify version validation in mouse-version.js --action validate (single source of truth across VERSION + 5 package.json + 3 README + CHANGELOG); release script Step 5 git add now explicitly covers all README files and CHANGELOG.md; new --changelog-msg flag eliminates the validate-gate friction caused by TODO stubs; retired stale mouse/version.manifest.json (legacy dm-layer artifact). No change in functionality to Mouse tools.


## [0.10.35] - 2026-04-29

### Changed

- Release pipeline: SLSA build provenance attestation step gated behind `ENABLE_SLSA_ATTESTATIONS` repository variable; emits explicit warning to workflow summary when disabled (private-repo plan limitation, tracked in TECHNICAL_DEBT_LOG)
- Release pipeline: VSIX SHA-256 checksum now published to GitHub Actions step summary for artifact integrity verification

## [0.10.34] - 2026-04-29

### Changed

- Public-facing rebrand to "HIC Mouse" across package metadata, README, LICENSE, and activation surfaces
- Internal identifiers (commands, settings, walkthroughs, license prefix, bundle name) preserved for backward compatibility

### Added

- Release pipeline hardening: production-by-default DDB targeting and version-sync validation gate in `release-mouse.sh`


## [0.10.23] - 2026-04-10

### Fixed

- Trial heartbeat: removed `isLicensed()` gates so heartbeat fires for trial and licensed users
- `initializeWorkspace` now starts heartbeat immediately after workspace setup
- Belt-and-suspenders: `activate()` persists `installedVersion` unconditionally so `license_status` returns `currentVersion` before first heartbeat


## [0.9.9] - 2026-01-26

### Added

- Initial VS Code extension release
- MCP server integration
- 14-day free trial
- License key activation
- Status bar indicator
- Heartbeat for concurrent session management

### Features

- `quick_edit` — One-shot file editing
- `batch_quick_edit` — Multiple edits in atomic operation
- `find_in_file` — Pattern search with context
- `read_first_n_lines`, `read_last_n_lines`, `read_lines` — File navigation
- `jump_to_line_n` — Direct line access
- `get_file_metadata` — File information
- `save_changes`, `cancel_changes` — Staged edit workflow
- Math tools — `get_sum`, `get_difference`, `get_product`, `get_quotient`
- Date/time tools — `get_utc_date`, `get_utc_time`, `get_local_date`, `get_local_time`, `get_unix_timestamp`
- Notepad tools — `make_note`, `list_notes`, `read_note`, `search_notes`
