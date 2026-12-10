# Marawah Mangrove Oil-Spill Patrol Pod

> **Tathweer Hackathon — Track 1: Environment**  
> Autonomous, wildlife-safe surface patrol mesh for early oil-sheen detection inside the shallow mangrove creeks of **Marawah Marine Biosphere Reserve** (Al Dhafra, Abu Dhabi, UAE).

---

## 1. The Problem

Marawah Marine Biosphere Reserve protects critical *Avicennia marina* (gray mangrove) forests, seagrass meadows, sea turtles, and one of the world's largest populations of **dugongs**. While the reserve faces multiple stressors—dredging and altered hydrodynamics, 35 °C+ summer water temperatures and 45–48 PSU hypersalinity, transboundary microplastics (1.76 Pollution Load Index near offshore islands like Bu Tinah), and episodic algal blooms—**offshore oil and gas spills represent the #1 acute, irreversible threat**:

- **High-Risk Proximity:** Major offshore energy infrastructure (including ADNOC's Hail and Ghasha concession overlapping ~25% of the reserve) and busy Gulf shipping lanes sit directly adjacent to Marawah.
- **Slow-Flushing Basin:** The Arabian Gulf is shallow (max ~35 m) with a ~5-year flushing time and slow tidal exchange in Al Dhafra.
- **Rapid Ecological Damage:** Oil slicks pushed inland by incoming tides coat mangrove breathing roots (*pneumatophores*), suffocating trees and persisting in oxygen-poor sediments for years.

---

## 2. Existing Solutions, Current UAE Measures & Their Gaps

The UAE government, Environment Agency – Abu Dhabi (EAD), NCEMA, and ADNOC maintain strong regional defenses:
- **Permitting & Zero-Discharge Rules:** Mandatory EIAs under EAD's 2023 Protected Areas Policy and ADNOC's zero-discharge policy within Marawah, plus biodegradable machinery oils and concentrated artificial drilling islands.
- **Remote Sensing & Coastal Buoys:** EAD tracks open-water slicks via Synthetic Aperture Radar (SAR) satellites and AI models on its Environmental Data Portal, supported by coastal water-quality buoys at Marawah and Bu Tinah.
- **Tiered Emergency Response:** Pre-staged booms, skimmers, and dispersants under the National Oil Spill Contingency Plan at Ruwais, Arzanah, Mubarras, and Das Islands.

### Where Current Measures Still Have Gaps
| Gap | Why It Matters in Marawah |
| :--- | :--- |
| **No real-time hydrocarbon sensors on buoys** | Existing coastal buoys track 7 general parameters (temperature, pH, salinity, conductivity, dissolved oxygen, blue-green algae, chlorophyll-a), not dissolved hydrocarbons or surface oil sheens. |
| **Satellite SAR canopy blind spots** | Spaceborne radar cannot penetrate dense mangrove canopies—oil trapped inside intertidal creeks often goes unseen until vegetation dies back months later. |
| **SAR "look-alikes" & wind-window limits** | SAR only works reliably at 3–10 m/s wind speeds; calm sheltered creeks, algal blooms, and natural organic films mimic oil slicks. |
| **Satellite revisit lag vs. tidal drift** | Public SAR satellites (e.g., Sentinel-1) have multi-day (~6-day) revisit cycles, while tidal currents can push a nearby spill into mangrove roots within hours. |
| **Disconnected wildlife alerts** | Spill detections are not automatically tied to fine-scale mangrove creek telemetry for rapid, targeted booming. |

---

## 3. Our Solution: V3 Autonomous Mangrove Patrol Pod

We deploy a **low-cost, solar-assisted swarm of 40 cm autonomous surface pods** that patrol shallow mangrove channels (~20 cm depth) during mid-to-high tide, distinguish real oil sheens from Gulf algal blooms on site, and stream geotagged LoRa alerts before oil reaches the roots.

### 3D Model — V3 Field Pilot



*(Save the generated V3 Field Pilot 3D CAD cutaway image to `docs/pilot_3d_model.jpg` in your repository so GitHub renders it inline above.)*

---

## 4. How It Works

### A. Non-Contact Oil-vs-Algae Optical Detection
- **Bow Shaded Hood:** Positioned ahead of the hull wake a few centimeters above the water surface. Keeping optics out of the water prevents rapid Gulf biofouling (algae/barnacles in 35 °C+ / 45–48 PSU water), while the black hood blocks harsh sunlight glare.
- **Spectral Ratio Filtering:** A **365 nm UV LED** excites surface fluorescence read by a **10-channel AS7341 spectral sensor** (scaling to an **LDI ROW** pulsed fluorometer in the Field Pilot):
  - **415 / 445 nm (Blue-Violet):** Petroleum PAH fluorescence.
  - **630 / 680 nm (Red / Near-IR):** Chlorophyll-a / algae baseline.
  - Comparing **Blue vs. Red** separates real oil (`High Blue + Low Red`) from Gulf algal blooms (`High Red`) and clean water (`Low Blue + Low Red`).

### B. Wildlife-Safe Propulsion: Twin Bidirectional Horizontal Ducted Thrusters
- **Zero Exposed Blades:** Two compact, sealed brushless thrusters sit inside straight **`0°` horizontal under-hull tunnels** with **flush 316-stainless fine-mesh grates on both ends**—preventing contact with dugongs, sea turtles, juvenile fish, and *Avicennia marina* roots.
- **No Extra Pumps, Valves, or Servos:** Controlled by **two standard bidirectional ESCs**, motor spin reverses in software in milliseconds—pushing water straight back for forward cruise, straight forward along the under-hull channel for reverse (with self-cleaning of the rear grate), or opposing directions for a **zero-radius `180°` tank-turn** inside a 40 cm footprint.
- **Zero Seabed Scour & Zero Oil Leaks:** Strictly horizontal (`0°` pitch) flow avoids blasting mud in 20 cm water, and sealed brushless motors use no oil-filled gearboxes or rotating O-ring seals.

### C. 270° Obstacle Avoidance & Dugong-Safe Acoustic Footprint
- **5× Above-Water Ultrasonics (`40 kHz` JSN-SR04T-2.0):** `3×` front bow sensors (`-30°`, `0°`, `+30°`) + `2×` Tesla-style mid-hull side sensors (`-90°` Port, `+90°` Starboard) ping sequentially (`45 ms` apart, `~0.23 s` full sweep). Because they fire strictly in air above the waterline, >99.9% of airborne `40 kHz` sound reflects off the water surface.
- **1× `30°` Forward-Tilted `200+ kHz` Keel Sonar:** Detects submerged mangrove roots (`0.5–1.2 m` ahead) and triggers low-tide retreat below `25–30 cm` depth—operating **5× above** the `~300 Hz – 40 kHz` dugong hearing range.
- **Hold & Verify + Deadman Recovery:** On an oil spike, the pod holds position for 30–60 s to confirm the reading before alerting. If thrusters run >5 s with zero IMU/GPS motion, the pod cuts power, executes a tank-turn/reverse escape, or transmits a `Stranded` GPS alert.

### D. IoT Core, UAE Spectrum Compliance & Telemetry
- **Compute & Radio:** **Heltec WiFi LoRa 32 V3** (`ESP32-S3FN8` + `SX1262` at `21–22 dBm`) operating on **868 MHz (`EU868: 863–870 MHz`)** in compliance with the UAE TDRA National Frequency Plan.
- **Navigation & Range:** Multi-constellation **u-blox NEO-M8N / BN-880 GPS** (`~1.5–2.5 m` accuracy under partial canopy) + external **868 MHz 3–5 dBi marine whip** (`5–15 km` line-of-sight over open creek water).
- **JSON Alert Payload:**
  ```json
  {
    "pod_id": "MARAWAH-01",
    "utc": "2026-12-13T09:42:10Z",
    "lat": 24.28145,
    "lon": 53.24912,
    "hdop": 1.3,
    "blue_445": 412,
    "red_680": 58,
    "oil_algae_ratio": 7.10,
    "status": "OIL_CONFIRMED",
    "confidence_pct": 94,
    "depth_cm": 34,
    "battery_pct": 88
  }
  ```

### E. Abu Dhabi Solar & Battery Budget
- **Solar Harvest:** A lightweight **10 W ETFE** deck panel (`~328 g`) in Abu Dhabi's `5.8` peak sun hours/day (with 25% thermal/flat-mount derating) harvests **`~43.5 Wh/day`**.
- **Tide-Synced Load:** `~21.6 Wh/day` (24/7 IoT + sensors at `~0.9 W`) + `~16 Wh/day` (~2 hours/day of tide-synced slow patrol loops at `~8 W`) = **`~37.6 Wh/day`**, leaving a **`+5.9 Wh/day` surplus** backed by a thermally stable **12.8 V 6 Ah LiFePO4** pack (`76.8 Wh`, ~2 days reserve).

---

## 5. Design Evolution (V1 → V2 → V3)

| Version | Architecture | Key Improvement |
| :--- | :--- | :--- |
| **V1** | Anchored smart micro-buoy mesh | Baseline local sensing concept; limited coverage and higher biofouling risk. |
| **V2** | 40 cm HDPE patrol pod + non-contact bow UV optics + vertical pump-jets + 10 W ETFE solar | Eliminates biofouling, covers creeks with 60–70% fewer nodes than static buoys, adds 868 MHz LoRa + 200+ kHz sonar. |
| **V3 (Final)** | Adds **Twin Bidirectional Horizontal Ducted Thrusters (Dual-Screened)**, **`±90°` mid-hull side ultrasonics (270° shield)**, and **`30°` forward-tilted keel sonar** | Eliminates external servos, reverse buckets, valves, and 3rd pumps while enabling straight reverse, `180°` tank-turns, and submerged-root warning. |

---

## 6. Hackathon PoC vs. V3 Field Pilot Budget

| Subsystem | Hackathon PoC (AED) | V3 Field Pilot (AED) |
| :--- | :---: | :---: |
| IoT Core & Antenna | 25 – 95 | 130 – 180 |
| GPS & IMU | 0 – 25 | 110 – 160 |
| Oil-vs-Algae Optics | 85 – 110 | 150 – 250 |
| Obstacle Avoidance (`5×` Ultrasonics) | 40 – 160 | 275 – 320 |
| Depth Sonar (`200+ kHz`) | 48 | 900 – 1,500 |
| Twin Bidirectional Thrusters + ESCs | 75 – 110 | 450 – 650 |
| Solar & LiFePO4 Power | 80 – 113 | 330 – 450 |
| Hull & IP68 Sealing | 35 | 400 – 700 |
| **Total Per Pod** | **AED 388 – 648** | **AED 2,745 – 4,210** |

---

## 7. Hackathon Build Roadmap (Dec 10 – Dec 15, 2026)

1. **Dec 10–11 — Hull & Thrusters:** Assemble the 40 cm closed-cell foam PoC hull (`< AED 650`), fit the dual-screened horizontal ducted thrusters and bidirectional ESCs, and bench-test forward, reverse, and `180°` tank-turns.
2. **Dec 11–12 — Sensor & LoRa Integration:** Wire the Heltec ESP32-S3, GPS, `5×` ultrasonic array, depth probe, and `365 nm / AS7341` optical hood; calibrate clean-water, algae, and oil thresholds.
3. **Dec 13 — Shallow-Water Tank Trials:** Validate obstacle avoidance, zero-radius tank-turns, low-tide retreat (`< 30 cm`), and live LoRa/dashboard oil alerts in ~20 cm water.
4. **Dec 14–15 — Documentation & Demo:** Finalize firmware, CAD/wiring diagrams, tank-test demo video, and pitch deck.

---

## 8. Suggested Repository Structure

```text
marawah-mangrove-oil-pod/
├── README.md
├── docs/
│   ├── pilot_3d_model.jpg
│   └── architecture_notes.md
├── firmware/
│   └── pod_controller/
├── hardware/
│   ├── bom_poc_vs_pilot.csv
│   └── wiring_diagram.md
└── dashboard/
    └── telemetry_viewer/
```
