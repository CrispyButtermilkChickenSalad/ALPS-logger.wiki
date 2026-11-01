# Pressure Advance Testing

The **PA test** tab generates a pressure-advance (PA) test G-code and analyses an ALPS recording of it. The method follows [KAPAT](https://github.com/vzagranichnyy/KAPAT) and [PrusaPATuner](https://github.com/CNCKitchen/PrusaPATuner): the load cell is used as a back-pressure sensor while extruding a slow / fast / slow flow square wave for each PA value K.

> **Status: experimental.** The analysis is verified against a simulated first-order back-pressure model, not yet on real extrusion. Whether the ALPS (and its mounting) sees enough extrusion back-pressure is unknown. Run the in-air test first and check the step size.

## Principle

If K is too low the force rises slowly after a flow step and has a tail after the step down. If K is too high it overshoots, then undershoots after the fall. At the right K the force follows the commanded flow as a clean square wave.

## 1. In-air sweep (contact-free reference)

1. Heat the nozzle, park it clear of the bed and any part (default X110 Y110 Z30, change in the tab).
2. In `printer.cfg` set `[extruder] max_extrude_cross_section` to the value the tab prints (the wobble move has a tiny cross-section).
3. Start recording (Record tab or Moonraker, in Full raw capture mode) **before** starting the print and keep it running after.
4. Run the generated file. For each K: one slow/gap leg, then N x (fast 0.25 s, slow 1.0 s).

Klipper only applies PA to moves with an X/Y component, so extrusion is paired with a tiny 0.05 mm wobble move (alternating direction).

## 2. Analysis

Choose the session, set the same timing/K range as the generator, press **Analyse**.

- Polarity is auto-detected (invert manually if needed).
- Bursts are found from the signal using a Schmitt trigger at 60 %/40 % of the signal span. No clock sync with the printer is needed; blocks are split by the longer gap leg.
- Per burst (the first of each K block is skipped as warm-up): step size, overshoot, undershoot, plateau creep, tail, and signed rise/fall edge errors R and F. S = R - F.
- **K (signed zero)** is where S crosses zero (primary estimate). **K (composite)** is the minimum of a combined normalised cost (cross-check). If they disagree, trust neither without looking at the overlay chart.
- The overlay shows the normalised mean burst per K; colour runs from low K (blue) to high K (red).

Warnings tell you if blocks are missing, S never crosses zero (widen K range) or crosses several times (noisy).

## 3. Practical tests with back pressure from contact

In-air extrusion has no contact force. Real prints add squish force against the bed or previous layer, which can swamp pressure signals along the nozzle axis. Options, in order of effort:

1. **Single-layer line test (Mode: lines on bed).** One line per K, with slow/fast segments along the line (speed x time long). Set Z carefully (first layer height). The contact force is roughly a constant offset per line and the analysis works relative to the local baseline, so edges are still visible. Compare K with the in-air result: the difference shows the contact contribution. Use a smooth, clean bed and a slightly higher first layer to reduce squish.
2. **Differential Z.** Repeat the line test at two Z offsets (e.g. +0.0 and +0.1 mm). What changes between runs is squish; what stays is pressure.
3. **Tuning tower / corner pattern.** Print a normal part with Klipper's `TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.005` while recording with Moonraker. Use the G-code preview and sync to inspect force transients at corners and speed changes per layer. This is qualitative for now (no automatic per-layer analysis yet).

Caveats: the ALPS measures along the nozzle axis; bed contact forces may dominate; sync with the G-code is accurate to about 1 s; values are in counts unless you calibrated on the Calibration tab.

## Limits

- Timing is host arrival time (about 1300 Hz), not Klipper print_time as in KAPAT, hence the anchor-free design.
- Not implemented from the references: bisection/secant auto-search, Max Flow test, Live Map per layer, touch probe.
- The default flow (19.24 mm^3/s fast, 1.92 mm^3/s slow) comes from the references; lower it for a weak hotend.
