# Troubleshooting and Limits

| Symptom | Fix |
|---|---|
| Can't connect / port busy | Close Mellow's web tool and terminals; only one program can use the port |
| No reply to commands | Firmware 2.x needs newline-terminated commands (handled automatically) |
| No Web Serial | Use Chrome or Edge on desktop |
| Moonraker unreachable | Check `cors_domains`, URL, and mixed content (see [Moonraker Integration](Moonraker-Integration)) |
| Auto-fit fails | Needs positions logged via Moonraker; use manual offset/scale, or check the right G-code file is loaded |
| All segments grey | Time map is off or the session does not cover the print |

## Limits
- Tab must stay open while recording (web app). Use the [Python service](Python-Service) for unattended logging.
- Timestamps are host arrival times; USB buffering adds a few ms of jitter.
- Sync accuracy is about one second.
- Force defaults to counts; the ALPS sensor and gain are unpublished.
- The Web Serial path was not tested on hardware from the web app (the protocol was verified with the Python logger on COM6, firmware 2.1.2).
- Storage grows with sample rate x time (about 1300 samples/s).
