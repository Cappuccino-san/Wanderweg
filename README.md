# Wanderweg: Offline-First Multi-City Walking Tour Guide

[![CI](https://github.com/Cappuccino-san/Wanderweg/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/Wanderweg/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/Wanderweg)](https://github.com/Cappuccino-san/Wanderweg/releases)
[![GitHub Pages](https://github.com/Cappuccino-san/Wanderweg/actions/workflows/deploy.yml/badge.svg)](https://cappuccino-san.github.io/Wanderweg/)
[![Flutter 3.x](https://img.shields.io/badge/flutter-3.x_stable-02569B.svg?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart 3.13+](https://img.shields.io/badge/dart-3.13+-0175C2.svg?logo=dart&logoColor=white)](https://dart.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![flutter_map 8.3+](https://img.shields.io/badge/flutter__map-8.3+-1E5B3A.svg)](https://pub.dev/packages/flutter_map)
[![Offline-First MBTiles](https://img.shields.io/badge/Offline--First-SQLite_MBTiles-0A3A60.svg)](#system-architecture)

**Wanderweg** is an offline-first, walking-only multi-city virtual tour guide built with Flutter for unhurried travel across Germany. **Walking only. No booking. No checkouts. No payments. No affiliate links. No user accounts. Just a great walk.**

> **Live Web App (GitHub Pages):** [https://cappuccino-san.github.io/Wanderweg/](https://cappuccino-san.github.io/Wanderweg/) — Interactive Flutter Web release with Berlin's bundled offline map tiles plus Dresden and Leipzig demo packs.

Rather than streaming paywalled audio or pushing upsell itineraries, Wanderweg loads manifest-driven city packs, enforces German statutory holiday and *Ruhetag* closure rules, bundles 236 genuine OpenStreetMap pedestrian tiles in a 7.04 MB SQLite MBTiles archive for Airplane Mode walks, and pairs high-contrast outdoor readability with deterministic route planning.

---

## Quickstart

Wanderweg runs with zero external API keys, zero backend services, and a 100% offline deterministic test suite.

### 1. Local Setup & Verification

```bash
# Clone the repository
git clone https://github.com/Cappuccino-san/Wanderweg.git
cd Wanderweg

# Fetch Flutter & Dart packages
flutter pub get

# Static analysis & sound null-safety typecheck (0 issues)
flutter analyze

# Execute the full offline unit & widget test suite (37 tests)
flutter test
```

### 2. Run Interactively & Build for Production Web

```bash
# Launch interactive app in Chrome
flutter run -d chrome

# Build optimized static Web release (matching GitHub Pages base-href)
flutter build web --release --base-href /Wanderweg/
```

### 3. Local Pre-Commit Hygiene (Optional)

```bash
pip install pre-commit
pre-commit install
```

---

## Cities & Content Pack Matrix

| Country / City | Status | Offline Tiles | Pack Size | Confirmed Anchors & Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Germany — Berlin** | `ready` (Prototype) | Verified (236 OSM tiles, Zoom 13–16) | 7.04 MB (MBTiles + JSON) | 3 walks covering *Brandenburg Gate, Reichstag, Unter den Linden, Checkpoint Charlie, East Side Gallery* (handled as eastward finish / separate transit segment). |
| **Germany — Dresden** | `demo` (Proposal) | Pending (Online CartoDB basemap) | 0.02 MB (JSON) | 1-day Baroque Spine (*Frauenkirche → Brühl's Terrace → Zwinger → Semperoper → Residenzschloss*) + Innere Neustadt Elbe extension. |
| **Germany — Leipzig** | `demo` (Proposal) | Pending (Online CartoDB basemap) | 0.02 MB (JSON) | 1-day Bach & 1989 Peaceful Revolution spine (*Markt / Altes Rathaus → Nikolaikirche → Mädler Passage → Thomaskirche → Augustusplatz*). |
| **Austria** | Schema Stub | None | — | Pure multi-country schema readiness stub (`cities: []`); zero invented anchors or packs. |

> [!NOTE]
> **Ground-Verification Honesty**: All content packs are code- and automated-test verified. Food opening hours, prices, and walking timings for Dresden and Leipzig remain transparently marked `unverified_demo` until ground-walked in Germany.

---

## System Architecture

Wanderweg separates static content packaging, deterministic domain engines, reactive trip state, and outdoor-legible UI tabs cleanly so every feature functions identically in Airplane Mode:

- **Manifest & Content Layer (`assets/content/`, `assets/tiles/berlin/`, `lib/services/pack_repository.dart`)**: Dynamically loads countries, city metadata, stops, pedestrian street-geometry `route_legs`, food stops, and walks from `city-manifest.json` with zero hardcoded cities in UI code.
- **Offline Tile & Pack Integrity Layer (`lib/services/offline_tile_provider.dart`, `lib/services/pack_download_manager.dart`)**: Serves bundled/downloaded Berlin OSM raster tiles across Zoom 13–16 with zero HTTP traffic in Airplane Mode (falling back to an offline grid canvas outside pack bounds), and implements 128 KB chunked resumable downloads with SHA-256 verification and atomic rename installs.
- **Deterministic Planning Engines (`lib/services/route_builder_engine.dart`, `lib/services/closure_engine.dart`)**:
  - `RouteBuilderEngine` orders central anchors via Haversine nearest-neighbor west-to-east traversal, offers intermediate sights without silent insertion, and isolates East Side Gallery via transit link, riverside walk, or Day 2 split.
  - `ClosureEngine` evaluates German statutory public holidays (*Feiertage*), *Sonntagsruhe* retail shutdowns, per-stop *Ruhetag* schedules, and post-17:00 daylight warnings.
- **Reactive Trip & Live Walk State (`lib/state/app_state.dart`)**: Single `ChangeNotifier` managing multi-city trip ordering, 1–7 day dynamic stay sizing, live-walk stop progression, off-route drift recovery, nearest-station early exits, cross-city Trip Journal entries, and Moon/Light theme switching.
- **Presentation Layer (`lib/ui/tabs/`, `lib/ui/widgets/`, `lib/ui/theme/app_theme.dart`)**: Five-tab shell (`Today`, `Cities`, `Walks`, `Map`, `Saved`) with `LiveWalkSheet`, 1-minute `StopCardDialog` (answering all 5 core traveler questions), `FoodStopDialog`, and a Moon Mode default (`#101418` canvas, `#192027` cards, `#F2F5F8` text) with 1-tap AppBar theme toggle.

```mermaid
%%{init: {'flowchart': {'htmlLabels': false}}}%%
graph TD
    subgraph Assets["Bundled Local Assets (Offline-First)"]
        Manifest["city-manifest.json (Countries & SHA-256)"]
        Packs["City Packs (Berlin, Dresden, Leipzig JSON)"]
        Tiles["Berlin OSM Tiles (236 PNGs / 7.04 MB MBTiles)"]
    end

    subgraph Services["Domain & Offline Services (lib/services)"]
        Repo["PackRepository"]
        DL["PackDownloadManager (Chunked + SHA-256)"]
        TileProv["OfflineTileProvider (Zero-HTTP Airplane Mode)"]
        RouteEng["RouteBuilderEngine (Haversine & Anchor Rules)"]
        ClosureEng["ClosureEngine (Feiertage, Sonntagsruhe, Ruhetag)"]
    end

    subgraph State["Reactive State (lib/state)"]
        AppState["AppState (ChangeNotifier: Trip, Live Walk, Journal, Theme)"]
    end

    subgraph UI["Flutter Presentation Layer (lib/ui)"]
        Tabs["5-Tab Shell (Today, Cities, Walks, Map, Saved)"]
        MapView["MapTab (flutter_map + Polylines + Markers)"]
        Dialogs["LiveWalkSheet, StopCardDialog, FoodStopDialog"]
        Theme["AppTheme (Moon Mode Default & Sunlight Light Mode)"]
    end

    subgraph External["Optional Online Fallback (Non-Berlin & Online Only)"]
        Carto["CartoDB Basemaps (Dark / Voyager)"]
    end

    Manifest --> Repo
    Packs --> Repo
    Manifest --> DL
    Tiles --> TileProv

    Repo --> AppState
    DL --> AppState
    ClosureEng --> AppState
    RouteEng --> Tabs

    AppState --> Tabs
    AppState --> MapView
    AppState --> Dialogs
    Theme --> Tabs

    TileProv -->|Berlin or Airplane Mode| MapView
    Carto -.->|Online Demo Cities Only| MapView
```

---

## Engineering Differentiation & Verification

### Architectural Invariants & Design Tradeoffs

| Invariant | Implementation & Tradeoff |
| :--- | :--- |
| **No Silent Additions** | `RouteBuilderEngine` detects natural intermediate stops (e.g., Museum Island, Topography of Terror) and returns them in `availableSuggestions`; they are never inserted into `orderedStops` unless explicitly accepted by the traveler. |
| **Geographic Honesty (East Side Gallery)** | Rather than quietly forcing a 3.2 km eastward detour onto a central Mitte loop, East Side Gallery is isolated into three explicit modes: 12-minute transit extension, 45-minute Spree riverside walk, or separate Day 2 segment. |
| **True Airplane-Mode Determinism** | `OfflineTileProvider` short-circuits all network tile fetches when Airplane Mode is enabled or Berlin is active, applying an inverted dark-mode `ColorFilter` matrix locally so night-walk readability works without alternate remote tile styles. |
| **Atomic Pack Integrity** | `PackDownloadManager` verifies SHA-256 digests over downloaded byte buffers before atomically renaming `pack.tmp` into place; a checksum mismatch transitions to `PackStatus.error` while preserving any existing working pack. |
| **Dynamic Stay Resizing** | Adjusting stay length (`1–7` days) dynamically scales daily walk proposals (1 core walk for 1 day, core + extension for 2 days, full pack for 3+ days) instead of cramming stops into an exhausting schedule. |

### Automated Verification Suite (37 Deterministic Offline Tests)

All 37 tests execute completely offline with `flutter test` and run automatically alongside `flutter analyze`, production web compilation, and full-history Gitleaks secret scanning in `.github/workflows/ci.yml`:

| Test Suite | Coverage Focus |
| :--- | :--- |
| `test/wanderweg_test.dart` | Manifest schema integrity, Berlin 3-walk & 5-question stop validation, no-silent-additions route builder gate, East Side Gallery handling, Monday/Sunday `ClosureEngine` checks, live-walk lifecycle, and tab widget rendering. |
| `test/offline_pack_and_airplane_mode_test.dart` | `berlin-tiles.mbtiles` presence/size/SHA-256 manifest match, Zoom 13–16 bounding-box coverage, resumable chunked download pause/resume, corrupted-checksum rejection, clean pack deletion, and full end-to-end Airplane Mode walk execution. |
| `test/trip_planner_and_demo_packs_test.dart` | Multi-country dynamic manifest (`de` + `at` stub), Dresden & Leipzig demo pack validation, city reordering, stay-day itinerary resizing, cross-city Trip Journal persistence, and universal preference retention. |
| `test/theme_mode_test.dart` | Moon Mode (`#101418`) default palette verification, Light/Dark switching via AppBar quick-toggle, and Preferences chip controls. |

---

## Latest Release Highlights

- **v0.1.0**: Initial public release with Berlin's 236-tile offline OSM pack (Zoom 13–16), Dresden & Leipzig demo packs, deterministic `RouteBuilderEngine` and `ClosureEngine`, Moon Mode default theme, and automated CI/CD + GitHub Pages deployment.

## Roadmap

- Ground-verify Dresden and Leipzig walking packs in Germany and upgrade from `unverified_demo` to `ready`.
- Bundle offline OSM tile archives for Dresden and Leipzig.
- Expand multi-country manifest support beyond the Austria schema stub.

---

## Governance, Licensing & Standards

Wanderweg is open-source software maintained under the following repository standards:
- [LICENSE](LICENSE): MIT License — Copyright (c) 2026 Cappuccino-san.
- [CONTRIBUTING.md](CONTRIBUTING.md): Local Flutter setup, analysis/test/build workflow, content pack honesty rules, and PR conventions.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1.
- [SECURITY.md](SECURITY.md): Supported versions, coordinated vulnerability disclosure, and offline integrity practices.
- [Issue Templates](.github/ISSUE_TEMPLATE/): Structured [bug report](.github/ISSUE_TEMPLATE/bug_report.yml) and [feature request](.github/ISSUE_TEMPLATE/feature_request.yml) forms.
- [Pull Request Template](.github/pull_request_template.md): Walking-only policy checklist and Flutter verification table.
