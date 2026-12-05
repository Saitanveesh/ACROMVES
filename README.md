# ACROM Vessel Command

<!-- project-brief -->
**Maritime systems / monitoring** · `Interface demonstrator`

Read-only synthetic instrumentation; no live vessel or physical control.
<!-- /project-brief -->

Read-only battery-electric vessel monitoring engineering demonstrator.

## v0.3 — Unified command console

Desktop viewport layout with one command enclosure, compact instrumentation, battery and electrical monitoring, recorded video playback, acquisition controls, and communications diagnostics. Smaller displays use a scrolling responsive layout.

### Run

For an existing clone, stop the previous server using Ctrl+C, then:

```powershell
git pull origin main
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 and press Ctrl+F5 if needed. No package installation.

### Available functions

- Fullscreen console and module selection.
- Synthetic battery state of charge, voltage, temperature, power and calculated current (P/V).
- Synthetic electric propulsion measurements, attitude instruments and rolling graphs.
- Pause/resume acquisition, inject an interruption and restore the synthetic stream; stale data and graph gaps are identified.
- Load, clear and expand a local video recording; files stay in the browser.
- Export the most recent 3,600 synthetic telemetry records as CSV and session events as JSON.

### Verification

JavaScript syntax, literal DOM references, initialization and simulated pause/resume/interruption/recovery were checked with a minimal DOM harness. Actual browser rendering and hardware testing remain pending.

### Limitations

All measurements are synthetic; the electrical model is illustrative, not a validated BMS or battery discharge model. No live vessel, real camera stream, navigation data, physical control, authenticated backend or security certification is provided. The schematic is fictional and not suitable for navigation. Event and telemetry records are held in memory only. Security status and diagnostics dialogs disclose integration limitations.

See [roadmap](docs/ROADMAP.md).
