# Moonraker Integration (optional)

Klipper has no native driver for the ALPS data stream, so the logger talks to Moonraker only to learn the print state and toolhead position.

## Enable
Enter the Moonraker URL (e.g. `http://192.168.1.50:7125`), an API key if required, and press **Enable**.

Behaviour:
- A session starts when `print_stats.state` becomes `printing`.
- It stops on `complete`, `cancelled`, `error` or `standby`. `paused` keeps recording and Moonraker outages do not end a session.
- The session records the G-code file name, and Z, X and Y with every sample.
- Position comes from `motion_report.live_position` (falling back to `toolhead.position`), polled every 250 ms.

## CORS
Add the page origin to `moonraker.conf`:
```
[authorization]
cors_domains:
    https://crispybuttermilkchickensalad.github.io
    http://localhost:8090
```

## Mixed content
An https page cannot call a plain `http://` Moonraker. Options:
1. Run the page from `http://localhost` (see [Getting Started](Getting-Started)).
2. Serve Moonraker over https.
3. Allow "Insecure content" for the site in browser settings.

The page shows a warning when it detects this case.

## Fetching G-code
The [G-code preview](G-code-Preview-and-Sync) can download the printed file from `{url}/server/files/gcodes/<file>`.
