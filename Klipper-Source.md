# Klipper source (ALPS as a Klipper MCU)

The Record tab's **Source** selector has two options: **Direct USB** (Mellow firmware, Web Serial) and **Klipper via Moonraker**, for an ALPS flashed as a standalone Klipper MCU per [autopa ALPS.md](https://github.com/G0BL1N/autopa/blob/main/docs/ALPS.md) (`[mcu alps]`, `[static_pwm_clock]`, `[load_cell_probe]` with `sensor_type: ads131m02`, ~488 SPS). The logger only reads; it never sends G-code or changes configuration.

## Why two Klipper modes

Moonraker's websocket accepts `printer.load_cell.dump_force` but never forwards the data (Moonraker only relays status updates and G-code responses). So:

| Mode | Rate | Needs | Notes |
|---|---|---|---|
| Moonraker only | ~5 Hz | `LOAD_CELL_CALIBRATE` done and a tare | Klipper only publishes `force_g` when calibrated and tared. It is a mean of ~0.5 s of samples, with min/max. Counts are rebuilt as `tare_counts + g × counts_per_gram`. Good for the overview and summary trace, not fast PA analysis. |
| Full rate via bridge | ~488 SPS | script running on the Klipper host | Raw counts (and grams when calibrated). |

## Running the bridge (on the Klipper host)

Copy `bridge/alps_klipper_bridge.py` to the host and run `python3 alps_klipper_bridge.py` (stdlib only, Python 3.9+). For always-on use install `bridge/alps-bridge.service` into `/etc/systemd/system/` and `sudo systemctl enable --now alps-bridge`. Options: `--socket` (default `~/printer_data/comms/klippy.sock`), `--host` (default `0.0.0.0`), `--port` (default 7126), `--cell` is chosen by the web app. It talks to Klipper's API socket (Klipper must run with `-a`, which Moonraker already requires), calls `load_cell/dump_force`, and serves newline-delimited JSON on `GET /stream?cell=load_cell_probe`; `GET /status` reports health. It reconnects automatically. Run it under systemd if you want it always on.

In the app choose *Data: Full rate via bridge*, the Moonraker URL, and the bridge URL (defaults to the same host on port 7126).

## Notes

- Print state and toolhead X/Y/Z still come from Moonraker, so G-code sync works as with USB.
- Klipper's counts may be scaled differently from Mellow's USB "raw": recalibrate per source. For Klipper sources "filtered" equals raw. Sensor orientation (`sensor_orientation`) is not reported in poll mode (assumed normal).
- Threshold controls (trigger level) are hidden: they configure Mellow's firmware only.
- An https page cannot reach `http://` Moonraker or the bridge. Run the app from `http://localhost` (e.g. `python -m http.server --directory docs`) or allow insecure content for the site.
- Moonraker must allow the page origin in `[authorization] cors_domains`. The bridge sends permissive CORS headers.
- Bridge timestamps are mapped onto the PC clock with a smoothed offset, so clock differences between the PC and the host don't matter.
