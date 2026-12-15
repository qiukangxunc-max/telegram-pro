# Telegram Pro

Unofficial third-party Telegram client for Android, personal use only.
Not affiliated with Telegram. Based on [Nekogram](https://github.com/Nekogram/Nekogram)
(GPL-2.0), with selected modules ported from NagramX (GPL-3.0);
this repository is therefore distributed under GPL-3.0 terms for the combined work.

## How this repo works

This repo does **not** mirror the full upstream source. It contains:

- `.github/workflows/build-pro.yml` — GitHub Actions build: clones Nekogram
  at a pinned commit, applies `patches/*.patch` in order, builds a single
  ABI (arm64-v8a) APK, uploads it as a workflow artifact (no Release).
- `patches/` — our modifications as ordered patches against the pinned upstream.
- `docs/` — build notes and the feature patch plan (Chinese).

## Build

Trigger manually: Actions → Build Pro (arm64) → Run workflow.

- `mode=placeholder` (default): dummy api_id/api_hash, debug signing,
  placeholder `google-services.json`. Compile verification only;
  the APK cannot log in / receive push.
- `mode=release`: requires repository secrets (see `docs/构建说明.md`):
  `LOCAL_PROPERTIES`, `RELEASE_KEYSTORE_B64`, `GOOGLE_SERVICES_JSON_B64`.

Pinned upstream: Nekogram commit `059479b0b19ef918c000246a928ffd04ee9a2188`
(APP_VERSION_NAME 13.4.6, checked 2026-12-15).

## License

GPL-3.0 for the combined work. Upstream copyrights belong to their authors.
