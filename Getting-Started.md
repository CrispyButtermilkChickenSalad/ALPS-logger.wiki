# Getting Started

## Requirements
- Chrome or Edge on desktop (Web Serial). Firefox and Safari are not supported.
- The ALPS connected over **USB-C** (the UART link to a SHT36 only gives a digital trigger).
- Close Mellow's web tool and any serial terminal: only one program can hold the port.

## UART probe and USB streaming together
The ALPS can stay wired to the toolboard (e.g. SHT36 over UART) as the Klipper probe while the USB-C stream is read by the logger or Mellow's web tool. User-tested: with the Klipper host and SHT36 powered on first and the ALPS already connected, plugging in USB afterwards worked. The trigger LED flashed under load, and both this logger and Mellow's tool saw the count change. The logger can stay connected the whole time. Untested: other power-up orders, and probing during a full print.

## Record
1. Open the [web app](https://crispybuttermilkchickensalad.github.io/ALPS-logger/).
2. **Connect ALPS (USB)** and choose the port. No hardware? Use **Simulator**.
3. The live chart shows raw, filtered, the trigger threshold and (with Moonraker) Z.
4. **Start recording** / **Stop** for bench work, or enable [Moonraker](Moonraker-Integration) for one session per print.
5. Keep the tab open and optionally tick *keep screen awake*.

## Sessions
The *Recorded sessions* list lets you view (drag to zoom, double-click to reset), download CSV or delete. Data is stored only in your browser (IndexedDB). Nothing is uploaded.

CSV columns: `t_s, epoch, raw, filtered, z, x, y`. `raw` and `filtered` are **always ADC counts**, so exports stay comparable between sessions. x, y and z are empty unless Moonraker was enabled.

## Keeping your data safe

Sessions are written to your browser's IndexedDB while recording, so closing the tab keeps what was captured (the recording itself stops). To protect against the browser deleting site data:

- **Persistent storage:** the app asks the browser to keep its data; the *Keep your data safe* panel shows whether it was granted.
- **Auto-save to folder (Chrome/Edge):** pick a folder and each new session is also appended live to `alps_<id>_<name>.csv` there (counts only, same columns as the manual CSV). The permission may need re-enabling after a restart (button appears). Starts with the next session, not one already recording. Write errors are shown but never interrupt recording.
- **Backup / restore:** *Backup all sessions* downloads one JSON file; *Restore from backup* adds its sessions back as new sessions.
- **Unattended logging:** use the [Python Service](Python-Service), which does not depend on a browser tab.

## Calibrated export If a calibration is active on the Calibration tab (counts/gram set, by fit or estimate), the CSV gains two extra columns, `force_raw_<unit>` and `force_filtered_<unit>` (g, N or kg), computed as `(counts - tare) / counts_per_gram`. A `.meta.json` file is downloaded alongside with the unit, counts/gram, tare (and whether it was captured or auto-taken as the median of the first 2 s), sign inversion, and column units. Keep both files together for research logs. With no calibration only the count columns are written. The calibration used is the one in your browser at the time you press CSV, not a per-session record, so keep the meta file. The Python service CSV is counts only.

## Threshold
Read and set the module's trigger threshold from the *Threshold* box. Values are in raw counts.

## Run locally
```
python -m http.server 8090 --directory docs
```
Then open http://localhost:8090. This also lets the page talk to a plain `http://` Moonraker.

## Recent session and folder sessions
- **Most recent session** (Record tab) shows the latest recording with stats, a chart, and Zoom view / CSV / "Use in G-code tab" buttons. It is an overview: choose a window (30 s to 15 min, or the whole session) and scroll through longer recordings with the bar under the chart (or the mouse wheel). "Y scale" fits the vertical axis to the visible window (default) or the whole session, and Y + / Y - zoom it. Use Zoom view for analysis.
- **Saved sessions in folder** lists the CSVs auto-saved to the folder you chose under "Keep your data safe" (Chrome/Edge). Each row has **View**, **Import** (copy into the browser database) and **G-code tab**.
- The **G-code preview** and **PA test** session pickers have two groups: browser sessions and folder sessions.
- Folder CSVs hold counts only (extra `force_*` columns are ignored), and the Moonraker file name is not stored, so fetch or load the G-code manually.

## Tabs

Record (device, live chart, capture settings, latest session) � Sessions (all recordings, summary, folder list) � G-code preview � Calibration � PA test � Settings (Moonraker, data safety).
