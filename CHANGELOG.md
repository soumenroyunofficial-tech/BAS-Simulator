# Changelog

This file summarizes notable user-facing updates to BAS Simulator.

## 2026-12-03 — Station visualization, antenna network, and interface refinement

### Ground Control and telemetry
- Improved readability of flight, position, mission-health, ground-station, module, and RF information.
- Refined the simulated communications acquisition and standby presentation.
- Improved the observation viewport rendering.

### Ground antenna network
- Added station-local daylight, twilight, and nighttime visualization.
- Refined the elevation radar grid and made the 10° horizon mask explicit.
- Expanded the antenna installation with additional structural and mechanical details.
- Retained simulated S-band link readouts, including carrier frequency, SNR, Doppler, range, and elevation.

### Station interior and observation viewport
- Added a seven-pane cupola viewport.
- Rendered the textured Earth scene through the observation window.
- Aligned the viewport with the simulated station position.

### Blueprint and documentation
- Retained five inspection modes: TOP, SIDE, FRONT, ISO, and EXPLODE.
- Improved project documentation and the in-app user guide.

> **Simulation disclaimer:** BAS Simulator is an independent conceptual educational project. Station hardware, orbital and environmental values, ground-station locations, RF parameters, and telemetry are simulated. The application is not an official ISRO product and does not connect to operational spacecraft or ground stations.
