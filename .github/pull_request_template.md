## Summary of Changes

Provide a concise overview of the motivation, changes introduced, and how this PR improves Wanderweg.

### Type of Change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality or content pack)
- [ ] Refactor / Performance improvement
- [ ] Documentation / Community standards update
- [ ] CI/CD, tooling, or dependency update

---

## Wanderweg Architecture & Policy Checklist

- [ ] **Walking-Only Policy**: Zero bookings, checkouts, payments, affiliate links, or account walls introduced.
- [ ] **Manifest-Driven**: Countries, cities, and packs load dynamically from `assets/content/city-manifest.json` with zero UI hardcoding.
- [ ] **Offline-First & Deterministic**: All unit and widget tests pass 100% offline with zero HTTP calls in Airplane Mode.
- [ ] **Ground-Verification Honesty**: Unwalked content remains transparently flagged (`demo` / `unverified_demo`), and any modified pack assets have updated SHA-256 checksums.
- [ ] **Zero Secrets**: No API keys, credentials, or `.env` files committed.

---

## Verification Checklist

| Check | Command | Status |
| :--- | :--- | :--- |
| **Static Analysis & Typecheck** | `flutter analyze` | [ ] Pass (0 issues) |
| **Unit & Widget Tests** | `flutter test` | [ ] Pass |
| **Web Production Build** | `flutter build web --release --base-href /Wanderweg/` | [ ] Pass |

---

## Related Issues

Closes #
