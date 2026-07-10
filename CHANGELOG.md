# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.6.1] - 2026-07-10

### Added
- #34 Add `chimerax_guide()` with an AI-client workflow that keeps ChimeraX control routed through MCP.

### Fixed
- #34 Quote local paths in `chimerax_open()` so paths with spaces work reliably.

## [0.6.0] - 2026-05-20

### Added
- Add `chimerax_structure_report()` for DB URL links and caller-provided UniProt feature annotations mapped to clickable ChimeraX residues.
- Allow rich report values to render safe external `http`/`https` links via `url` or `href` fields, opening in the system default browser by default via generated `runscript` command links.
- Add `external_link_target="chimerax"` for rich reports and structure reports when direct ChimeraX built-in browser links are preferred.

## [0.5.1] - 2026-05-20

### Fixed
- Respect custom `chimerax_start(port=...)` values when checking REST readiness. (#30)
- Quote ChimeraX file paths with spaces for screenshot and session commands. (#30)

### Changed
- Extract rich report rendering and command path quoting helpers into focused modules. (#30)

## [0.5.0] - 2026-05-20

### Added
- Add structured ChimeraX command links for rich report values. (#27)

## [0.4.0] - 2026-05-20

### Added
- Add bundled ChimeraX script recipe search/read tools with rich-report payload examples.

## [0.3.0] - 2026-05-20

### Added
- Add skill-independent ChimeraX API reference tools with packaged static lookup and live `runscript` introspection.

## [0.2.0] - 2026-05-19

### Added
- `chimerax_rich_log()` to write trusted HTML directly to the ChimeraX Log.
- `chimerax_rich_report()` as a themed block composer for dashboard-like ChimeraX Log output.
- Optional `save_html_path` and `overwrite` parameters for rich-log tools to save generated HTML.
- `progress` and `columns` blocks for `chimerax_rich_report()`.
- Claude Code agents for specialized ChimeraX workflows:
  - `chimerax-operator`: MCP operator for visualization and manipulation
  - `structural-biologist`: Structural biology analysis expert
  - `chimerax-developer`: Bundle/extension development with echidna

### Changed
- Running-state checks now use the REST `cmdline.html` page instead of running `version`, avoiding routine Log spam.
- `chimerax_start()` and `chimerax_status()` only run `version` when `include_version=true`.
- Made `chimerax_rich_report(theme="auto")` follow light/dark appearance via CSS color-scheme media queries.
- Removed private rich-log success sentinels from the visible ChimeraX Log output.
- Reworked `chimerax_rich_report()` into a themed block composer for dashboard-like ChimeraX Log output.
- Increased default `wait_seconds` from 10 to 15 for ChimeraX startup
- Added 3-second initial sleep before polling REST API (ChimeraX needs time to launch)
- Improved timeout message to indicate process may still be starting

### Added
- `background` parameter in `chimerax_start` to launch without waiting
- `chimerax_list_screenshots()` to list all saved screenshots
- `chimerax_cleanup_screenshots(older_than_days)` to delete old screenshots
- Better handling for slow startup scenarios

## [0.1.0] - 2025-02-25

### Added
- Initial release of chimerax-mcp-plus
- MCP server for UCSF ChimeraX molecular visualization
- REST API communication with ChimeraX
- Screenshot capture for 3D view and tool windows
- Session save/load support
- Model management commands

### Fixed
- Extended startup timeout from 5s to 10s for reliable ChimeraX launch
- Prevented duplicate ChimeraX process launches
- Enabled `log true` for GUI log display alongside JSON API
- Fixed log message extraction to include 'note' level messages
