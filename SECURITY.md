# Security Policy & Vulnerability Reporting

## Security Scope

**Wanderweg** is an offline-first, walking-only multi-city tour guide application built with Flutter and Dart. By design, Wanderweg enforces a strict zero-account, zero-payment, zero-booking, and zero-affiliate architecture, minimizing attack surface and personal data exposure.

Security-relevant components include:
- **Content Pack & MBTiles Integrity** (`lib/services/pack_download_manager.dart`, `assets/content/city-manifest.json`): SHA-256 verification and atomic pack installation.
- **Offline Tile & Asset Loading** (`lib/services/offline_tile_provider.dart`, `lib/services/pack_repository.dart`): Safe local path handling and strict airplane-mode network isolation.
- **Web Build & Static Hosting** (`web/`, `.github/workflows/deploy.yml`): Client-side bundle hygiene and third-party dependency supply chain (`pubspec.yaml` / `pubspec.lock`).

---

## Supported Versions

Only active release lines receive security updates and dependency patches:

| Version | Supported          | Severity Classes Accepted |
| ------- | ------------------ | ------------------------- |
| 1.0.x   | :white_check_mark: | Critical, High, Medium    |
| < 1.0   | :x:                | None (End of Life)        |

---

## Reporting a Security Vulnerability

If you discover a security vulnerability, dependency compromise, or integrity bypass in Wanderweg, please **do not open a public GitHub issue**.

### Coordinated Disclosure Procedure

1. **Private Advisory (Preferred)**: Submit a private vulnerability report via GitHub Security Advisories:
   - [Report a Vulnerability on GitHub](https://github.com/Cappuccino-san/Wanderweg/security/advisories/new)
   - If private reporting is unavailable, contact the repository maintainer (`@Cappuccino-san`) privately via GitHub profile channels before disclosing publicly.

2. **Required Information in Report**:
   - **Component Affected**: e.g., `lib/services/pack_download_manager.dart`, `lib/services/offline_tile_provider.dart`, `assets/content/`, `web/`, or GitHub Actions workflow.
   - **Vulnerability Class**: Checksum/integrity bypass, path traversal, XSS/CSP issue in Flutter Web build, unintended network exfiltration in Airplane Mode, or vulnerable dependency.
   - **Reproduction Steps**: Minimal steps, test case, or crafted manifest/pack input demonstrating the issue.
   - **Impact Assessment**: Potential impact on end users or hosted web deployments.
   - **Suggested Remediation**: Optional patch or mitigation ideas.

3. **Response Timelines**:
   - **Initial Acknowledgement**: Within 48 hours.
   - **Triage & Severity Assessment**: Within 3 business days.
   - **Remediation & Patch Release**: Within 7 business days for critical or high-severity vulnerabilities.

4. **Public Disclosure**:
   - Coordinated disclosure occurs after a fix is merged and deployed to GitHub Pages.
   - Credit is given to the reporting researcher in release notes unless anonymity is requested.

---

## Secure Engineering Practices

- **Automated Secret Scanning**: Every push and pull request runs a full-history `gitleaks` scan in CI (`.github/workflows/ci.yml`), backed by local pre-commit hooks (`.pre-commit-config.yaml`).
- **Automated Dependency Updates**: Dependabot monitors `pub` packages and `github-actions` weekly (`.github/dependabot.yml`).
- **SHA-256 Pack Verification**: Downloaded city content packs and MBTiles archives are verified against manifest SHA-256 digests before atomic replacement, preserving working packs on mismatch.
- **Zero-Telemetry Offline Determinism**: The entire test suite runs 100% offline with deterministic local fixtures and verifies zero network tile leakage in Airplane Mode.
