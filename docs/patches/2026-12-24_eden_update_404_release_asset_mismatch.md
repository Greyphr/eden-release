# Eden — Update check 404 on v1.0.9 (release asset mismatch)

**Date:** 2026-12-24  
**Scope:** Desktop updater (electron-updater), GitHub release `Greyphr/eden-release` tag `v1.0.9`

## Symptom

Eden's update check reports:

```
Update check failed. Available version: 1.0.9
Error: Cannot download "https://github.com/Greyphr/eden-release/releases/download/v1.0.9/Eden-Setup-1.0.9.exe", status 404
```

## Root cause

The GitHub release `v1.0.9` is internally inconsistent:

- `latest.yml` (which `electron-updater` reads to build the download URL) references `Eden-Setup-1.0.9.exe` (**dashes**).
- The actual release asset uploaded to GitHub is `Eden.Setup.1.0.9.exe` (**dots**).

`electron-updater` (`electron/main.js` → `autoUpdater.checkForUpdates()`) requests the dash filename from `latest.yml`, so GitHub returns **404** because that exact file does not exist on the release.

Confirmed with curl:
- `.../v1.0.9/Eden-Setup-1.0.9.exe` → HTTP 404
- `.../v1.0.9/Eden.Setup.1.0.9.exe` → HTTP 302 (asset exists)

This is a release/publishing mismatch, **not** a bug in `eden/updates.py` (that only performs the server-side "is a newer version available" check against the GitHub API).

## Fix applied

**Prevention (code change):** `electron/package.json` — added a deterministic NSIS installer `artifactName` so the installer filename is consistent across builds and between the artifact and `latest.yml`:

```json
"nsis": {
  "artifactName": "${productName}.Setup.${version}.${ext}",
  ...
}
```

This produces `Eden.Setup.1.0.9.exe` (dots), matching the actual asset already on GitHub, so `latest.yml` and the release asset will agree on future publishes.

## Immediate action needed (release side)

The existing `v1.0.9` release is still broken because its `latest.yml` references the dash filename. Reconcile the release by doing one of:

1. Re-upload the v1.0.9 asset as `Eden-Setup-1.0.9.exe` (to match current `latest.yml`), or
2. Regenerate/re-publish `v1.0.9` with electron-builder so `latest.yml` and the asset share one filename (dots, per the new `artifactName`), or
3. Edit `latest.yml` on the release to reference `Eden.Setup.1.0.9.exe`.

Until the `v1.0.9` release is reconciled, any Eden client on an older version will keep hitting the 404 when it tries to update.

## Files changed

- `electron/package.json` — added `nsis.artifactName`.

## Verification

- `curl -I https://github.com/Greyphr/eden-release/releases/download/v1.0.9/Eden-Setup-1.0.9.exe` → 404 (expected until release is reconciled)
- `curl -I https://github.com/Greyphr/eden-release/releases/download/v1.0.9/Eden.Setup.1.0.9.exe` → 302 (asset exists)
