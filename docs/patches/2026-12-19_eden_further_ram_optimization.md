# Eden further RAM optimization (2026-12-19)

## Change
- **Lazy voice/speaker engine (`speaker/app.py`)**
  - Removed top-level `numpy` and `sherpa_onnx` imports; both load only inside the first `/embed` or `/transcribe` request.
  - Removed eager model loading from `create_app`/lifespan and from the desktop mount path.
  - Added `SPEAKER_IDLE_UNLOAD_SECONDS` (default 600 s): after a voice request, the Whisper + speaker ONNX engines are unloaded when idle and reloaded on demand. `threading.Timer` is daemonized and shutdown clears engines/timers.
  - `/health` now returns `ok`, `loaded`, `embedding_dim` (when loaded), and `error` without loading models.
- **Desktop startup (`eden/desktop.py`)**
  - No longer calls the speaker service loader at boot; mounts the lazy app and points the speaker client at it.
- **Lazy wake detector (`wake/service.py`)**
  - Added `_LazyDetector`: model files are validated cheaply at app creation, but `openwakeword`, ONNX Runtime, numpy and the model itself only load on the first audio score.
  - Added idle unload when no wake WebSocket stream is active (`WAKE_IDLE_UNLOAD_SECONDS`, default 300 s); timers are cancelled on shutdown.
  - Added `_openwakeword_model_class()` to load only `openwakeword.model` + `utils` through a lightweight package stub. This avoids the package's `custom_verifier_model` import, which pulled in `scikit-learn` and `scipy` (~95 MB) for an unused training helper; falls back to the normal import if the stub path fails.
  - `_LazyDetector` score/reset/unload are lock-protected.
- **Orb / WebGL (`web/orb.js`)**
  - Three per-orb `THREE.WebGLRenderer` contexts are replaced by one shared renderer whose canvas moves to the currently visible orb host.
  - Renderer uses `antialias: false` and `powerPreference: 'low-power'`, caps pixel ratio at 1.5, and draws a slightly smaller buffer (`size * 2.0` instead of `2.2`).
  - When the window is hidden/minimised/tray, the WebGL context is disposed and force-lost; it is recreated for the visible orb when shown. No WebGL context is created while hidden at startup.
- **Electron V8 (`electron/main.js`)**
  - Reduced V8 young-generation semi-space from `8` to `4` MiB (`--max-semi-space-size=4 --max-old-space-size=512 --optimize-for-size`).

## Measured service probe (local Windows Python process)
| Stage | Before | After |
|---|---|---|
| After `import speaker.app` | 58.2 MB WS / 397.6 MB commit | 45.4 MB WS / 34.6 MB commit |
| After `create_speaker_app` | 300.6 MB WS / 633.5 MB commit | 45.4 MB WS / 34.6 MB commit |
| After `create_wake_app` | 434.1 MB WS / 1108.4 MB commit | 49.8 MB WS / 38.2 MB commit |
| ML runtimes loaded | numpy, sherpa_onnx, openwakeword (+scipy/sklearn inside openwakeword package) | none |

## Verification
- `node --check web/orb.js`, `node --check electron/main.js` — passed.
- Targeted Ruff checks for all changed Python/test files — passed.
- Targeted speaker/wake/orb/electron/memory-limit tests — 71+ passed; full `python -m pytest -q --tb=short` — **1098 passed, 39 warnings, 0 failed/errors** in 417.80s.
- Tests updated/added: lazy 503→recovery health behavior, speaker idle unload/reload, lazy wake detector load/unload, ML runtimes not loaded on service import/creation, single shared orb WebGL renderer + hidden release, Electron V8 flag.
- Real-model speaker test was updated for the new health `loaded` field (real-model suite is skipped without model/WAV env vars).

## Notes
- Live Electron/GPU RSS was not re-measured in this environment; orb/Electron changes are covered by static checks and `node --check`.
- Existing untracked installer-build patch note was left untouched; no version bump, commit, or push was performed.
