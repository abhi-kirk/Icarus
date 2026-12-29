# Aerospace & Rocketry Basics

Propellant comparison, foundational physical intuitions, and key hardware concepts referenced across all `study/` pillars. See [glossary.md](./glossary.md) for acronyms and terminology.

---

## 1. Propellant Families at a Glance

| Family | Propellants | Typical $I_{sp}$ (SL / Vac) | Key Tradeoff | Representative Vehicles |
|---|---|---|---|---|
| **Solid (APCP / PBAN)** | Oxidizer + binder grain | ~240–270 s / ~280–295 s *(HPR hobby: ~190 s)* | Simple, storable, high liftoff thrust; lower $I_{sp}$, non-throttleable, heavy pressure casing | Shuttle/SLS SRBs, Vega, Ariane 5/6 boosters, `Icarus-I` (`H100W`) |
| **Kerolox** | RP-1 + LOX | ~263–285 s / ~311–348 s | Dense (compact tanks), high thrust; soot/coking complicates rapid reuse | Saturn V S-IC, Falcon 9/Heavy, Electron, Soyuz |
| **Methalox** | $\text{LCH}_4$ + LOX | ~330 s / ~380 s | Clean-burning (rapid reuse), higher $I_{sp}$ than RP-1, matched cryo temps (~111 K / ~90 K), Mars ISRU | Starship/Super Heavy, Vulcan, New Glenn |
| **Hydrolox** | $\text{LH}_2$ + LOX | ~366 s / ~420–465 s | Highest chemical $I_{sp}$; very low density (huge tanks), 20 K boil-off, leak-prone, hydrogen embrittlement (HEE) | Saturn V S-II/S-IVB, SLS Core/ICPS, Ariane 5/6 core |
| **Hypergolics** | Hydrazine/MMH + $\text{N}_2\text{O}_4$ | ~310–320 s (vac) | Room-temp storable, spontaneous ignition on contact (high restart reliability); toxic, moderate $I_{sp}$ | Apollo CSM/LM, Orion, Dragon thrusters |

---

## 2. Core Physical Intuitions

### Gravity in Space & Escape Velocity
- **Space is not zero-gravity:** Gravity decays with distance from Earth's *center* ($R_E \approx 6{,}371\text{ km}$):
  $$g(h) = g_0\left(\frac{R_E}{R_E + h}\right)^2$$
  where $g_0 \approx 9.81\text{ m/s}^2$ is surface gravity and $h$ is altitude. At 100 km, $g$ is still **97%** of surface gravity; at ISS (400 km), **89%**.
- An object rising straight up below orbital speed with engines off simply stops at apogee and **falls straight back**. Astronauts float because orbit is perpetual horizontal free-fall.
- **Coasting escape vs. powered climb:** Escape velocity $v_{\text{esc}}(r) = \sqrt{2GM/r}$ (~11.2 km/s near Earth's surface) applies **only to unpowered coasting** ($E = \frac{1}{2}mv^2 - GMm/r \ge 0$). A continuously powered vehicle *can* escape at 10 m/s as $r$ grows and $v_{\text{esc}}(r)$ drops — but rockets never do this because hovering/climbing slowly burns $9.81\text{ m/s}$ of **gravity loss** every second.

### Centripetal vs. Centrifugal Framing
- **Inertial frame:** Only *one* real force acts on an orbiting spacecraft — inward gravity — which *provides* the required inward centripetal acceleration ($mg = m v^2/R$).
- **Co-orbiting (non-inertial) frame:** Inward gravity balances the fictitious outward **centrifugal** force ($mg = m v^2/R$), producing zero net apparent acceleration inside the cabin.

### Specific Impulse ($I_{sp}$) & Effective Exhaust Velocity ($v_{eq}$)
- **"Specific"** in physics/thermo means *per unit amount* (here, per unit Earth **weight** $m_p g_0$). Dividing total impulse ($\text{N}\cdot\text{s}$) by propellant weight ($\text{N}$) cancels Newtons and yields **seconds** — making $I_{sp}$ identical in SI and Imperial units:
  $$I_{sp} = \frac{T\,\Delta t}{m_p\, g_0} = \frac{T}{\dot{m}\, g_0} = \frac{v_{eq}}{g_0} \qquad [\text{s}]$$
  where $T$ = thrust (N), $\Delta t$ = burn time (s), $m_p$ = propellant mass (kg), $\dot{m}$ = mass flow rate (kg/s), $g_0 = 9.80665\text{ m/s}^2$ (fixed conversion constant everywhere in space), and $v_{eq}$ = effective exhaust velocity (m/s).
- **Intuition:** Seconds that 1 kg (or 1 lb) of propellant can produce thrust equal to its own Earth weight (rocket "mpg").

<details>
<summary>Deep dive: Why v_eq differs from physical exhaust speed v_e (and why sea-level throttling drops I_sp)</summary>

Total rocket thrust combines **momentum thrust** and **pressure thrust**:
$$T = \dot{m}\, v_e + (p_e - p_a)\, A_e = \dot{m}\underbrace{\left(v_e + \frac{p_e A_e}{\dot{m}} - \frac{p_a A_e}{\dot{m}}\right)}_{v_{eq}}$$
where $v_e$ = physical nozzle exit gas speed (m/s), $p_e$ = exit static pressure (Pa), $p_a$ = ambient air pressure (Pa), and $A_e$ = nozzle exit area ($\text{m}^2$).

- In a choked nozzle, both $p_e$ and $\dot{m}$ scale with chamber pressure $p_c$, so $p_e A_e / \dot{m}$ is independent of throttle.
- **In vacuum ($p_a = 0$):** $v_{eq}$ and $I_{sp}$ are independent of $\dot{m}$, and Tsiolkovsky is exact.
- **In atmosphere ($p_a > 0$):** Throttling down lowers $\dot{m}$ while $p_a$ stays fixed, making $-p_a A_e / \dot{m}$ more negative — so **sea-level $I_{sp}$ drops on deep throttle** (and throttling too low causes nozzle flow separation). As a rocket climbs ($p_a \to 0$), $I_{sp}$ rises (e.g., Merlin 1D: 282 s SL → 311 s vac).

</details>

<details>
<summary>Hardware check: Icarus-I L1 motor (AeroTech H100W-14A)</summary>

- Certified total impulse $I_{\text{tot}} = 226.8\text{ N}\cdot\text{s}$ (nominal $234\text{ N}\cdot\text{s}$), propellant mass $m_p = 0.121\text{ kg}$ (White Lightning APCP).
- $v_{eq} = 226.8 / 0.121 \approx 1{,}874\text{ m/s} \;\Rightarrow\; I_{sp} \approx \mathbf{191\text{ s}}$ (nominal 197 s).
- At L1 liftoff ($m_0 = 1{,}617\text{ g}$, $m_1 = 1{,}496\text{ g}$): ideal Tsiolkovsky $\Delta v = 1{,}874\ln(1617/1496) \approx 146\text{ m/s}$ (~478 ft/s). Minus ~22.6 m/s gravity loss over the 2.3 s burn leaves ~123 m/s (~2,530 ft zero-drag coast); aerodynamic drag cuts actual apogee to ~1,753 ft (~30% drag loss).

</details>

---

## 3. Key Hardware Concepts

- **Slosh baffles:** Perforated rings/ribs welded inside liquid tanks that create local turbulence to raise propellant slosh damping ratio $\zeta$ from ~0.5–1% up to ~3–10%+, preventing resonant coupling with GNC. *(Omitted on Falcon 1 Flight 2 Stage 2 to save mass → resonant slosh roll → mission loss.)*
- **POGO oscillation & accumulators:** Closed-loop longitudinal (~5–20 Hz) instability where axial structural flex → feedline pressure oscillation → thrust pulsing → amplified axial flex. Triggered by normal broadband combustion noise once draining propellant shifts the structural pole into positive feedback (right-half plane). Fixed with a gas-filled **POGO suppressor (accumulator)** acting as a hydraulic low-pass filter on the feedline.
- **Load-and-Go vs. boiling-point fueling:** Boiling-point LOX (90 K) stays thermally pinned while venting/topping off, allowing rockets to sit fueled for hours before crew boards. Subcooled LOX (66 K) immediately warms and loses density in uninsulated tanks, requiring **~35-min load-and-go** fueling right before liftoff (with narrow ~15–30 min hold limits and crew boarding before fueling).
- **Header tanks:** Small, thermally shielded secondary tanks (e.g., in Starship's nose cone and nested in the main tank) that keep landing propellant cold, dense, and settled during 7.8 km/s orbital reentry — preventing boil-off and gas ingestion on landing-burn restart (while doubling as forward CG ballast).
