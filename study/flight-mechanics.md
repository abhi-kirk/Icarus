# Flight Mechanics & Launch Vehicle Architecture

Core principles of orbital access, the rocket equation, staging tradeoffs, structural/control coupling, and launch-site geometry.

---

## 1. Orbital Velocity & the $\Delta v$ Budget
*Sources: New Space M2*

- **Orbit is a horizontal speed problem, not an altitude problem.** Circular free-fall balances gravity against centripetal acceleration:
  $$g = \frac{v^2}{R} \quad \Longrightarrow \quad v = \sqrt{g R} \approx 7.9\text{–}8.0\text{ km/s}$$
  where $g \approx 9.8\text{ m/s}^2$ is local gravitational acceleration, $R = R_E + h \approx 6{,}470\text{ km}$ is orbital radius from Earth's center (at $h \approx 100\text{ km}$), and $v$ is circular orbital speed.
- Reaching 100 km altitude requires only $gh \approx 1\text{ MJ/kg}$ of gravitational potential energy, whereas reaching circular Low Earth Orbit (LEO) speed requires $\frac{1}{2}v^2 \approx 32\text{ MJ/kg}$ of kinetic energy — over **30× more energy**.
- **Real LEO $\Delta v$ budget:** Including gravity losses (fighting weight during vertical climb), aerodynamic drag losses, and steering/pitch-over losses, reaching LEO requires **$\Delta v \approx 9.3\text{–}10.0\text{ km/s}$** (roughly 1.5–2.0 km/s of "losses" above orbital velocity).

---

## 2. Tsiolkovsky Rocket Equation & Why SSTO Fails
*Sources: New Space M2*

- A rocket generates thrust in vacuum purely by conservation of momentum (reaction principle):
  $$T = \dot{m}\, v_{eq}, \qquad v_{eq} = I_{sp}\, g_0$$
  where $T$ is thrust (N), $\dot{m}$ is propellant mass flow rate (kg/s), $v_{eq}$ is effective exhaust velocity (m/s), $I_{sp}$ is specific impulse (s), and $g_0 = 9.80665\text{ m/s}^2$ is standard gravity.
- Integrating $m(t)\frac{dv}{dt} = -\frac{dm}{dt} v_{eq}$ gives the **Tsiolkovsky rocket equation**:
  $$\Delta v = v_{eq} \ln\!\left(\frac{m_0}{m_1}\right) \quad \Longleftrightarrow \quad m_1 = m_0 e^{-\Delta v / v_{eq}}$$
  Solving explicitly for payload mass $m_{pl}$:
  $$m_{pl} = m_0 e^{-\Delta v / v_{eq}} - m_d$$
  where:
  - $m_0 = m_{pl} + m_d + m_p$ = initial liftoff mass, commonly called **GLOW** (Gross Lift-Off Weight, usually quoted in metric tons as mass),
  - $m_1 = m_{pl} + m_d$ = burnout mass at engine cut-off,
  - $m_d$ = vehicle dry mass (tanks, engines, avionics, interstages),
  - $m_p$ = usable propellant mass.
- **Why Single-Stage-to-Orbit (SSTO) fails with chemical rockets:** For $\Delta v = 10\text{ km/s}$ and typical liquid-propellant $v_{eq} \approx 3\text{ km/s}$ ($I_{sp} \approx 306\text{ s}$), the required mass ratio is:
  $$\frac{m_0}{m_1} = e^{10/3} \approx 28$$
  Only $1/28 \approx 3.6\%$ of liftoff mass remains for *dry structure + engines + payload combined*, leaving effectively zero margin for payload.

---

## 3. Staging Architectures & Stage Mass Sensitivity
*Sources: New Space M2*

### Serial vs. Serial-Parallel Staging
- **Serial staging** stacks stages vertically so total velocity change sums: $\Delta v_{\text{total}} = \Delta v_1 + \Delta v_2 + \dots$. Jettisoning empty lower-stage tankage mid-ascent stops the rocket from accelerating dead structural mass all the way to orbit.
- Because Stage 1 must accelerate the *fully fueled* Stage 2 as its "payload," launch vehicles naturally adopt a **pyramidal** hierarchy: high-thrust, rugged, massive lower stages supporting light, high-$I_{sp}$ (vacuum-optimized) upper stages.
- **Serial-parallel staging** (e.g., Ariane 5, Falcon Heavy) adds side boosters in parallel to sum **thrust** at liftoff (cutting gravity loss) and jettisons the boosters early to shed structural dead weight.

### Asymmetric Dry-Mass Penalty: Stage 1 vs. Stage 2 (Why Upper-Stage Reuse Is Hard)
- **Important nuance on $\Delta v$ split:** On most orbital rockets — especially reusable ones — **Stage 2 actually supplies *more* $\Delta v$ than Stage 1.** For example, on a Falcon 9 Autonomous Spaceport Drone Ship (ASDS) mission, Stage 1 reaches Main Engine Cut-Off (MECO) around ~2.2 km/s (~3.5 km/s $\Delta v$ including losses), while Stage 2 accelerates from ~2.2 km/s to ~7.8 km/s (~5.5–6 km/s $\Delta v$) using a high-efficiency vacuum nozzle.
- **Mass-exchange sensitivity for +1 kg of added dry mass (fixed propellants):**
  - **Stage 2 (+1 kg dry mass $\Rightarrow$ −1.0 kg payload, 1:1):** Stage 2 rides all the way to orbital velocity alongside the payload. In $m_{pl} + m_{d2} = m_{0,2} e^{-\Delta v_2 / v_{eq,2}}$, 1 kg of Stage 2 dry mass (or reserved landing propellant carried to orbit) is physically indistinguishable from 1 kg of payload.
  - **Stage 1 (+1 kg dry mass $\Rightarrow$ −0.10 to −0.15 kg payload, ~7:1 to 10:1 gentler):** Stage 1 accelerates that mass only to MECO and drops it before Stage 2 ignites. Differentiating $\Delta v_{\text{total}} = \Delta v_1 + \Delta v_2$ with fixed propellants:
    $$\frac{\partial \Delta v_{\text{total}}}{\partial m_{d1}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right), \qquad \frac{\partial \Delta v_{\text{total}}}{\partial m_{pl}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right) - \frac{v_{eq,2}}{m_{1,2}}\!\left(1 - \frac{1}{R_2}\right)$$
    where $m_{1,1}$ is Stage 1 burnout mass (booster dry + *fully fueled* Stage 2 + payload), $m_{1,2}$ is Stage 2 burnout mass (Stage 2 dry + payload), and $R_i = m_{0,i}/m_{1,i} = e^{\Delta v_i / v_{eq,i}}$ is each stage's mass ratio. Because $m_{1,1} \gg m_{1,2}$ (e.g., ~140 t vs. ~22 t on Falcon 9) and Stage 2 has higher $v_{eq}$ and $R_2$, payload sensitivity is ~8–10× larger than Stage 1 dry-mass sensitivity.
- **Architectural consequence (Falcon 9 vs. Starship):**
  - **Falcon 9** reuses Stage 1 economically because booster landing hardware (legs, grid fins, thermal protection) pays only a ~10–15% payload tax and re-enters from ~2 km/s. Reusing Falcon 9's tiny ~4 t Stage 2 would require heavy 7.8 km/s orbital Thermal Protection System (TPS), aerodynamic surfaces, and landing fuel — all deducted **1:1** from payload, driving payload near zero.
  - **Starship** closes full reuse via the **square-cube law**: propellant volume scales as $L^3$ while heat-shield area scales as $L^2$, shrinking upper-stage reuse hardware as a fraction of $m_{1,2}$ at super-heavy scale.

---

## 4. Launcher Sizing, Tradeoffs & Structural/GNC Coupling
*Sources: New Space M2*

### Reference Launcher Spectrum
Payload fractions across chemical orbital rockets cluster tightly around **~1–4.5% of GLOW**:

| Class | Vehicle | Reference Mission | GLOW | Approx. Payload Fraction |
|---|---|---|---|---|
| Micro | Electron | 225 kg to LEO | 12.5 t | ~1.8% |
| Small | Vega | 1.5 t to 700 km | 138 t | ~1.1% |
| Medium | Soyuz | 3.5 t to GTO | 307 t | ~1.1% |
| Heavy | Ariane 5 | 10 t to GTO | 780 t | ~1.3% |
| Super-Heavy | Falcon Heavy (expendable) | 63.8 t to LEO (~26.7 t GTO) | 1,420 t | ~4.5% (LEO) |

*(GTO = Geostationary Transfer Orbit.)*

### Small vs. Big Launcher Tradeoffs
- **Economics:** Small launchers optimize **cost per launch** (dedicated orbit insertion); big launchers optimize **cost per kg** (bulk/rideshare). *(Legacy literature assumed big launchers have lower launch cadence; high-cadence booster reuse has inverted this.)*
- **Propulsion complexity vs. reliability:** Less energetic micro-launcher missions can tolerate lower $I_{sp}$ in exchange for much simpler, more robust hardware — e.g., Electron's battery-driven **electric-pump** cycle (Rutherford) eliminates high-energy thermal turbopumps and their off-nominal explosion failure modes.
- **Human spaceflight:** Requires at least medium-class lift plus dedicated abort/escape mass ("a second launcher on top of the launcher," e.g., Launch Escape System), shifting the optimization away from minimum cost toward redundant survival.

### Structural Natural Frequency, GNC Bandwidth & Slosh Coupling
- A tall launch vehicle behaves like a slender free-free elastic beam whose fundamental bending frequency scales as:
  $$\omega_1 \propto \frac{1}{L^2}\sqrt{\frac{EI}{\rho A}}$$
  where:
  - $\omega_1$ = first structural bending natural frequency (rad/s),
  - $L$ = vehicle length (m),
  - $E$ = Young's modulus / material stiffness (Pa),
  - $I$ = cross-sectional area moment of inertia ($\text{m}^4$; together $EI$ is **bending rigidity**),
  - $\rho$ = structural material density ($\text{kg/m}^3$),
  - $A$ = structural cross-sectional area ($\text{m}^2$; together $\rho A$ is mass per unit length).
- **Control-loop collision on big rockets:** Because $\omega_1$ drops as $1/L^2$, heavy launchers have low structural bending modes (**~1–3 Hz**) instead of stiff small-rocket modes (10–30+ Hz). At ~1–3 Hz, elastic bending sits dangerously close to:
  1. **Rigid-body attitude control bandwidth** (~0.3–1 Hz, needed for aerodynamic stability near Max-$q$, maximum dynamic pressure), and
  2. **Liquid propellant slosh modes** (~0.3–1 Hz).
- If the Inertial Measurement Unit (IMU) picks up local bending rotation and feeds it back at the wrong phase, the Guidance, Navigation & Control (GNC) loop can **destabilize the structural mode**. Mitigation requires strategic IMU placement, **notch filters** (which cost phase margin), and physical **slosh baffles** inside propellant tanks.
- *Longitudinal cousin:* **POGO oscillation**, where axial structural vibration (~5–20 Hz) couples with propellant feedline pressure and engine thrust oscillations.

---

## 5. Subcooled (Densified) Propellants: Performance vs. Reliability
*Sources: New Space M2*

- **Three major NewSpace mass-ratio levers highlighted on Falcon:** lightweight composites, **subcooled/densified propellants**, and trajectory optimization + GNC-enabled propulsive landing.
- **Performance gain:** Chilling Liquid Oxygen (LOX) below its normal boiling point (~90 K → ~66 K) and RP-1 kerosene (~293 K → ~207 K) raises density (~8–10% for LOX, ~2.5–4% for RP-1). For a fixed tank volume (e.g., Falcon 9's highway-transportable 3.7 m diameter), more propellant mass $m_p$ fits inside essentially the same dry mass $m_d$, directly increasing $m_0/m_1$ and payload.
  - *Propulsion bonus:* Subcooled LOX sits far below its vapor pressure, increasing **cavitation margin** (Net Positive Suction Head, NPSH) at the LOX turbopump inducer.
- **Pad & hardware reliability risks:**
  - **Ambient warming & tight launch windows:** 66 K LOX warms and expands continuously on a warm pad, forcing vent-valve management and **"load-and-go"** fueling late in the countdown (with narrow hold windows before density drops below mission requirements — a major safety review topic for crewed launches).
  - **Solid Oxygen (SOX) formation & COPV buckling (`AMOS-6`, `2016-E01`):** At 66 K, LOX is only **~12 K above freezing (54.4 K)**. During fast helium loading inside the Stage 2 LOX tank, cold helium cooled LOX below 54 K, freezing solid oxygen inside tiny buckles between the aluminum liner and carbon overwrap of a submerged helium Composite Overwrapped Pressure Vessel (COPV); fiber/friction ignition destroyed the vehicle on the pad.
  - **Cryogenic thermal stress:** Deeper $\Delta T$ increases Coefficient of Thermal Expansion (CTE) mismatch stress across dissimilar joints, seal contraction/leakage risk, and cryogenic fracture-toughness demands.

---

## 6. Launch Site Geometry & Orbital Plane Changes
*Sources: New Space M2*

- **Ideal launch site:** Near the Equator with open ocean (or uninhabited range) to the **East** and **North / North-Northwest** (e.g., Kourou, French Guiana at 5.2°N).
- **Two reasons equatorial latitude matters (and which one dominates):**
  1. **Earth's eastward rotation boost:**
     $$v_{\text{rot}} = 465\cos(\phi)\text{ m/s}$$
     where $\phi$ is launch-site latitude (465 m/s at the Equator, ~408 m/s at Cape Canaveral 28.5°N, 0 at the poles). Difference between Equator and Cape Canaveral is only **~57 m/s**.
  2. **Orbital plane-change penalty (the real killer):** Launching directly into an orbit yields a minimum inclination equal to site latitude ($\phi$). Rotating an orbital plane by angle $\Delta i$ to reach equatorial Geostationary Orbit (GEO, $i = 0^\circ$) requires rotating the velocity *vector* without aerodynamic lift:
     $$\Delta v_{\text{plane}} = 2v \sin\!\left(\frac{\Delta i}{2}\right)$$
     where $v$ is current orbital speed (m/s) and $\Delta i$ is inclination change (rad or deg).
     - At LEO ($v = 7.8\text{ km/s}$), a $28.5^\circ$ plane change costs **$2(7.8)\sin(14.25^\circ) \approx 3{,}840\text{ m/s}$** — **~67× larger** than the 57 m/s Earth-rotation difference, even though scalar speed and kinetic energy are unchanged (momentum is a vector; tilting the orbital angular momentum vector $\vec{L} = \vec{r}\times m\vec{v}$ requires burning propellant perpendicular to the orbit).
     - **Operational trick:** Because $\Delta v_{\text{plane}} \propto v$, GEO missions climb to high **GTO apogee** (35,786 km, where $v \approx 1.6\text{ km/s}$) and combine inclination removal with circularization where speed is lowest.
- **Downrange safety & Sun-Synchronous Orbits (SSO):**
  - Open ocean to the **East** covers prograde/GTO launches (spent stages + abort debris).
  - Open ocean to the **North / North-Northwest** covers polar and **Sun-Synchronous (heliosynchronous)** Earth-observation orbits. SSO uses a slightly **retrograde** inclination (~98°, launching slightly west of north) so Earth's equatorial bulge ($J_2$ oblateness perturbation) precesses the orbital plane at $360^\circ / 365.25\text{ days} \approx 0.986^\circ/\text{day}$, keeping constant solar lighting angle year-round.

---

## Icarus-S Connections
- **`/lab` Flight Records:** Compare MECO velocity and altitude across Falcon 9 RTLS vs. ASDS missions (`B1067`) and the Multi-Vehicle orbital ascent overlay (Falcon 9 vs. Starship vs. New Glenn vs. Electron) to see the Stage 1 vs. Stage 2 $\Delta v$ split empirically.
- **`/dynamics` Ch 5 (`vehicle`) & Ch 7 (`propellant`):** Inspect CG/CoP stability margins, draining tanks, and propellant slosh coupling.
- **`/lab/failures` (`2016-E01` AMOS-6):** Primary-source forensic dossier on subcooled LOX + submerged COPV solid-oxygen ignition.
