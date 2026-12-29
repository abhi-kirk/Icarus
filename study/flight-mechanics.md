# Flight Mechanics & Launch Vehicle Architecture

Quick-refresher reference for orbital access, Tsiolkovsky scaling, staging tradeoffs, structural/GNC coupling, and launch-site geometry. See [glossary.md](./glossary.md) for acronyms and [basics.md](./basics.md) for propellant families & foundational intuitions.

---

## 1. Orbital Velocity & $\Delta v$ Budget
*Sources: New Space M2*

$$v = \sqrt{g R} \approx 7.9\text{–}8.0\text{ km/s}$$
*where $v$ = circular orbital speed (m/s), $g \approx 9.8\text{ m/s}^2$ = local gravity, $R = R_E + h \approx 6{,}470\text{ km}$ = orbital radius.*

- **Velocity dominates altitude:** 100 km height costs $gh \approx 1\text{ MJ/kg}$, while LEO speed costs $\frac{1}{2}v^2 \approx 32\text{ MJ/kg}$ (>30× larger).
- **Real LEO $\Delta v \approx 9.3\text{–}10.0\text{ km/s}$:** Orbital speed (~7.8 km/s) + **~1.5–2.0 km/s** in gravity, aerodynamic drag, and steering losses.

---

## 2. Tsiolkovsky Rocket Equation & SSTO Limit
*Sources: New Space M2*

$$\Delta v = v_{eq}\ln\!\left(\frac{m_0}{m_1}\right) \quad \Longleftrightarrow \quad m_{pl} = m_0 e^{-\Delta v / v_{eq}} - m_d$$
*where $v_{eq} = I_{sp} g_0$ = effective exhaust velocity (m/s), $m_0 = m_{pl} + m_d + m_p$ = liftoff mass (GLOW), $m_1 = m_{pl} + m_d$ = burnout mass, $m_d$ = dry mass, $m_p$ = usable propellant mass.*

- **Holds for all reaction propulsion** (solid, liquid, hybrid, electric) purely by conservation of momentum; exact in vacuum, burn-averaged in atmosphere (see [basics.md](./basics.md#specific-impulse-isp--effective-exhaust-velocity-veq)).
- **Why SSTO fails chemically:** At $\Delta v = 10\text{ km/s}$ and $v_{eq} = 3\text{ km/s}$ ($I_{sp} \approx 306\text{ s}$), $m_0/m_1 = e^{10/3} \approx \mathbf{28}$ — leaving only **~3.6%** of liftoff mass for *tanks + engines + avionics + payload* combined.

---

## 3. Staging Architectures & Stage Mass Sensitivity
*Sources: New Space M2*

| Architecture | Mechanism | Primary Tradeoff | Examples |
|---|---|---|---|
| **Serial** | Stacks stages vertically; $\Delta v_{\text{tot}} = \sum \Delta v_i$ | Sheds dead tankage mid-flight; minimal separation events; pyramidal sizing (heavy lower, light high-$I_{sp}$ upper) | Falcon 9, Starship, Electron |
| **Serial-Parallel** | Adds side boosters; sums **thrust** at liftoff | High liftoff thrust without huge core engines; heavy side-load strut reinforcement, aero shock interference, complex multi-core recovery | Ariane 5/6, Falcon Heavy, SLS |

### Stage 1 vs. Stage 2 Asymmetry (Why Upper-Stage Reuse Is Hard)

| Metric (Falcon 9 ASDS ballpark) | Stage 1 (Booster) | Stage 2 (Upper Stage) |
|---|---|---|
| **$\Delta v$ share** | **Smaller** (~3.5 km/s incl. losses; MECO ~2.2 km/s) | **Larger** (~5.5–6.0 km/s to 7.8 km/s; vacuum nozzle) |
| **Payload lost per +1 kg dry mass** | **~0.10–0.15 kg** (~7:1 to 10:1 gentler) | **1.0 kg (exact 1:1)** — rides to orbit with payload |
| **Reentry regime** | ~2 km/s (mild heating; entry burn shields base) | ~7.8 km/s orbital plasma (heavy TPS + header tanks) |

- **Falcon 9 vs. Starship:** Booster reuse closes easily on Falcon 9; reusing its ~4 t Stage 2 would eat payload 1:1 to ~0. **Starship** closes full reuse via the **square-cube law** (propellant $\propto L^3$, heat-shield area $\propto L^2$) and avoids parallel boosters by clustering 33 high-thrust Raptors under one 9 m core.

<details>
<summary>Derivation: Exact 1:1 vs. ~1:8 stage dry-mass sensitivity</summary>

Differentiating $\Delta v_{\text{total}} = \Delta v_1 + \Delta v_2$ at fixed propellants $m_{p1}, m_{p2}$:
$$\frac{\partial \Delta v_{\text{total}}}{\partial m_{d1}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right), \qquad \frac{\partial \Delta v_{\text{total}}}{\partial m_{pl}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right) - \frac{v_{eq,2}}{m_{1,2}}\!\left(1 - \frac{1}{R_2}\right)$$
where $m_{1,1}$ = Stage 1 burnout mass (booster dry + *fueled* Stage 2 + payload), $m_{1,2}$ = Stage 2 burnout mass (Stage 2 dry + payload), and $R_i = m_{0,i}/m_{1,i} = e^{\Delta v_i / v_{eq,i}}$.

- Because Stage 2 dry mass $m_{d2}$ enters $m_{1,2} = m_{d2} + m_{pl}$ identically to $m_{pl}$, $\partial \Delta v / \partial m_{d2} = \partial \Delta v / \partial m_{pl}$ (**exact 1:1**).
- On Falcon 9, $m_{1,1} \approx 140\text{ t} \gg m_{1,2} \approx 22\text{ t}$ (plus $v_{eq,2} > v_{eq,1}$ and $R_2 > R_1$), making payload sensitivity ~8–10× steeper than Stage 1 dry-mass sensitivity.

</details>

---

## 4. Launcher Sizing, Tradeoffs & Structural/GNC Coupling
*Sources: New Space M2*

### Reference Launcher Spectrum
On a common LEO yardstick, expendable chemical launchers yield **~2–4.5% of GLOW**; GTO cuts payload roughly in half, and reuse trades payload fraction for hardware recovery.

| Class | Vehicle | Reference Mission | GLOW | Payload Fraction |
|---|---|---|---|---|
| Micro | Electron | 225–300 kg to LEO | 12.5–13 t | ~1.8–2.3% |
| Small | Vega | 1.5 t to 700 km SSO | 138 t | ~1.1% |
| Medium | Soyuz | 3.5 t to GTO (~7–8 t LEO) | 307 t | ~1.1% GTO (~2.5% LEO) |
| Medium–Heavy | Falcon 9 (Block 5) | ~17.5 t LEO (ASDS) / 22.8 t exp. | 549 t | ~3.2% reuse / ~4.2% exp. |
| Heavy | Ariane 5 | 10 t to GTO (~20–21 t LEO) | 780 t | ~1.3% GTO (~2.6% LEO) |
| Super-Heavy | Falcon Heavy (exp.) | 63.8 t LEO (~26.7 t GTO) | 1,420 t | ~4.5% LEO (~1.9% GTO) |
| Super-Heavy (Full Reuse) | Starship (Block 2/3) | ~100–150 t LEO (full reuse) | ~5,000 t | ~2.0–3.0% (full reuse) |

### Small vs. Big Launchers

| Dimension | Small Launchers | Big Launchers |
|---|---|---|
| **Cost metric** | Cost *per launch* (dedicated orbit) | Cost *per kg* (bulk / rideshare) |
| **Propulsion** | Can use simpler/lower-$I_{sp}$ cycles (e.g., Electron electric-pump Rutherford — avoids turbopump failure modes) | Requires high $I_{sp}$ & high-pressure turbopumps |
| **Structural bending** | **High** frequency (~10–30+ Hz; stiff) | **Low** frequency (~1–3 Hz; flexible) |
| **Human flight** | Not feasible | Medium-class minimum + abort/escape mass ("a launcher on top of a launcher") |

### Structural Bending, GNC & Slosh Coupling
$$\omega_1 \propto \frac{1}{L^2}\sqrt{\frac{EI}{\rho A}}$$
*where $\omega_1$ = first bending natural frequency (rad/s), $L$ = vehicle length (m), $E$ = Young's modulus (Pa), $I$ = area moment of inertia ($\text{m}^4$; $EI$ = bending rigidity), $\rho$ = density ($\text{kg/m}^3$), $A$ = cross-sectional area ($\text{m}^2$; $\rho A$ = mass/length).*

- Scaling $L$ up drops $\omega_1$ quadratically into **~1–3 Hz** — overlapping **rigid-body attitude control** (~0.3–1 Hz) and **propellant slosh** (~0.3–1 Hz).
- **Mitigation:** Strategic IMU placement, notch filters (cost phase margin), internal **slosh baffles**, and **POGO accumulators** (see [basics.md](./basics.md#3-key-hardware-concepts)).

---

## 5. Subcooled Propellants: Mass-Ratio vs. Reliability
*Sources: New Space M2*

- **Three Falcon mass-ratio levers:** composites, **subcooled propellants** (LOX ~90 K → ~66 K, +8–10% density; RP-1 → ~207 K, +2.5–4%), and trajectory optimization + GNC landing.
- **Performance wins:** Packs more $m_p$ into fixed tank diameter (3.7 m highway limit) at nearly fixed $m_d$, plus higher LOX turbopump **cavitation margin (NPSH)**.
- **Reliability costs:** Tight **~35-min load-and-go** window (ambient warming/expansion), deeper cryogenic CTE/seal stress, and **solid oxygen (SOX) freezing risk** (66 K is only ~12 K above LOX's 54.4 K freezing point).

<details>
<summary>Forensic case: AMOS-6 (2016-E01) subcooled LOX + COPV failure</summary>

During fast pad helium loading inside Falcon 9 Stage 2's subcooled LOX tank, cold expanding helium chilled LOX below 54.4 K inside tiny buckles between a submerged helium COPV's aluminum liner and carbon-fiber overwrap. Friction / snapping carbon fibers ignited the trapped solid oxygen, destroying the vehicle on the pad. Led to COPV 2.0 redesign and slower helium-loading profiles (dossier in `/lab/failures` `2016-E01`).

</details>

---

## 6. Launch Site Geometry & Orbital Plane Changes
*Sources: New Space M2*

- **Ideal site:** Near-equatorial with open ocean to the **East** (prograde/GTO safety) and **North / North-Northwest** (polar/SSO safety) — e.g., Kourou (5.2°N).
- **Earth's eastward boost:** $v_{\text{rot}} = 465\cos(\phi)\text{ m/s}$ (where $\phi$ = latitude: 465 m/s Equator vs. 408 m/s Cape Canaveral — only **~57 m/s** difference).
- **Plane-change penalty (the dominant equatorial advantage):** Minimum direct inclination $= \phi$. Rotating velocity vector $\vec{v}$ by $\Delta i$ without aerodynamic lift costs:
  $$\Delta v_{\text{plane}} = 2v \sin\!\left(\frac{\Delta i}{2}\right)$$
  *where $v$ = current orbital speed (m/s) and $\Delta i$ = inclination change.*
  - At LEO ($v = 7.8\text{ km/s}$), a $28.5^\circ$ plane change costs **~3,840 m/s** (~67× larger than the 57 m/s rotation difference!), even though scalar speed is unchanged (momentum is a vector).
  - **GTO trick:** Because $\Delta v_{\text{plane}} \propto v$, GEO missions remove inclination at **GTO apogee** ($v \approx 1.6\text{ km/s}$), not LEO.
- **Sun-Synchronous Orbit (SSO):** Launches slightly **retrograde** (~98°, North-Northwest) so Earth's equatorial bulge ($J_2$ oblateness) precesses the orbital plane at $360^\circ / 365.25\text{ d} \approx 0.986^\circ/\text{day}$ to track the Sun year-round.

---

## Icarus-S Links
- **`/lab` Flight Records:** Falcon 9 RTLS vs. ASDS (`B1067`) & Multi-Vehicle ascent overlay (MECO velocity / Stage 1 vs. Stage 2 $\Delta v$ split).
- **`/dynamics` Ch 5 (`vehicle`) & Ch 7 (`propellant`):** CG/CoP margins, draining tanks, and slosh coupling.
- **`/lab/failures` (`2016-E01`):** AMOS-6 subcooled LOX + COPV forensic dossier.
