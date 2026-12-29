# Flight Mechanics & Launch Vehicle Architecture

High-signal refresher on non-obvious physics, governing equations, and engineering tradeoffs. Acronyms: [glossary.md](./glossary.md) · Foundations & hardware terms: [basics.md](./basics.md).

---

## 1. Orbital Velocity & Tsiolkovsky Limit
*Sources: New Space M2*

- **Orbit speed vs. height:** $v = \sqrt{gR} \approx 7.9\text{ km/s}$ ($g$ local gravity, $R = R_E + h$). Kinetic energy ($\frac{1}{2}v^2 \approx 32\text{ MJ/kg}$) dwarfs 100 km potential energy ($gh \approx 1\text{ MJ/kg}$) by >30×.
- **LEO $\Delta v$ budget:** **~9.3–10.0 km/s** (~7.8 km/s orbital speed + ~1.5–2.0 km/s gravity, drag, and steering losses).
- **Tsiolkovsky:**
  $$\Delta v = v_{eq}\ln\!\left(\frac{m_0}{m_1}\right) \;\Longleftrightarrow\; m_{pl} = m_0 e^{-\Delta v/v_{eq}} - m_d$$
  *($v_{eq} = I_{sp} g_0$ effective exhaust speed; $m_0 = m_{pl}+m_d+m_p$ GLOW; $m_1 = m_{pl}+m_d$ burnout mass).*
- **Why chemical SSTO fails:** For $\Delta v = 10\text{ km/s}$ and $v_{eq} = 3\text{ km/s}$ ($I_{sp} \approx 306\text{ s}$), $m_0/m_1 = e^{10/3} \approx \mathbf{28}$, leaving only **~3.6%** of liftoff mass for *structure + engines + payload* combined.
- **Rule-of-thumb payload fractions:** ~2–4.5% of GLOW to LEO (expendable); GTO cuts payload roughly in half; full reuse trades payload fraction down to ~2–3%.

---

## 2. Staging & Upper-Stage Reuse Asymmetry
*Sources: New Space M2*

- **Stage 2 supplies *more* $\Delta v$ than Stage 1** (counter-intuitive): e.g., Falcon 9 ASDS Stage 1 delivers ~3.5 km/s (MECO ~2.2 km/s), while vacuum Stage 2 delivers ~5.5–6.0 km/s.
- **Dry-mass penalty is sharply lopsided:**
  - **+1 kg on Stage 2 $\Rightarrow$ −1.0 kg payload (exact 1:1):** rides all the way to orbit with the payload.
  - **+1 kg on Stage 1 $\Rightarrow$ −0.10 to −0.15 kg payload (~7–10× gentler):** dropped at MECO, and Stage 1 burnout mass $m_{1,1}$ (includes fueled Stage 2) $\gg m_{1,2}$.
- **Architectural consequences:**
  - **Why Starship has to be huge for full reuse:** Square-cube law (propellant $\propto L^3$, heat-shield area $\propto L^2$) shrinks Stage 2's 1:1 reuse tax (7.8 km/s TPS, flaps, header tanks) as a fraction of $m_{1,2}$.
  - **Why Starship skips parallel boosters:** High-thrust Methalox clustering (33 Raptors) avoids side-booster strut bending/shear reinforcement on the core tank, Max-$q$ aero shock interference, and multi-core recovery.

<details>
<summary>Derivation: Exact 1:1 vs. ~1:8 dry-mass sensitivity</summary>

Differentiating $\Delta v_{\text{total}} = \Delta v_1 + \Delta v_2$ at fixed propellants $m_{p1}, m_{p2}$:
$$\frac{\partial \Delta v_{\text{total}}}{\partial m_{d1}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right), \qquad \frac{\partial \Delta v_{\text{total}}}{\partial m_{pl}} = -\frac{v_{eq,1}}{m_{1,1}}\!\left(1 - \frac{1}{R_1}\right) - \frac{v_{eq,2}}{m_{1,2}}\!\left(1 - \frac{1}{R_2}\right)$$
where $m_{1,1}$ = Stage 1 burnout mass (booster dry + fueled Stage 2 + payload), $m_{1,2}$ = Stage 2 burnout mass ($m_{d2} + m_{pl}$), and $R_i = e^{\Delta v_i/v_{eq,i}}$. Because $m_{d2}$ enters $m_{1,2}$ identically to $m_{pl}$, Stage 2 is 1:1; because $m_{1,1} \gg m_{1,2}$ (~140 t vs. ~22 t on F9) and $v_{eq,2} > v_{eq,1}$, Stage 1 is ~8–10× gentler.

</details>

---

## 3. Structural Bending, GNC & Slosh Coupling
*Sources: New Space M2*

$$\omega_1 \propto \frac{1}{L^2}\sqrt{\frac{EI}{\rho A}}$$
*($\omega_1$ 1st bending frequency; $L$ length; $E$ Young's modulus; $I$ area moment of inertia, $EI$ bending rigidity; $\rho A$ mass/length).*

- **The big-rocket control trap:** Increasing $L$ drops $\omega_1$ quadratically into **~1–3 Hz**, colliding with **rigid-body attitude control** (~0.3–1 Hz) and **propellant slosh** (~0.3–1 Hz). Unfiltered IMU bending feedback can destabilize the airframe.
- **Mitigations:** IMU placement, notch filters (eat phase margin), **slosh baffles**, and **POGO accumulators** (see [basics.md](./basics.md#3-key-hardware-concepts)).
- **Small-launcher reliability twist:** Less energetic missions can trade lower $I_{sp}$ for electric pumps (e.g., Electron's Rutherford), eliminating high-risk thermal turbopump explosion modes.

---

## 4. Subcooled Propellants: Mass-Ratio vs. Reliability
*Sources: New Space M2*

- **Wins:** Chilling LOX (90→66 K, +8–10% density) and RP-1 (→207 K) packs more $m_p$ into fixed tank volume (raising $m_0/m_1$) and increases LOX turbopump cavitation margin (NPSH).
- **Reliability costs:** Tight **~35-min load-and-go** pad window before ambient warming drops density; higher cryo CTE/seal stress; and **SOX freezing risk** (66 K is only ~12 K above LOX's 54.4 K freezing point).

<details>
<summary>Forensic case: AMOS-6 (2016-E01) SOX + COPV ignition</summary>

During fast pad helium loading inside Falcon 9 Stage 2's subcooled LOX tank, cold expanding helium froze LOX below 54.4 K inside tiny buckles between a submerged helium COPV's aluminum liner and carbon overwrap; friction/fiber snapping ignited the trapped SOX (`/lab/failures` `2016-E01`).

</details>

---

## 5. Launch Site Physics & Plane Changes
*Sources: New Space M2*

- **Plane change dwarfs Earth's rotation (~67×):** Earth's eastward boost is $v_{\text{rot}} = 465\cos\phi\text{ m/s}$ ($\phi$ = latitude; only ~57 m/s lost at Cape Canaveral vs. Equator). Rotating orbital inclination by $\Delta i$ without aerodynamic lift costs:
  $$\Delta v_{\text{plane}} = 2v\sin\!\left(\frac{\Delta i}{2}\right)$$
  *($v$ current orbital speed; $\Delta i$ inclination change).* Even though scalar speed is unchanged, momentum is a vector: a 28.5° plane change at LEO ($7.8\text{ km/s}$) costs **~3,840 m/s**.
- **GTO apogee trick:** Because $\Delta v_{\text{plane}} \propto v$, GEO missions remove inclination at **GTO apogee** ($v \approx 1.6\text{ km/s}$), not LEO.
- **Sun-Synchronous Orbit (SSO):** Launches slightly **retrograde** (~98°, NNW) so Earth's $J_2$ equatorial bulge precesses the plane ~1°/day ($360^\circ/365.25\text{ d}$), keeping constant solar lighting year-round.

---

## Icarus-S Anchors
- `/lab` **Flight Records:** Falcon 9 RTLS vs. ASDS & Multi-Vehicle ascent (empirical Stage 1 vs. Stage 2 $\Delta v$ split).
- `/dynamics` **Ch 5 (`vehicle`) & Ch 7 (`propellant`):** CG/CoP margins, draining tanks, slosh coupling.
- `/lab/failures` **`2016-E01`:** AMOS-6 subcooled LOX + COPV dossier.
