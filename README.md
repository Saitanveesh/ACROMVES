# ACROM Vessel

Maritime operational intelligence for civilian vessel operators, research teams and environmental monitoring.

## Current release: v0.1 — Maritime Command
A browser-based, read-only simulation of a shore operations workspace. Open `index.html` locally (no dependencies), or serve locally:

```sh
python -m http.server 8000
```

Visit http://localhost:8000.

### Implemented
- Overview with synthetic sensor telemetry and illustrative survey-area display
- Connectivity diagnostics, interruption injection and stale-data age
- Vessel health and environment integration status
- In-memory event history with JSON export
- Pause and resume simulation; responsive desktop/mobile layout

### Not implemented
Real vessel telemetry, geographic charts, AIS, video streaming, physical control, authentication, persistence, external networking, deployed hosting, or hardware integration. All readings are synthetic. The illustration is not a navigation chart. Do not use this software for actual navigation or safety-critical decisions.

## Product direction
Start with shore-side vessel monitoring and maintenance visibility. Validate customer demand before selecting vessel hardware. Candidate pilot: environmental research or water-quality monitoring with a crewed or supervised test platform. 5G is a candidate transport, not a guaranteed offshore service.

See [development plan](docs/ROADMAP.md) for release gates and validation.
