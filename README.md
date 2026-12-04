# ACROM Vessel Command

Maritime vessel-health and operations monitoring interface.

## v0.2 — Command dashboard engineering demonstrator

A desktop-first, three-column dashboard based on the approved visual reference: dark maritime styling, vessel camera panel, schematic display, digital instruments, propulsion, attitude, network diagnostics, power, and event history.

### Run locally

```powershell
git clone https://github.com/Saitanveesh/ACROMVES.git
cd ACROMVES
python -m http.server 8000
```

Open http://localhost:8000. For an existing clone, run `git pull origin main` first. No package installation is needed.

### Demonstration workflow

1. Observe synthetic telemetry, gauges and rolling trend graphs.
2. Pause and resume the simulator.
3. Inject a simulated link interruption; inspect sample age, stale-data warnings and missing chart samples. Restore the simulated link.
4. Load a local video recording and expand the camera panel. No file is uploaded.
5. Inspect the module information dialogs and export the session event log as JSON.

### Scope and limitations

All vessel telemetry and network metrics are synthetic. The initial camera view is an illustration, not footage. The schematic is fictional and is not a navigational chart. No live hardware, network controllers, remote actuation, actual vessel tracking, authentication, certified security, or production backend is implemented. Module dialogs describe integration status rather than representing completed standalone subsystems. Event history is held in memory only. Not approved for navigation or safety-critical use.

See [development roadmap](docs/ROADMAP.md) for proposed release gates. The UI is an engineering demonstrator, not an operationally certified product.
