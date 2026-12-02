# Contributing to Wanderweg

Thank you for your interest in contributing to **Wanderweg**! Wanderweg is an offline-first, walking-only multi-city tour guide for Germany built with Flutter.

> **Product Policy**: Walking only. No bookings. No checkouts. No payments. No affiliate links. No user accounts. Every contribution must preserve this simplicity and offline-first integrity.

---

## Code of Conduct

All contributors are expected to uphold the [Contributor Covenant v2.1](CODE_OF_CONDUCT.md). Please report unacceptable behavior privately to the repository maintainer (`@Cappuccino-san`).

---

## Local Development Setup

### Prerequisites

Ensure the following tools are installed:
- **Flutter SDK**: Stable channel (Dart SDK `^3.13.7`)
- **Git**: For branch workflows and history checks
- **Python & `pre-commit`** (recommended): For local Gitleaks secret scanning and YAML/JSON hygiene checks

### Quick Environment Setup

```bash
# Clone the repository
git clone https://github.com/Cappuccino-san/Wanderweg.git
cd Wanderweg

# Fetch Dart/Flutter dependencies
flutter pub get

# (Recommended) Install local pre-commit hooks including gitleaks
pip install pre-commit
pre-commit install
```

---

## Building, Analyzing, and Testing

All unit and widget tests are 100% offline and deterministic.

```bash
# 1. Static analysis & sound null-safety typecheck (must report 0 issues)
flutter analyze

# 2. Run the full unit and widget test suite (37 tests)
flutter test

# 3. Run interactively in Chrome (Web)
flutter run -d chrome

# 4. Verify production GitHub Pages Web release build
flutter build web --release --base-href /Wanderweg/
```

---

## Content Pack & Architecture Standards

1. **Manifest-Driven Expansion**: Never hardcode countries, cities, or anchors in UI widgets. All countries and cities load dynamically from `assets/content/city-manifest.json` via `PackRepository`.
2. **Ground-Verification Honesty**: Never fabricate opening hours, prices, or verification dates. Unwalked proposals must retain `"status": "demo"` and `"last_verified_date": "unverified_demo"`.
3. **No Silent Additions**: `RouteBuilderEngine` must surface intermediate sights (e.g. Museum Island, Topography of Terror) as explicit suggestions—never silently insert unrequested stops.
4. **Offline-First Guarantee**: Berlin's bundled MBTiles and PNG tiles must render cleanly in Airplane Mode with zero HTTP requests. Update SHA-256 digests in `city-manifest.json` whenever a pack file changes.
5. **Zero Warnings**: Code must pass `flutter analyze` with zero errors, warnings, or lint issues under `package:flutter_lints/flutter.yaml`.

---

## Pull Request Guidelines

1. **Branch Naming**:
   - `feat/<description>` for new features or city packs
   - `fix/<description>` for bug fixes
   - `chore/<description>` for CI, tooling, dependencies, or docs
2. **Commit Messages**:
   - Follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`).
   - Keep commits atomic and explain *why* a change was made.
3. **Verification**:
   - Confirm `flutter analyze`, `flutter test`, and `flutter build web --release --base-href /Wanderweg/` all pass cleanly.
   - Ensure no secrets, API keys, or `.env` files are staged (verified by `gitleaks` in CI).
   - Complete `.github/pull_request_template.md` thoroughly.
