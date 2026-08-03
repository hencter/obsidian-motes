# AGENTS.md

## Pre-push verification

Before pushing changes, run:

```bash
npm run lint
npm run build
```

Both must pass with zero errors.

## Version bump checklist

When releasing a new version, update these files:

- `manifest.json` — `version`
- `package.json` — `version`
- `versions.json` — add `"x.y.z": "<minAppVersion>"`
- `CHANGELOG.md` — add release notes

## CI

Pushes and PRs to `main` must pass lint + build (see `.github/workflows/ci.yml`).
Tags trigger the release workflow (`.github/workflows/release.yml`).
