# st100stepperdriver
Machining documents and info for the MicroResistor(tm) powered st100 stepper driver.
# ST100 Rev 2 — machining package README

Experimental Microresistor(s) / Microtransistor stepper driver, original quantity relay, Golden Center and Precision Guard. This is a mechanical and electrical design study, not released manufacturing data.

## Files
- ST100_Rev2_Machining.md: design history and mechanical specifications.
- ST100_Pinout_mm.csv: proposed carrier header and auxiliary pad coordinates.
- POT_IO_Electrical_Limits_Rev2.md: input targets and protection requirements.
- ST100rev2_Homer_Comparison.html: offline two-driver portrait simulation.
- Homer_Comparison_24V.jsonl: executed numerical results, rows [reference steps/s, [A4988 ink RMS mm, scheduled seconds, missed %], [ST100 ink RMS mm, scheduled seconds, missed %]].
- ST100_Rev2_3_chip_comparison.html and Baseline_24V_500mA.jsonl: historical three-driver baseline.
- LICENSE.txt: original project license notice; not a license to third-party characters.

## Mechanical and electrical targets
Carrier 15.24 x 20.32 mm, 1 mm thick; header pitch 2.54 mm, row spacing 12.70 mm. Top view lower-left datum. Auxiliary pads REF5 (6.12,10.16), POT_IO (7.62,10.16), GND (9.12,10.16), diameter 1 mm, tolerance ±0.05 mm. POT_IO 0–5 V target, 10k linear potentiometer, 1k series, 100 nF, 1M pulldown. Input impedance ≥1M excluding pulldown, leakage ≤100 nA, reference accuracy ±0.1%. 14-bit numerical resolution, 0–0.5 A model current, 12/24 V motor supply. Relay 5 us / 200 kHz unverified target. Absolute maximum and ESD limits unknown.

## Simulator
Open HTML in modern browser, enter 1–1,000,000 reference steps/s, magnification, supply and matched current; press Run. Upper panels actual trajectories; lower panels magnified deviations using S=T+M(A−T) and shared fit scale. Repeating diagnostic playback is not real elapsed time. Guard caps host schedule at 4000 reference steps/s; turn off for equal requested schedule. RMS is distance weighted over pen-down segments. A4988 is a reference model, not verified Broadcom hardware. Low-speed dwell approximation and 100 us integration step; results not hardware measurements.

## Fabrication release blockers
No die masks, Gerbers, validated contact geometry, independent selection mechanism or qualified analog readout. Verify mechanical fit unpowered. Independent overcurrent/thermal shutdown, recirculation, interlocks, ESD and input protection required before powered testing. Host coordination is essential; a STEP/DIR carrier cannot silently slow a coordinated path. Do not power unqualified hardware.

CC BY-NC-ND 4.0 notice for original project materials; no claim to third-party intellectual property.

## License — CC BY-NC-ND 4.0 International

The original ST100 Rev 2 project materials are designated for release under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International license (CC BY-NC-ND 4.0), subject to authorization by their rights holder.

You may share unmodified licensed materials for noncommercial purposes with appropriate attribution, a link to the license, and retention of applicable notices. You may not distribute adapted materials under this license. No additional legal or technological restrictions may be imposed on licensed uses. Statutory exceptions remain unaffected. No patent or trademark rights are granted. Third-party characters and other third-party materials are excluded. Materials are provided without warranty; hardware specifications remain experimental.

License: https://creativecommons.org/licenses/by-nc-nd/4.0/
Legal code: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

Attribution: ST100 Rev 2 / Microresistor(s) project, with the rights holder's supplied name and notices where available.
