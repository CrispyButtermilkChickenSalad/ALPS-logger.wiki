# ALPS logger

Logger and analysis tool for the **Mellow FLY-ALPS pressure module**. It reads the module's raw and filtered ADC stream over USB-C, records it per print, and can overlay it on the G-code toolpath.

**Live web app:** https://crispybuttermilkchickensalad.github.io/ALPS-logger/

## Pages

- [Getting Started](Getting-Started): connect the device, record, export
- [Moonraker Integration](Moonraker-Integration): per-print sessions, CORS, mixed content
- [Klipper Source](Klipper-Source): use an ALPS flashed as a Klipper MCU (poll mode and full-rate bridge)
- [G-code Preview and Sync](G-code-Preview-and-Sync): 3D colour-coded preview and time sync
- [Force Calibration](Force-Calibration): counts to force, recommended values
- [Pressure Advance Testing](Pressure-Advance-Testing): in-air PA sweep, analysis, contact tests
- [Long Print Capture](Long-Print-Capture): summary trace, per-layer stats and toggleable event triggers for hours-long prints
- [Device Protocol](Device-Protocol): serial commands and stream format
- [Python Service](Python-Service): headless logger for the printer's Pi
- [Architecture and Development](Architecture-and-Development): code layout, tests, deployment
- [Troubleshooting and Limits](Troubleshooting-and-Limits)

## Which one do I use?

| | Web app (GitHub Pages) | Python service |
|---|---|---|
| Install | none | Python 3.9+ |
| Always-on logging | no (tab must stay open) | yes (systemd) |
| G-code preview, calibration | yes | no |
| Storage | browser IndexedDB | SQLite |

The serial protocol was reverse-engineered from [Mellow's web tool](https://mellow.klipper.cn/en/docs/ToolsDoc/fly-alps-tool) and is not officially documented.
