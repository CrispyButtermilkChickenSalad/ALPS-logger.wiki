# G-code Preview and Sync

The **G-code preview** tab shows the toolpath in 3D and colours each segment by the ALPS counts logged while that segment was printed.

## Use
1. Pick a recorded session.
2. Load the G-code: upload a file, or **Fetch from Moonraker** (uses the file name stored with the session).
3. Sync the timing (below). Colours appear once synced.

## Sync
The G-code has only an estimated timeline, so session time = G-code time + offset (with possible drift).

**Auto-fit timing** matches the toolhead X/Y/Z positions logged from Moonraker to the G-code path:
- Windows of about 12 s are matched against the path. The first match is found by a wide offset search, then tracked forward and backward, so pauses and slicer-estimate drift are followed.
- Start macros not present in the file (heat, purge, bed mesh) just shift the offset.
- The result reports windows matched, rms error in mm and print duration.

**Manual**: enter the offset (seconds from session start to G-code start) and a time scale, then **Apply manual**. Use this for sessions without logged positions (older sessions, no Moonraker).

Accuracy is roughly one second (4 Hz position polling). Short, fast segments are blurred.

## Display
- Colour by mean, max, min or peak deviation from tare, using the filtered or raw signal.
- Colour range defaults to the 2nd to 98th percentile. Override with Min and Max.
- Values use the unit chosen on the [Calibration](Force-Calibration) tab (counts by default).
- Layer slider, travel-move toggle, Iso/Top/Front/Side views.
- Controls: drag to rotate, Shift or right-drag to pan, wheel to zoom, double-click to reset.
- Grey segments had no ALPS data.
- The tare is the captured tare, otherwise the session median.

## Parser
Supports G0/G1/G2/G3 (arcs linearised), G4, G28, G90/G91, G92, M82/M83, M204 and M220. Timing uses a Klipper-like planner (acceleration and junction deviation, default accel 3000).
