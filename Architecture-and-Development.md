# Architecture and Development

## Web app (`docs/`, static ES modules, no build step)
| File | Role |
|---|---|
| `index.html`, `js/ui.js`, `js/ui_tabs.js` | UI; tabs for live, G-code preview, calibration |
| `js/sources.js` | Web Serial and simulator sources |
| `js/recorder.js` | sessions; rows are `[t, raw, filt, z, x, y]` |
| `js/db.js` | IndexedDB and in-memory stores, `scanSamples` streaming |
| `js/moonraker.js` | poller (print state, position) and `fetchGcode` |
| `js/gcode.js` | parser, time planner, `posAt` |
| `js/sync.js` | `TimeMap`, `autoSync`, `aggregate` |
| `js/viewer3d.js` | dependency-free canvas 3D renderer and colormap |
| `js/calib.js` | fit, unit conversion, estimator, reference notes |
| `js/chart.js`, `js/data.js` | charts, downsampling, CSV |

## Python service (`alps_logger/`)
Headless equivalent: serial reader, SQLite storage, Moonraker poller, FastAPI UI.

## Tests
- JS: `npm test` (Node built-in runner, `tests-js/`).
- Python: `pip install -r requirements-dev.txt; python -m pytest`.

## Deployment
`.github/workflows/pages.yml` runs `npm test` and publishes `docs/` to GitHub Pages on every push to `main`.
