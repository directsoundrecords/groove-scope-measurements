# Ortofon 2M Black — 1 kHz Reference Check

Measurement ID: GS-2026-0021

Measured by Anonymous contributor. Published by Direct Sound Records.

Misura effettuata dopo aver diminuito velocità di rotazione dopo prima misurazione

## Setup

- turntable: Technics - SL-1210 GR
- tonearm: Technics
- cartridge: Ortofon 2M Black
- stylus: not\_recorded
- phono stage: not\_recorded
- test record: Ortofon Test Record
- test record track: not\_recorded
- vertical tracking force g: not\_recorded
- anti skate setting: not\_recorded
- alignment geometry: not\_recorded
- cartridge loading: not\_recorded
- phono gain db: not\_recorded
- audio interface reported label: USB-Audio - USB AUDIO  CODEC
- audio interface full model: Art - USB Phono Plus
- sample rate hz: not\_recorded

## DIN-shaped wow and flutter estimate

**0.017% RMS** is an estimate from the [saved rotation fingerprints](capture.json). The Android export contains only averaged speed readings for each angular section. Those averages lose some rapid fluctuations, so this estimate is excluded from comparisons with full-resolution DIN-shaped results.

Each track contains eight revolutions of 36 speed readings. We processed them in capture order at the mean rate for that track (measured RPM × 36 ÷ 60, about 20 readings per second), without interpolation. After discarding the first quarter, we applied Groove Scope’s speed conditioning and DIN-shaped weighting to the remaining 216 readings per track. The mean of the two unrounded RMS estimates (left 0.017667%, right 0.016838%) rounds to 0.017%.

The original recap below reports the unweighted readings.

## Measurement recap

### RPM and speed variation

| Metric | Result |
|---|---|
| Average RPM | 33.33 RPM |
| Error vs nominal | -0.01% |
| Left-track RPM | 33.33 RPM |
| Right-track RPM | 33.33 RPM |
| Left wow / flutter RMS | 0.098% / 0.027% |
| Right wow / flutter RMS | 0.102% / 0.024% |

Raw, unweighted RMS estimates split at 4 Hz; not a DIN/IEC weighted-peak rating.
### Electrical crosstalk

| Metric | Result |
|---|---|
| Left → right | -34.8 dB |
| Right → left | -33.0 dB |
| Directional difference | 1.8 dB |
| Reference-level difference | 2.8 dB |

More negative leakage means better separation. Keep interface gain unchanged between tracks.
### Azimuth indication

| Metric | Result |
|---|---|
| Comparison | Left/right leakage is closely matched |
| Suggested check | No directional adjustment indicated |

A 2 dB difference is a follow-up cue, not a cartridge tolerance. Confirm routing and track selection; make only small trial changes and repeat both captures.
### Left-track harmonic profile

| Metric | Result |
|---|---|
| THD (harmonics 2–5) | 1.08% |
| 2nd harmonic | -39.4 dBc |
| 3rd harmonic | -58.8 dBc |
| 4th harmonic | -59.8 dBc |
| 5th harmonic | -61.6 dBc |

Harmonics are relative to the expected main-channel 1 kHz fundamental.
### Right-track harmonic profile

| Metric | Result |
|---|---|
| THD (harmonics 2–5) | 1.25% |
| 2nd harmonic | -38.9 dBc |
| 3rd harmonic | -47.2 dBc |
| 4th harmonic | -51.3 dBc |
| 5th harmonic | -54.9 dBc |

Harmonics are relative to the expected main-channel 1 kHz fundamental.

## Source and reuse

[Corrected PDF](report-corrected.pdf) · [Original PDF](report.pdf)

[Saved capture](capture.json), [structured record](measurement.json), [checksums](checksums.sha256). Capture and exporter versions are separate. No raw audio is published.

Licence: CC BY 4.0. [Public measurement](https://measurements.directsoundrecords.com/groove-scope/measurements/GS-2026-0021.html).

## Changelog

- 1.0.2 — Added a DIN-shaped RMS estimate derived from the archived speed bins. The original readings and reports are unchanged.
- 1.0.1 — Corrected the cartridge name to Ortofon 2M Black. The original report and saved capture are unchanged.
- 1.0.0 — Published the approved submission.
