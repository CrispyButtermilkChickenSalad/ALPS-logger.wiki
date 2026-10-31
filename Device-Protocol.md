# Device Protocol

Reverse-engineered from [Mellow's web tool](https://mellow.klipper.cn/en/docs/ToolsDoc/fly-alps-tool). Not official; may change with firmware.

Serial over USB-C, text. Baud rate is not significant (115200 works).

| Command | Meaning |
|---|---|
| `version` | replies `version:X.Y.Z` |
| `v` / `uv` | start / stop the data stream |
| `rt` | read threshold, replies `SAMPLE_THRESHOLD=<n>` |
| `set <n>` | set trigger threshold |

Stream line: `a=<raw>,b=<filtered>`, about 1300 Hz on firmware 2.1.2 (idle values around -670000 counts, threshold 20000 on the tested unit).

## Firmware differences
- **2.1.x**: commands **must end in a newline**; without one there is no reply.
- **1.0 / 1.0.0**: commands are sent **without** a trailing newline, and `a=` and `b=` arrive on separate lines (the missing value is stored as NULL). The logger detects this from the version reply.

The logger never sends `flyboot` (bootloader).

## Klipper
The SHT36 UART connection is a digital trigger only; it does not expose the stream.
