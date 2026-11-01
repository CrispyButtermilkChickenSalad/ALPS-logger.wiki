# Long Print Capture

A print can run for hours. Storing every sample (hundreds per second) gives huge files that are mostly baseline noise. The **Capture for long prints** panel on the Record tab records three small, always-on summaries and keeps full-rate data only where something happens.

## What is stored

| Part | Content | Size for a 3 h print |
|---|---|---|
| **Summary trace** | One row per bucket (default 100 ms): min, mean, max, noise (standard deviation), filtered mean, Z, X, Y, sample count | ~100 k rows |
| **Layers** | One row per layer (needs Moonraker for Z): baseline (median), noise, min, max, peak deviation, event count | a few hundred rows |
| **Events** | One row per trigger: start, end, which triggers fired, peak deviation and when, baseline, Z/X/Y | as many as the triggers allow |
| **Raw** | Full-rate samples, depending on the mode | see below |

The min and max in each summary trace bucket mean short spikes are never averaged away.

## Modes

- **Summary trace + triggered raw** (default): raw samples are kept only from *Before* seconds ahead of an event until *After* seconds after it.
- **Full raw + summary trace**: every sample is kept, as in older versions.
- **Summary trace only**: no raw samples; events are still logged.

Changing settings applies at once, including to a running recording. The settings are saved in the browser.

## Event triggers (each can be switched off)

Deviation is measured from a slowly-adapting baseline (about 10 s time constant), so thermal drift over a long print does not trigger events. The baseline is frozen during an event, and an event that lasts over 30 s ends and re-baselines (a sustained shift is a new baseline, not one endless event).

| Trigger | Fires when |
|---|---|
| Noise band | the raw value is more than *k* × the recent noise from the baseline (default 6) |
| Deviation | the raw value is more than *N* counts from the baseline (default 2000, off) |
| Slope | the filtered value changes by more than *N* counts within *W* ms (default 1000 in 50 ms, off) |
| Layer change | Z changes by at least 0.05 mm and stays there for 1.5 s (needs Moonraker) |
| Marker | you press **Mark event now** (always available while recording) |

Nothing triggers in the first 3 s while the baseline settles. The first-layer squish, a nozzle dragging through a part and a clog tend to show up as noise-band or deviation events. Set deviation to roughly the force step you care about, once you know your counts per gram.

## Layers

A layer starts when Z moves by at least 0.05 mm and stays there for 1.5 s, so a short Z-hop is ignored. Plotting baseline and noise against layer number shows slow drift, such as nozzle wear or creep. Without Moonraker there is no Z, so no layer rows are produced.

## Viewing

Select a session with **View** (Sessions tab). For triggered or summary trace-only sessions the chart is drawn from the summary trace (mean with the min/max band) for the whole print. Below it:

- the **Layers** table and the **Events** table (time since start, triggers, peak deviation, Z);
- **Zoom** on an event jumps the chart to it, and **Raw** draws the kept full-rate samples around it (when the mode kept them).

## Export

From the summary box:

- `alps_<id>_<name>.summary.csv`: summary trace
- `alps_<id>_<name>.layers.csv`: layers
- `alps_<id>_<name>.events.csv`

The normal **CSV** button exports the kept raw samples (event windows only in triggered mode). With a calibration active, extra columns in your unit are added (`raw_mean_g`, `peak_dev_g`, ...), as for the raw CSV. When the raw rows don't cover the first 2 s, the automatic tare uses the summary trace. The `.meta.json` records the capture settings.

If auto-save to a folder is on, the three summary files are appended live next to the raw CSV (counts only). Backups include them too. The folder session list only shows the raw CSVs.

## Limits

- Raw data in triggered mode has gaps, so the G-code sync and PA analysis tabs only see the event windows. Use *Full raw* for those tests.
- A recording that is cut off (tab closed) loses the in-progress bucket, layer and event; everything flushed before that is kept.
- Folder sessions loaded from CSV only contain the raw CSV, not the summary trace.

## G-code preview

For triggered or summary trace-only sessions the G-code tab builds its colours from the **summary trace** (bucket mean, ~100 ms resolution) rather than the gappy raw rows, so the whole print is coloured. Toolhead positions come from the summary trace too. Very short features (< one bucket) are averaged. Full-raw sessions are unchanged. The PA analysis always uses raw samples, so record PA tests in *Full raw* mode.
## Navigating a chart

On the Sessions tab: mouse wheel zooms time at the cursor, shift+wheel pans time, ctrl+wheel zooms the Y axis, alt+wheel pans Y, dragging on the chart selects a window (time and Y) to zoom into, double-click shows everything. The + / - / Show all buttons and the scrollbar under the chart (drag the thumb to pan, click the track to jump) do the same for time. The Y + / - / Auto buttons and the vertical scrollbar at the chart's right edge do the same for Y; Auto returns Y to fit the visible data. Older `.env.csv` sidecar files are still hidden from the folder list.

