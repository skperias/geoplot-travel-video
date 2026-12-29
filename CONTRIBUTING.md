# Contributing to Sen Travel Video Maker

## ⚠️ Branch Protection Policy

**Direct pushes to `main` are not allowed.** When this repository is made public, branch protection will enforce:

- ❌ No direct pushes to `main`
- ❌ No direct pushes to `release` branches
- ✅ All changes must go through a **Merge Request (MR) / Pull Request (PR)**
- ✅ Changes must be merged from a **feature branch** (or `develop` for releases)
- ✅ At least **1 approving review** is required before merging (GitHub → Settings → Branches → Add rule for `main`)

To enforce this after making the repo public:
1. Go to **GitHub → Settings → Branches → Add branch protection rule**.
2. Protect `main` (and `release`) with:
   - ☑️ **Require pull request reviews before merging** (minimum 1 approval)
   - ☑️ **Require status checks to pass before merging** (CI, see below)
   - ☑️ **Include administrators** (so even maintainers cannot bypass)
   - ☑️ **Restrict who can push** (maintainers only, and only to `develop`/feature branches, not `main`)

## Branching Model

This project follows a lightweight **GitFlow-style** model:

```
feature/<name> ──MR──▶ develop ──release/vX.Y.Z──▶ main
                              │
                              └──────────────tag vX.Y.Z────▶ release/vX.Y.Z
```

| Branch         | Purpose | Who can push | Merges into |
|----------------|---------|--------------|-------------|
| `main`         | Stable, released, versioned HTML builds. **Protected.** | Nobody (no direct pushes) | — |
| `release/vX.Y.Z` | Frozen, tested release candidate branch. **Protected.** | Release manager only | `main` |
| `develop`      | Integration branch for all upcoming work | Core contributors | `main` (via release branch) |
| `feature/<name>` | Individual features or fixes | Anyone (forked or local) | `develop` (via MR) |
| `fix/<name>`   | Urgent bugs against a specific version | Release manager | `release/vX.Y.Z` → `main` |

### Day-to-day workflow

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-improvement
# ... make changes, test in browser ...
git add -A && git commit -m "feature: describe your change"
git push -u origin feature/my-improvement
# Create a Merge Request: feature/my-improvement -> develop
```

### Release workflow (maintainers only)

1. When `develop` is stable, cut a release branch:
   ```bash
   git checkout develop
   git checkout -b release/v1.2.0
   ```
2. Bump the version string in the HTML files (title tag, header, `<meta name="app-version">`) to the new version.
3. Test the release candidate in the browser.
4. Merge `release/v1.2.0` → `main`.
5. Tag the merge commit:
   ```bash
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin main --tags
   ```
6. `main` automatically publishes a downloadable ZIP of the release via GitHub Actions (see `.github/workflows/release.yml`).
7. Re-merge `release/v1.2.0` back into `develop` so release fixes are not lost.

## Versioning

This project uses **Semantic Versioning** (https://semver.org): `MAJOR.MINOR.PATCH`

- **MAJOR** — incompatible behavior changes (e.g., different output video format, breaking input-format changes)
- **MINOR** — new features (e.g., new activity types, new pages, new options)
- **PATCH** — bug fixes with no behavior change

Version strings live in:
- Each HTML file: `<title>... vX.Y.Z</title>` and the visible header, plus `<meta name="app-version" content="X.Y.Z">`
- The GitHub release notes

## Code Conventions

- This is a **static frontend project** (single HTML files, no build step).
- HTML files use deliberately minified-style inline JavaScript; preserve the existing style when editing.
- All data processing happens **client-side**; never add server uploads of user data.
- New HTML pages must be linked from the existing pages and the README.
- External libraries stay on jsDelivr CDN pins — bump them intentionally and bump the version.

## Definition of Done (for your MR to be mergeable)

- [ ] Opens an MR into `develop` (never into `main`).
- [ ] You opened and tested the changed HTML file(s) in a local browser (Chrome/Edge).
- [ ] No regressions on untested pages (open every page you could have affected).
- [ ] CI passes (`.github/workflows/ci.yml` checks HTML sanity).
- [ ] Version bumped if behavior changed.
- [ ] README updated if user-facing behavior changed.
- [ ] Branch protection rules respected (you did not push directly to `main`/`release`).
