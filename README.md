# TRIAC-Based AC Motor Speed Control PCB

![Domain](https://img.shields.io/badge/domain-Power%20Electronics%20%26%20PCB-orange)
![Tools](https://img.shields.io/badge/tools-Altium%20%7C%20KiCad%20%7C%20EasyEDA-blue)

A compact PCB-based AC motor speed controller using **TRIAC phase-angle control** — covering schematic capture, PCB layout, fabrication preparation, through-hole soldering, and functional testing.

> **⚠️ Mains Safety Warning:** AC mains circuits carry lethal voltage. Proper electrical isolation, fuses, creepage/clearance spacing, thermal management, and a touch-safe enclosure are mandatory for any build or test.

---

## Circuit Blocks

```mermaid
flowchart LR
    AC["AC Mains Input"] --> FUSE["Fuse & Protection"]
    FUSE --> ZC["Zero-Crossing Detection"]
    ZC --> CTRL["Control / Firing-Delay Circuit"]
    CTRL --> GATE["Gate Trigger / Optotriac Isolation"]
    GATE --> TRIAC["TRIAC Power Stage + Snubber"]
    FUSE --> TRIAC
    TRIAC --> MTR["AC Motor Load"]
```

## Working Principle *(Reference)*

By triggering the TRIAC after a firing delay angle `α` (in radians) from each AC zero crossing, the effective RMS voltage delivered to the load changes.

For an **ideal resistive load**:

```text
V_rms = V_s * sqrt( 1 - alpha/pi + sin(2*alpha)/(2*pi) )
```

*(Note: inductive motor loads exhibit different current waveforms and commutation behavior, so snubber networks and dv/dt limits must be considered.)*

## Work Completed

- Schematic development
- PCB layout and component placement
- PCB preparation and fabrication files
- Through-hole component soldering
- Functional testing

**Tools Used:** Altium Designer, KiCad, EasyEDA.

## Repository Structure

```text
triac-ac-motor-speed-control-pcb/
├── hardware/
│   ├── schematic/  # KiCad / Altium / EasyEDA schematics & PDF export
│   └── pcb/        # PCB layout files & 3D renders
├── gerbers/        # Fabrication-ready Gerber & drill files
├── bom/            # Bill of materials
├── docs/           # Interview prep & test notes
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Exact TRIAC part number and ratings
- [ ] Optotriac / gate-triggering circuit schematic
- [ ] Input AC voltage/frequency and target motor rating
- [ ] Snubber R-C values and thermal calculation / heatsink notes
- [ ] PCB photos and oscilloscope firing-angle test waveforms

## License

Released under the [MIT License](LICENSE).
