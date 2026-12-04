# ACROM Vessel — product and engineering roadmap

Status: proposed direction; v0.1 simulated UI foundation exists. No hardware or market validation has occurred.

## Product hypothesis
Civilian operators of small commercial and research vessels benefit from a single workspace for vessel health, environmental data, communication visibility and operational records. Test willingness to pay through interviews with operators, researchers and maintenance teams. Do not assume demand from regulatory developments alone.

## Workspaces
| Workspace | Purpose | State |
| --- | --- | --- |
| Overview | Vessel and data freshness | Simulated |
| Connectivity | Link condition and outage reporting | Simulated |
| Vessel health | Battery, temperature, leaks, maintenance | Partial simulated |
| Environment | Water-quality measurements | Partial simulated |
| Event log | Operational history and export | Session only |
| Fleet | Authorized vessel inventory | Planned |
| Charts | Licensed, authoritative chart context; not a replacement for approved navigation systems | Planned |
| Media | Authorized camera viewing with access control | Planned |
| Security | Authentication, least privilege, audit and device identity | Planned |

## Release gates
1. v0.1: read-only synthetic dashboard, clear simulation labeling, outage and stale-data UX.
2. v0.2: separate telemetry API and UI; schema validation, timestamps, unit normalization, explicit data provenance, durable event storage, authentication and tests.
3. v0.3: authorized bench sensor integration, calibrated measurements, recorded telemetry replay, fault injection, and independent verification of data quality.
4. v0.4: supervised civilian field pilot after approvals, risk review, and defined operating limits. Measure telemetry completeness, reporting latency, service availability and maintenance usability; publish actual results with test conditions.
5. Hardware decision: select vessel class and sensors only after the application, environmental constraints, budget and operator requirements are confirmed. No remote actuation in this baseline.

## Network scope
Evaluate commercially available shore Wi-Fi, cellular and satellite services for monitoring requirements and subscription costs. Coverage, latency and availability must be measured for the intended area. No claim of guaranteed range. The platform must explicitly distinguish stale and missing readings from current data.

## Architecture direction
Independent frontend, authenticated read-only data API, validated telemetry storage and event history. Keep synthetic, replay and hardware data sources distinct. Use versioned contracts, UTC timestamps, source identity, and explicit quality flags.

## Evidence and safety
- IMO MASS Code: https://www.imo.org/en/mediacentre/pressbriefings/pages/imo-adopts-mass-code.aspx
- India fishing vessel communication programme: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2225774&lang=1&reg=6
- These are market signals, not proof of customer demand or regulatory approval.
- Before field use: verify applicable local maritime regulations, chart licensing, privacy obligations, vessel supervision and recovery arrangements.
- No hardware controls or real navigation functionality are included in the current release.
