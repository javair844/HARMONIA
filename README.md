# HARMONIA

**Advanced Neon Music Player** · v1.0.0

<p align="center">
  <strong>Python · PySide6 · QML · SQLite</strong><br/>
  Created by <em>Mohammad Javad Seydi</em>
</p>

---

## Highlights

| Area | Features |
|------|----------|
| **Library** | Automatic scanner, metadata & artwork, infinite scroll |
| **Playback** | Qt Multimedia engine, gapless dual-decoder preload, soft crossfade (0–8 s), sleep timer |
| **Discovery** | Ranked global search, smart sections (Most Played / Recent / Forgotten Gems) |
| **Organization** | Playlists, favorites, queue, local history |
| **Sound** | Multi-band equalizer, spectrum visualizer |
| **Integration** | MPRIS v2, system tray, mini-player, Last.fm scrobble |
| **Localization** | English + فارسی (runtime switch) |
| **Packaging** | PyInstaller, AppImage, Flatpak, Windows Inno Setup |

---

## Requirements

- Python **≥ 3.11**
- Linux (recommended), Windows, or macOS
- See `requirements.txt` / `pyproject.toml`

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Optional editable install:

```bash
pip install -e .
harmonia
```

---

## Tests

```bash
pip install -r requirements-dev.txt   # or: pip install pytest pytest-qt
PYTHONPATH=src python -m pytest tests/ -q
```

---

## Packaging

Full instructions live in [`packaging/README.md`](packaging/README.md).

| Target | Command |
|--------|---------|
| PyInstaller folder | `./scripts/build_pyinstaller.sh` |
| AppImage (Linux) | `./scripts/build_appimage.sh` |
| Flatpak | `flatpak-builder … packaging/flatpak/io.github.harmonia.Harmonia.yml` |
| Windows installer | `.\scripts\build_windows.ps1` |

---

## Project layout

```
harmonia/
├── main.py                 # Entry point
├── qml/                    # QML UI (pages, components, themes)
├── src/
│   ├── application/        # Services exposed to QML
│   ├── audio/              # Engine + equalizer
│   ├── core/               # Config, i18n, logging
│   ├── infrastructure/     # SQLite + repositories
│   ├── presentation/       # Models, MPRIS, tray
│   └── scanner/
├── packaging/              # Desktop, Flatpak, Inno, PyInstaller spec
├── scripts/                # Build helpers
├── tests/                  # Unit tests
└── resources/              # Translations & assets
```

---

## License

MIT — see [LICENSE](LICENSE).

---

## Roadmap completed (v1.0.0)

Phases **00 → 100**: environment, architecture, UI foundation, library, playback,
EQ/visualizer, lyrics/scrobble, search/discovery, settings/themes, polish,
packaging, i18n, accessibility, and release gate.
