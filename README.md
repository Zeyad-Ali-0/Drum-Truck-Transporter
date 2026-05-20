# 🏭 Drum Truck & Transporter

[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)](https://github.com/Zeyad-Ali-0/Drum-Truck-Transporter)
[![Tool](https://img.shields.io/badge/CAD-CATIA%20V5-blue?style=flat-square)](https://github.com/Zeyad-Ali-0/Drum-Truck-Transporter)
[![Module](https://img.shields.io/badge/Module-Introduction%20to%20Design%204FTC2026-orange?style=flat-square)](https://github.com/Zeyad-Ali-0/Drum-Truck-Transporter)

---

## 👥 Team

| Gana Ahmed | Shaza Adel | Mohamed Madhat | Jana Moustafa | Zeyad Alaa | Youssef Hussein |
|---|---|---|---|---|---|

---

## 📌 Overview

A compact, fully manual drum truck designed to **safely lift and transport 50 kg industrial drums** in tight workshop environments — without hydraulic or electrical systems. The design was taken from a brief through concept generation, selection, detailed mechanical design, and a full CATIA 3D model with engineering drawings.

---

## ⚙️ Mechanism

The truck operates via a **worm-gear and rack lifting system**:

```
[Hand Crank]
     │ rotational input
     ▼
[Worm Gear]  ──meshes──►  [Spur Gear]
                                │ converts rotation → linear motion
                                ▼
                           [Vertical Rack]
                                │ raises/lowers carriage
                                ▼
                      [Semi-Circular Lifting Cradle]
                                │ supports drum
                                ▼
                      [Chain Clamping System]  ← secures drum
```

**Key safety feature:** The worm gear is **self-locking** — the load cannot back-drive the mechanism, so the drum stays in position when the handle is released. No brakes needed.

---

## 📐 Design Specifications

| Parameter | Value |
|---|---|
| Rated Load | 50 kg |
| Base Length | 500 mm |
| Base Width | 300 mm |
| Column Height | 600 mm |
| Rack Effective Length | 450 mm |
| Wheel Diameter | 120 mm |
| Handle Length | 150 mm |
| Platform Width | 200 mm |

---

## 🔩 Key Components

| Component | Function |
|---|---|
| Base Frame (Aluminium) | Supports the full mechanism; distributes load |
| Four Castor Wheels | Allow smooth, manoeuvrable transport |
| Vertical Mast | Guides the lifting carriage along a fixed path |
| Worm Gear + Spur Gear | Convert handle rotation to controlled linear lift |
| Vertical Rack | Translates gear output to carriage movement |
| Semi-Circular Cradle | Cradles and supports drum during lift |
| Chain Clamping System | Secures drums of varying diameters |

---

## 🎨 Design Process

1. **Client Needs Analysis** — Defined requirements: 50 kg capacity, compact footprint, single-operator use
2. **Concept Generation** — Each team member produced hand-sketched concepts (lever, scissor lift, rack-and-pinion, worm gear variants)
3. **Concept Selection** — SID screening + Weighted Rating (W&R) matrix used to evaluate and select the best concept
4. **Embodiment Design** — Annotated layout diagram defining geometry, motion paths, and component interactions
5. **Detailed Design** — Full dimensional specification of all manufactured and purchased parts
6. **CATIA 3D Modelling** — Complete assembly modelled in CATIA V5 with interference checks
7. **2D Engineering Drawings** — Assembly drawing with BOM, item balloons, and individual part drawings with tolerances

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `CATIA files` | 3D part and assembly models |
| `2D Drawings` | Assembly drawing + individual part drawings with BOM |
| `Report.pdf` | Full design report with concept selection evidence |

---

## 🔮 Future Improvements

- Motorised lift variant for heavier loads
- Foot-pedal brake on wheels for secure stationary operation
- Adjustable mast height for variable drum sizes
- FEA stress analysis on critical structural members
