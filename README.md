# BAS Simulator
### Bharatiya Antariksh Station Simulator

**BAS Simulator** is an independent Android-based 3D space-station simulation project inspired by the vision of India's future human-spaceflight capabilities.

**Dedicated to ISRO and the people working to advance India's space exploration journey.**

> **Official-status disclaimer:** BAS Simulator is an independent, privately developed educational and simulation project. It is **not an official application of ISRO or the Government of India**. It is not owned, developed, operated, authorized, sponsored, affiliated with, or endorsed by ISRO, the Government of India, or any government department or agency. The project is inspired by India's space ambitions; its station design, systems, ground network, and simulated operations are conceptual and do not represent official designs, specifications, infrastructure, or operational capabilities.

---

## Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/def4d89c-7bf7-4347-90a4-23cc98d5b7b0" alt="BAS Simulator screenshot 1" width="48%" />
  <img src="https://github.com/user-attachments/assets/c2e32b1a-0041-4b1a-86ee-90e5072fb3cf" alt="BAS Simulator screenshot 2" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/078208fd-e8a2-4cf7-a3c6-c7957838e943" alt="BAS Simulator screenshot 3" width="48%" />
  <img src="https://github.com/user-attachments/assets/67391974-fce2-44ea-b29c-552b5ba4db44" alt="BAS Simulator screenshot 4" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/7eb4503c-39dd-45c4-a3e3-af15c80f3a2e" alt="BAS Simulator screenshot 5" width="48%" />
  <img src="https://github.com/user-attachments/assets/2699ae4d-7ba4-4731-b231-c4cb2c6558ec" alt="BAS Simulator screenshot 6" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/1bf0afc9-98bb-46d4-b921-21c0bba0266c" alt="BAS Simulator screenshot 7" width="48%" />
</p>

---

## Overview

BAS Simulator combines an interactive conceptual space station, orbital visualization, first-person interior exploration, ground-track mapping, subsystem telemetry, engineering blueprints, and a ground-antenna operations screen in an Android application.

The project is built in Java with native Android Views and OpenGL ES 3.0. The 3D renderer uses an eight-bit stencil buffer for the interior Earth-view portal. Its goal is to explore the presentation of spacecraft and mission-control concepts through an interactive learning project—not to reproduce an operational spacecraft or ground segment.

## Features

### Orbital environment
- **Interactive 3D orbital view** — Explore the station and Earth with touch-based camera rotation, zoom, and pan.
- **LIVE UTC synchronization** — Synchronizes orbital progression and solar lighting with the real-world UTC clock.
- **Earth visualization** — Includes an animated cloud layer, atmospheric limb glow, coastal city lights on the night side, and polar aurora effects driven by the simulated Sun direction.
- **Orbital lighting and eclipse logic** — SUNLIT / UMBRA status is evaluated from the station's orbital position relative to the Sun and the geometric Earth-shadow limit for the conceptual 400 km orbit.
- **Simulation clock** — Smooth frame-stepped progression supports 1×–240× time warp, PAUSE / RESUME and RESET. LIVE UTC synchronizes the orbit to the real UTC clock at 1×; time-warp controls are not used in that mode.

### Station exploration
- **Five-module first-person interior** — Explore the Science & Materials Lab (MOD-01), Crew Habitation (MOD-02), Central Command & Docking Hub (MOD-03), ECLSS Life Support (MOD-04), and Observation & Comms (MOD-05).
- **Pressurized-hull and hatch interactions** — Interior collision boundaries and four interlocking dual-leaf hatches (H1–H4); open the relevant hatch before moving between connected module areas.
- **Nadir Cupola viewport** — MOD-05 includes a seven-pane Earth-observation viewport aligned with the live station ground position, using an OpenGL stencil portal to reveal the textured Earth scene.
- **Live cabin information** — The interior interface presents module identity, cabin pressure, oxygen level, and hatch-state telemetry.

### Mission and engineering interfaces
- **Ground Control (GND)** — Mission overview, station status, clock, and module summary.
- **Ground Track (TRK)** — 2D orbital ground track with day/night terminator shading and visibility cones for five simulated ground-station locations.
- **Subsystems (SYS)** — Six mission-style system panels for power, thermal, communications, life support, attitude control, and propulsion, with live gauges and waveform visualizations. The communications RF-lock state follows simulated ground-station line-of-sight; acquisition requires at least 10° elevation.
- **Engineering Blueprint (BPR)** — Interactive TOP, SIDE, FRONT, ISO, and EXPLODE views with selectable component inspection, including the COM-02 mast and sensor arrangement at STR-01 hardpoints.
- **Ground Antenna Network (ANT)** — Select Bengaluru ISTRAC, Sriharikota SDSC, Port Blair, Lucknow, or Mauritius. The screen presents a conceptual 32 m IDSN-style Cassegrain dish, azimuth/elevation tracking, slant range, S-band RF-link state, SNR, and Doppler telemetry. The antenna visualization includes a standby scan, acquisition beam effects, and station-local day / twilight / night sky presentation.
- **Antenna structure visualization** — The rendered ground installation depicts a segmented concave reflector, vertex-mounted tapered feed horn, four feed-support struts, rear spaceframe and counterweight, gunmetal elevation bull gear, stepped concrete pedestal, azimuth catwalk, and telemetry cabin. Radar arcs and the dashed 10° horizon mask make the pointing geometry easier to interpret.
- **Flight Operations User Guide** — Built-in five-section interactive guide covering the simulator's controls, views, and conceptual modules.
- **About the Creator (ABOUT / ABT)** — A dedicated profile page with creator portrait and bio, project overview, ISRO dedication, contact actions, and the Made in India identity. It opens from the **ABOUT** button beside **USER GUIDE** in the Ground Control header.

### Audio and interface
- **Synthesized interface sound effects** — Console clicks, navigation chimes, and pneumatic-style hatch tones are generated locally for UI feedback.
- **Optional ambient soundtrack** — In-app ambient audio can be controlled independently of the synthesized interface sounds.
- **Mission-control presentation** — Dark technical panels, telemetry readouts, and a compact navigation rail designed for landscape use.

## Navigation

The main interface is organized around these sections:

| Tab | Purpose |
|---|---|
| GND | Ground Control and mission overview |
| 3D | Interactive orbital scene |
| INT | First-person station interior |
| TRK | 2D ground track and station visibility |
| SYS | Subsystem gauges and telemetry |
| BPR | Engineering blueprint and component inspection |
| ANT | Ground antenna and RF-link visualization |

### Ground Control header actions

The Ground Control header provides two separate actions beside the simulator title:

- **ABOUT** — Opens the creator page (ABT), including the creator profile, project description, dedication to ISRO, contact options, and Made in India footer.
- **USER GUIDE** — Opens the interactive five-section Flight Operations & User Guide. Its Back action returns to the previous page when opened from About, or to Ground Control otherwise.

ABT is a dedicated About page, not an item in the left navigation rail. The left rail contains GND, 3D, INT, TRK, SYS, BPR, and ANT.

## Technology stack

| Component | Technology |
|---|---|
| Language | Java |
| Android application ID | `com.bas.simulator` |
| 3D rendering | OpenGL ES 3.0 |
| Android UI | Native Android Views |
| Audio effects | Android AudioTrack and MediaPlayer |
| Minimum Android version | Android 6.0 (API 23) |
| Target Android SDK | 36 |

## Download and install

**Current public release: v0.1.0**

[Download BAS Simulator v0.1.0 — APK](https://github.com/soumenroyunofficial-tech/BAS-Simulator/releases/download/v0.1.0/BAS-Simulator-v0.1.0.apk)

[View release details and updates](https://github.com/soumenroyunofficial-tech/BAS-Simulator/releases/tag/v0.1.0)

### Installation

1. Download the APK using the link above.
2. Open the downloaded APK on your Android device.
3. If prompted, allow your browser or file manager to install unknown apps.
4. Follow the Android installation prompts.
5. Launch BAS Simulator.

### Device requirements

- Android 6.0 (API 23) or newer.
- OpenGL ES 3.0 support.
- A capable GPU is recommended for the 3D orbital environment.

## Simulation scope and limitations

BAS Simulator is a **conceptual visualization and educational software project**.

- Orbital values, geometric eclipse estimates, UTC-driven environmental effects, communication-link calculations, antenna readouts, mission telemetry, subsystem readouts, environmental values, and station status indicators are generated by the app for simulation and educational visualization. They are not validated operational data.
- The 10° communications acquisition mask, S-band carrier label (2245.5 MHz), SNR, Doppler, station-local sky state, and dish pointing are simulated values and are not evidence of a real radio link.
- Ground-station names, map positions, antenna geometry, carrier-frequency labels, SNR, Doppler, and visibility calculations are illustrative simulation parameters. The app does not connect to ISTRAC, SDSC, a real ground station, spacecraft, satellite, or ISRO system.
- The application does not provide validated orbital mechanics, engineering analysis, spacecraft control, mission planning, or safety-critical calculations.
- The station geometry, module arrangement, equipment, and operating concepts are not official ISRO designs.
- Visual similarity to real aerospace systems is for educational presentation only.

Do not use the application for real-world navigation, engineering decisions, spacecraft operations, or safety-critical purposes.

## Dedication and affiliation

This project is dedicated to **ISRO (Indian Space Research Organisation)** and India's wider space-science and engineering community, in appreciation of their contributions and inspiration.

The name ISRO and related institutional marks belong to their respective owners. Their mention here expresses dedication only and does not imply sponsorship, approval, partnership, or endorsement.

## Copyright and licensing

The original project source code is licensed under the **MIT License**. This public showcase provides project documentation and the downloadable Android APK; it does not publish the development source files. See [LICENSE](LICENSE) and [COPYRIGHT](COPYRIGHT).

The MIT License applies to the original source code authored for this project. It does **not automatically grant rights** to photographs, portraits, audio, textures, maps, logos, trademarks, or other third-party materials included in the repository. See [NOTICE.md](NOTICE.md) for the asset and attribution notice. Unless a separate license or permission is documented for an asset, do not assume that it may be reused or redistributed.

## Project history

See [CHANGELOG.md](CHANGELOG.md) for a summary of notable project updates.

## Feedback

Feedback, bug reports, and thoughtful suggestions are welcome. Please use the repository's [GitHub Issues](https://github.com/soumenroyunofficial-tech/BAS-Simulator/issues) page.

## Author

**Soumen Roy**

- GitHub: [@soumenroyunofficial-tech](https://github.com/soumenroyunofficial-tech)
- Repository: [BAS-Simulator](https://github.com/soumenroyunofficial-tech/BAS-Simulator)

---

*Built as an independent learning and engineering project. Dedicated to India's journey in space exploration.*
