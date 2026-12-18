# Focus Timer PWA

Self-made demo/sample project with synthetic/no private data. Installable Pomodoro-style focus timer with configurable focus/break durations, pause/reset, localStorage session stats, web manifest, and service worker offline cache.

## Run
Serve this folder over HTTP, for example `python3 -m http.server 8000`, then open `http://localhost:8000`.

## Acceptance
- Timer starts, pauses, resets, and switches focus/break.
- Completed focus sessions persist in localStorage.
- Manifest is linked and service worker registers on HTTP(S)/localhost.
