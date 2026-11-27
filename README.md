# soku-perf

An AI agent skill (`SKILL.md`) for **zero-regression, profile-first performance tuning** across desktop (WebView2 / Tauri / Electron), web SPA, and CLI/backend applications.

[日本語版 README](README.ja.md)

## Proven Results (on [syki](https://github.com/youshinh/syki))

| Metric | Before | After | Gain |
|---|---:|---:|---|
| Cold startup (`coldAppReadyMs`) | 837.8 ms | **423.3 ms** | **-49.5%** |
| Warm `app_ready` (best) | 328.3 ms | **288.4 ms** | **Sub-300 ms** |
| `initApp()` execution | 40.9 ms | **2.0 ms** | **20x faster** |
| Cloud-drive search (Google Drive, 88 files) | ~1,100 ms | **< 1 ms** | **> 1,000x faster** |
| Functional regressions | — | **0** | Full E2E + unit tests PASS |

## Install as an Agent Skill

```bash
# Antigravity / Gemini global skills
git clone https://github.com/youshinh/soku-perf.git ~/.gemini/config/skills/soku-perf
```

## Core 4-Phase Loop

1. **Phase-Split Millisecond Profiling**: Instrument 5–8 monotonic phases (1 cold + 3–5 warm runs) and target only the single largest delta interval.
2. **6 High-Leverage Patterns**:
   - **P1**: Boot-time forced synchronous layout elimination (`focus()`, `selectionStart`, `offsetWidth`, `getBoundingClientRect()`).
   - **P2**: Non-critical CSS/JS deferred splitting + `Cache-Control: public, max-age=31536000, immutable` caching.
   - **P3**: Overlap runtime init wait time with background asset pre-decompression & worker pool pre-spawn; offload blocking OS shell IPC.
   - **P4**: Adaptive `(mtime, len)` in-memory cache with subdirectory mtime tracking for slow/cloud drives.
   - **P5**: Isolated A/B benchmarking before adopting runtime flags.
   - **P6**: Static top-level DOM reference audit before lazy-mounting large HTML modals.
3. **Multi-Run Statistical Verification**: Judge by cold, warm median, and warm min against baseline history.
4. **Zero-Regression Gate**: Real-browser E2E + unit + static contract tests must pass 100%.

## License

MIT
