# Changelog

## 1.2.0.2 — 2026-11-28

### Added
- English language fallback: when the interface language has no translation file, plugin texts appear in English instead of `##key##` markers.
- Compiled locale cache refresh for OJS 3.3: new or updated translation keys appear immediately after a package install, even when package files carry an older timestamp.
- Troubleshooting section in README.

### Changed
- `version.xml` compatibility switched to `.x` wildcard format.
- README split into separate English (`README.md`) and Turkish (`README_TR.md`) files.

## 1.2.0.1 — 2026-02-23

### Fixed
- Minor fixes and improvements over 1.2.0.

## 1.2.0 — 2026-02-23

### Added
- Initial release.
- Per-journal configuration of required file types.
- Dedicated upload panel on submission Step 2 with per-genre upload slots.
- Real-time status badges (Uploaded / Not uploaded).
- Auto-upload on file selection.
- Persistent error banner for missing required files.
- Info banner that turns green when all requirements are met.
- Bidirectional sync with standard OJS file list.
- Validation bypass protection (submission progress reset).
- English and Turkish translations.
