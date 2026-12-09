# Changelog

All notable changes to HARMONIA are documented in this file.

## [1.0.0] — 2026-12-09

### Release

First stable release of HARMONIA — Advanced Neon Music Player.

### Added (cumulative through Phase 100)

- Full library scanner with filesystem watching
- Metadata & artwork extraction
- Playback engine (Qt Multimedia) with queue, shuffle, repeat
- Soft crossfade (0–8 s) and dual-decoder gapless preload
- Sleep timer with fade-out stop
- Multi-band equalizer and spectrum visualizer
- Ranked global search (Ctrl+F)
- Discovery: Most Played, Recently Added, Forgotten Gems
- Playlists, favorites, local play history
- Lyrics panel and Last.fm remote scrobble
- MPRIS v2 desktop integration
- System tray and always-on-top mini-player
- Runtime themes and keyboard shortcuts
- English + Persian (فارسی) localization with live switch
- Accessibility: focus rings, Accessible roles, transport tooltips
- Packaging: PyInstaller, AppImage, Flatpak (AppStream), Windows Inno Setup

### Fixed (late phases)

- PySide6 `MediaStatus` enum conversion crash in media status handler
- Safer specific-slot rebind after gapless engine swap
- Frozen / Flatpak resource path resolution (`HARMONIA_SHARE`, `_MEIPASS`)

### Tests

- 70 unit tests covering playback, search, i18n, database, settings, scanner, and more

---

## [0.99.0] — 2026-12-09

Packaging finalization: AppImage/Flatpak/Windows scripts, metainfo, desktop MimeType.

## [0.98.0] — 2026-12-09

UI/UX polish & accessibility (focus, Accessible, tooltips).

## [0.97.0] — 2026-12-09

Full i18n catalog (en/fa) and QML wiring.

## [0.96.0] — 2026-12-09

Test expansion, MediaStatus fix, engine rebind hardening.

## [0.95.0] — 2026-12-09

MPRIS v2, Flatpak manifest, dual-decoder preload, i18n expand.

## Earlier

Phases 00–90: foundation through AppImage, TrackListModel, and core player features.
