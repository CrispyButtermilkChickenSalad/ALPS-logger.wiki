# Force Calibration

By default everything is in **arbitrary counts**. Mellow does not publish the ALPS sensing element, gain or sensitivity, so no specification-based conversion is possible. Calibrate with a known mass.

## Procedure
1. Connect the device (or simulator) and open the **Calibration** tab.
2. Unload the toolhead and press **Capture tare**.
3. Apply a known mass (ideally press the nozzle onto a scale on the bed), enter it in grams, press **Capture point**. Repeat for several masses. A 0 g point is allowed.
4. With two or more points, a least-squares fit gives counts per gram, tare and R². Press **Apply fit**.
5. Choose g, N or kg. *Invert sign* flips direction if compression reads negative.
6. **Reset to arbitrary counts** returns to the default.

Settings persist in the browser (`localStorage`, key `alpsCalib`).

## Recommended values and sources
- **Resolution**: the ADS131M02 is 24-bit with a +/-1.2 V range divided by PGA gain: 1 count = 143.05 nV at gain 1 and 1.12 nV at gain 128. [TI product page](https://www.ti.com/product/ADS131M02)
- **Known-mass calibration**: Klipper recommends tare, then a known weight, using as much of the sensor range as is safe (at least 1 kg if the hardware tolerates it). [Klipper load cell guide](https://www.klipper3d.org/Load_Cell.html#calibrating-a-load-cell)
- **Trigger force**: choose conservatively. A 100 g trigger can reach about 350 g peak before the toolhead stops, growing with probe speed. [Klipper](https://www.klipper3d.org/Load_Cell.html#trigger_force)
- **Tare drift**: zero shifts with temperature and stress. Re-tare at printing temperature. [Klipper](https://www.klipper3d.org/Load_Cell.html#reference_tare_counts)

## Estimator
For a standard bridge load cell: `counts/g = (excitation x sensitivity_mV/V x 1e-3 / capacity_g) / (1.2 / 2^23 / gain)`.

Example: 1 kg cell, 1 mV/V, 3.3 V, gain 128 gives about 2,953 counts/g. This is an order-of-magnitude guess only. **Use estimate** marks the calibration as ESTIMATED, and a known-mass fit always replaces it.
