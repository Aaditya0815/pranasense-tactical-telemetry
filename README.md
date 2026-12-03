# PranaSense — High-Altitude Tactical Telemetry & Readiness System

**Live Interactive Simulation Suite:** [aaditya0815.github.io/pranasense-tactical-telemetry](https://aaditya0815.github.io/pranasense-tactical-telemetry/)

PranaSense is a two-node wearable telemetry architecture designed for personnel operating above **3,500 m** (e.g., Ladakh / Siachen deployments) to detect two silent, life-threatening conditions before clinical onset — operating passively and without cellular/internet connectivity:

1. **Early HAPE Detection (Node B — Thoracic Bioimpedance Patch):** Tracks a **10–20% drop in thoracic bioimpedance** that precedes symptomatic High-Altitude Pulmonary Edema by **12–24 hours**, well before pulse oximetry (`SpO2`) flags a medical emergency.
2. **Subclinical Hypoxia & Cognitive Readiness (Node A — Picatinny Foregrip):** Measures passive **Simple Reaction Time (SRT)** via periodic 80 ms haptic pulses and grip-force response, alerting on personal baseline drift (`+50 ms` warning, `+100 ms` critical) without pulling the operator onto a tablet test.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Soldier["Field Wearable Nodes (Passive, Low-Power)"]
        NodeA["Node A: Cognitive Grip<br/>Picatinny Foregrip<br/>80ms Haptic + Force Sensor (SRT)"]
        NodeB["Node B: HAPE Patch<br/>Thoracic Bioimpedance<br/>12–24h Pre-Symptom Fluid Drift"]
    end

    subgraph Link["Local Tactical Telemetry"]
        Radio["Low-Power Short-Range RF / LoRa<br/>(Radio-Silence Buffering + Burst Sync)"]
    end

    subgraph Command["Squad / Medical Officer Console"]
        Dash["Tactical Readiness Dashboard<br/>Personal Baseline Drift & Triage Alerts"]
    end

    NodeA --> Radio
    NodeB --> Radio
    Radio --> Dash
```

---

## Interactive Simulators (Phase 1 — Live)

Open locally or via GitHub Pages:

| Module | File | What It Demonstrates |
| :--- | :--- | :--- |
| **Suite Launcher** | [`index.html`](index.html) | Landing hub linking all three interactive prototypes |
| **Tactical Readiness Dashboard** | [`sim/dashboard.html`](sim/dashboard.html) | Multi-soldier telemetry console, bioimpedance & SRT drift, critical alert escalation |
| **Node A — Cognitive Grip (3D)** | [`sim/cognitive_grip_3d.html`](sim/cognitive_grip_3d.html) | Interactive 3D hardware concept of the Picatinny-mount SRT foregrip |
| **Node B — HAPE Patch (3D)** | [`sim/hape_patch_3d.html`](sim/hape_patch_3d.html) | Interactive 3D hardware concept of the conformal thoracic bioimpedance patch |

---

## Build Roadmap

- [x] **Phase 1 — System Architecture, Clinical Thresholds & Interactive Web Simulators** (`docs/system_architecture.md`, `sim/`)
- [ ] **Phase 2 — Bench Hardware Prototype & Embedded Firmware** (`firmware/`, `hardware/`): ESP32 / nRF52 SRT haptic-force bench rig + AFE bioimpedance acquisition
- [ ] **Phase 3 — Local Telemetry Transport & Field-Enclosure CAD**

---

## Repository Structure

```text
pranasense-tactical-telemetry/
├── index.html                   # GitHub Pages landing switcher
├── sim/
│   ├── dashboard.html           # Tactical Readiness Command Interface
│   ├── cognitive_grip_3d.html   # Interactive 3D Cognitive Foregrip concept
│   └── hape_patch_3d.html       # Interactive 3D Thoracic HAPE Patch concept
├── docs/
│   └── system_architecture.md   # Full clinical rationale, sensor physics & design reference
├── firmware/                    # Upcoming embedded firmware (Phase 2)
└── hardware/                    # Upcoming schematics, PCB & enclosure CAD (Phase 2)
```

---

## License

Released under the [MIT License](LICENSE).
