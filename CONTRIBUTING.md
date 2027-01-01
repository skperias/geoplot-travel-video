# Contributing to Sen Travel & Activity Video Makers

## ⚠️ Branch Protection Policy

This repository is public. Branch protection is enabled on the protected branches:

- ❌ No direct pushes to `main`, `develop`, or `release/*` branches
- ✅ All changes go through a **Pull Request (PR)**
- ✅ Changes merge from a **feature or fix branch** into `develop` (or into a `release/vX.Y.Z` branch for fixes)
- ✅ At least **1 approving review** is required before merging for all contributors; the repository owner (`@skperias`) is a bypass actor for the approval ruleset only (required CI checks still apply)
- ✅ Changes to `.github/workflows/` and `.github/CODEOWNERS` require approval from the code owner (`@skperias`)
- ✅ The `validate` CI check from `.github/workflows/ci.yml` must pass before merging to `main` or `develop`

Approval, deletion, force-push, and required `validate` status-check rules are enforced through repository rulesets (maintainers can review them under **GitHub → Settings → Rules → Rulesets**). Because this is a public repository, `.github/workflows/` is visible to everyone; only collaborators with write access can propose changes, and those changes require the code owner's approval before merging.

## Branching Model

This project follows a lightweight **GitFlow-style** model:

```
feature/<name> ──PR──▶ develop ──release/vX.Y.Z──▶ main
                              │
                              └──────────────tag vX.Y.Z────▶ release/vX.Y.Z
```

| Branch           | Purpose | Who can push | Merges into |
|------------------|---------|--------------|-------------|
| `main`           | Stable, released, versioned HTML builds. **Protected.** | Nobody (PR only) | — |
| `release/vX.Y.Z` | Frozen, tested release candidate branch. **Protected.** | Nobody (PR only) | `main` |
| `develop`        | Integration branch for upcoming work. **Protected.** | Nobody (PR only) | `main` (via release branch) |
| `feature/<name>` | Individual features or fixes | Anyone (forked or local) | `develop` (via PR) |
| `fix/<name>`     | Urgent fixes against a specific release | Release manager | `release/vX.Y.Z` → `main` |

### Day-to-day workflow

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-improvement
# ... make changes, test in browser ...
git add -A && git commit -m "feature: describe your change"
git push -u origin feature/my-improvement
# Create a Pull Request: feature/my-improvement -> develop
```

### Release workflow (maintainers only)

1. When `develop` is stable, cut a release branch:
   ```bash
   git checkout develop
   git checkout -b release/v1.2.0
   ```
2. Bump the version in **both** HTML files: `<meta name="app-version" content="X.Y.Z">`, the `<title>` tag, and the visible header version badge. Update the README's current version.
3. Test the release candidate in a local desktop browser.
4. Open and merge a PR from `release/v1.2.0` into `main` (1 approval + CI required).
5. Tag the merge commit and push the tag:
   ```bash
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin main --tags
   ```
6. Pushing the `v*` tag triggers `.github/workflows/release.yml`, which publishes a GitHub Release with a ZIP containing both standalone HTML files and the README, plus each standalone HTML file as a direct-download asset.
7. Re-merge `release/v1.2.0` back into `develop` via PR so release fixes are not lost.

## Versioning

This project uses **Semantic Versioning** (https://semver.org): `MAJOR.MINOR.PATCH`

- **MAJOR** — incompatible behavior changes (e.g., different output video format, breaking input-format changes)
- **MINOR** — new features (e.g., new activity types, new pages, new options)
- **PATCH** — bug fixes with no behavior change

Version strings live in each HTML file:
- `<meta name="app-version" content="X.Y.Z">`
- `<title>... vX.Y.Z</title>`
- The visible header version badge
- The GitHub release notes and README

Both HTML files must carry the **same version**. CI verifies the version is consistent across metadata, title, and header.

## Code Conventions

- This is a **static frontend project** (standalone HTML files, no build step).
- Every HTML page must be **self-contained and independent**: it runs by opening the single file locally, uses its own CDN script/style pins, and must **not** link to or depend on another HTML page in this repository. CI enforces this.
- HTML files use deliberately minified-style inline JavaScript; preserve the existing style when editing.
- Keep the shared UI design language (sidebar controls, 9:16 preview stage, status/progress panel) consistent across pages.
- All data processing happens **client-side**; never add server uploads of user data.
- New pages must be documented in the README and not linked from other pages.
- External libraries stay on jsDelivr CDN pins — bump them intentionally and bump the version.
- Only input formats actually parsed by a page may be listed in its UI or docs. Do not advertise FIT/ZIP/other formats unless the page supports them.

## Definition of Done (for your PR to be mergeable)

- [ ] Opens a PR into `develop` (never into `main` directly).
- [ ] You opened and tested the changed HTML file(s) directly in a local browser (Chrome/Edge).
- [ ] No regressions on untested pages (open the other page and verify it still works independently).
- [ ] Each changed HTML page has no links to the other page and remains standalone.
- [ ] CI passes (`.github/workflows/ci.yml` checks HTML structure, version consistency, and page independence).
- [ ] Version bumped in both HTML files and README if behavior changed.
- [ ] README updated if user-facing behavior changed.
- [ ] Branch protection rules respected (you did not push directly to `main`, `develop`, or `release/*`).
