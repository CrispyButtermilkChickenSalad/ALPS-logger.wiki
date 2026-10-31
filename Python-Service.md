# Python Service (headless)

FastAPI + pyserial + SQLite logger for always-on use next to the printer. It has no G-code preview or calibration (those are web-app only).

## Windows
```
py -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python -m alps_logger --port COM5
```
Open http://127.0.0.1:8085. Add `--moonraker http://<pi-ip>:7125` to follow a remote printer (Moonraker `trusted_clients` must allow your PC).

## Raspberry Pi / Linux
```
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
sudo usermod -aG dialout $USER
ls /dev/serial/by-id/
.venv/bin/python -m alps_logger --port /dev/serial/by-id/<alps> --moonraker http://localhost:7125 --host 0.0.0.0
```
As a service: edit `deploy/alps-logger.service`, copy it to `/etc/systemd/system/`, then `sudo systemctl enable --now alps-logger`. UI at `http://<pi-ip>:8085`.

## Options
| Flag | Default | |
|---|---|---|
| `--port` | | serial port, or `auto` |
| `--simulate` | off | fake device |
| `--moonraker URL` | off | per-print sessions and Z |
| `--moonraker-api-key` / `MOONRAKER_API_KEY` | | if required |
| `--db` | `alps_logs.sqlite3` | database path |
| `--host` / `--web-port` | `127.0.0.1` / `8085` | UI bind |

## HTTP API
`GET /api/status`, `POST /api/session/start|stop` (JSON body, e.g. `{"name":"x"}`), `GET /api/sessions`, `GET /api/sessions/{id}/samples?max_points=`, `GET /api/sessions/{id}/csv`, `DELETE /api/sessions/{id}`, `POST /api/threshold {"value": n}`, `POST /api/threshold/read`, WebSocket `/ws`.

There is **no authentication**: keep it on a trusted LAN or behind an authenticating proxy.
