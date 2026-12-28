# Rocket Engineering & Reliability Study Handbook

Conceptual engineering notes covering launch vehicle flight mechanics, propulsion & thermodynamics, structures & materials physics, and systems reliability. Organized by **domain** rather than by individual course so concepts from lectures, textbooks, `Icarus-S` (`/dynamics`, `/simulator`, `/lab`), and high-power rocketry (`rockets/`) consolidate in one place.

## Handbook Pillars

| File | Scope | Status |
|---|---|---|
| [flight-mechanics.md](./flight-mechanics.md) | Orbital mechanics, $\Delta v$, Tsiolkovsky, staging, structural/GNC coupling, launch sites | Active |
| `propulsion-thermal.md` | Rocket engine cycles, thermodynamics, nozzles, cooling, propellants | Planned |
| `structures-materials.md` | Buckling, fatigue, Miner's rule, fracture ($K_{Ic}$), alloys, cryo, COPVs, TPS | Planned |
| `reliability-systems.md` | Survival statistics, FTA/DFMEA, DemRel, diagnostics, failure forensics | Planned |
| `failure-physics-cards.md` | Concise 5-line physical failure-mode reference cards | Planned |

---

## Course & Source Progress

### ISAE-SUPAERO — *New Space: Access to Space – Basics*
- [x] **Module 1:** Introduction *(skipped — course overview only)*
- [x] **Module 2:** The Launchers → distilled into [flight-mechanics.md](./flight-mechanics.md)
- [ ] **Module 3:** Rocket Engines Basics
- [ ] **Module 4:** NewSpace for Space Access
- [ ] **End-of-Course Synthesis Review**

### Upcoming Curriculum
- [ ] **Icarus-S — *Rocket Dynamics (`/dynamics`)* — Part I (Ch 1–7):** `state`, `loop`, `frequency`, `turn` (frames, gimbal lock, quaternions), `vehicle` (CoP/CG, slosh, ascent, wind), `descent`, `propellant`
- [ ] U-Michigan — *Introduction to Thermodynamics: Transferring Energy from Here to There*
- [ ] UC Davis — *Materials Science: 10 Things Every Engineer Should Know*
- [ ] Georgia Tech — *Mechanics of Materials IV: Deflections, Buckling, Combined Loading & Failure Theories*
- [ ] Georgia Tech — *Machine Design Part I*
- [ ] **Icarus-S — *Rocket Dynamics (`/dynamics`)* — Part II (Ch 8–12):** `loads`, `fatigue`, `weibull`, `systems`, `diagnostics`
