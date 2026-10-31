# Getting Started

## Requirements
- Chrome or Edge on desktop (Web Serial). Firefox and Safari are not supported.
- The ALPS connected over **USB-C** (the UART link to a SHT36 only gives a digital trigger).
- Close Mellow's web tool and any serial terminal: only one program can hold the port.

## Record
1. Open the [web app](https://crispybuttermilkchickensalad.github.io/ALPS-logger/).
2. **Connect ALPS (USB)** and choose the port. No hardware? Use **Simulator**.
3. The live chart shows raw, filtered, the trigger threshold and (with Moonraker) Z.
4. **Start recording** / **Stop** for bench work, or enable [Moonraker](Moonraker-Integration) for one session per print.
5. Keep the tab open and optionally tick *keep screen awake*.

## Sessions
The *Recorded sessions* list lets you view (drag to zoom, double-click to reset), download CSV or delete. Data is stored only in your browser (IndexedDB). Nothing is uploaded.

CSV columns: `t_s, epoch, raw, filtered, z, x, y`. x, y and z are empty unless Moonraker was enabled.

## Threshold
Read and set the module's trigger threshold from the *Threshold* box. Values are in raw counts.

## Run locally
```
python -m http.server 8090 --directory docs
```
Then open http://localhost:8090. This also lets the page talk to a plain `http://` Moonraker.
