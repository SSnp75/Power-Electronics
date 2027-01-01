# Snubber and clamp circuits

A snubber limits the voltage overshoot and ringing that parasitic inductance creates at a switch node. A clamp limits the voltage from energy trapped in leakage inductance. Both dissipate or recover energy, so each one costs efficiency, and a design should use the smallest snubber that meets the voltage and EMI targets.

## Switch-voltage overshoot and switching-node ringing

When a switch turns off, the current in the loop inductance $L$ must go somewhere. The voltage overshoot is $V = L\,di/dt$, as on the [PCB design](../level-6/pcb-design.md) page. The stray capacitance of the switch, $C_{oss}$, rings with $L$, at

$$
f_{ring} = \frac{1}{2\pi\sqrt{L C_{oss}}}
$$

and the loop's characteristic impedance is $Z_0 = \sqrt{L/C_{oss}}$. A damping resistor near $Z_0$ removes the oscillation.

**Worked example 189.** A loop of $L = 50\ \text{nH}$ with $C_{oss} = 200\ \text{pF}$:

$$
f_{ring} = \frac{1}{2\pi\sqrt{50\times10^{-9}\cdot200\times10^{-12}}} \approx 50\ \text{MHz}, \qquad Z_0 = \sqrt{\frac{50\times10^{-9}}{200\times10^{-12}}} = 15.8\ \Omega
$$

A snubber resistor of about $15\ \Omega$ in series with a capacitor of $3$ to $4$ times $C_{oss}$ damps this ring.

## RC snubber

An RC snubber places a resistor and capacitor in series across the switch. Its capacitor slows the voltage rise and absorbs the overshoot, and the resistor dissipates the stored energy.

Its loss is set by the capacitor:

$$
P_{RC} = C_s V^2 f_{sw}
$$

**Worked example 190.** A 100 pF snubber capacitor at $V = 400\ \text{V}$ and $f_{sw} = 100\ \text{kHz}$ dissipates

$$
P_{RC} = 100\times10^{-12}\cdot400^2\cdot10^{5} = 1.6\ \text{W}
$$

Loss rises with $C_s$ and $f_{sw}$ in proportion, so the RC snubber is a poor choice at high power and high frequency. Use it at low power, or use a resonant or active method.

## RCD snubber and RCD clamp

An RCD snubber or clamp is the same resistor, capacitor, and diode network used across a transformer primary. A flyback or forward converter's leakage inductance $L_{lk}$ stores energy that the transformer does not transfer to the secondary. Without a clamp, this energy drives the switch voltage up. An RCD clamp (a resistor, capacitor, and diode across the primary) holds the voltage near the clamp level $V_c$ and dissipates the leakage energy in the resistor.

The clamp power is

$$
P_{clamp} = \frac{1}{2}L_{lk}I_{pk}^2 f_{sw}\cdot\frac{V_c}{V_c - V_r}
$$

where $V_r$ is the reflected output voltage. The factor $V_c/(V_c - V_r)$ is large when the clamp sits close to $V_r$, so set $V_c$ with margin above $V_r$.

**Worked example 191.** A flyback has $L_{lk} = 1\ \mu\text{H}$, $I_{pk} = 5\ \text{A}$, $f_{sw} = 100\ \text{kHz}$, $V_r = 120\ \text{V}$, and $V_c = 200\ \text{V}$:

$$
P_{clamp} = \tfrac{1}{2}\cdot10^{-6}\cdot25\cdot10^{5}\cdot\frac{200}{80} = 1.25\ \text{W}\cdot2.5 = 3.1\ \text{W}
$$

The switch peak is $V_{in} + V_c$. At $V_{in} = 400\ \text{V}$ that is $600\ \text{V}$, which a 650 V device passes with limited margin.

## Active clamp

**Worked example 192.** An active clamp must absorb the leakage energy each cycle, $E = \tfrac{1}{2}L_{lk}I^2 = \tfrac{1}{2}\cdot10^{-6}\cdot25 = 12.5\ \mu\text{J}$. Its clamp capacitor holds $120\ \text{V}$, so the charge it receives per cycle is $\Delta Q = E/V = 0.10\ \mu\text{C}$. With $C_{clamp} = 1\ \mu\text{F}$, the voltage ripple is $\Delta V = \Delta Q/C = 0.10\ \text{V}$.

An active clamp replaces the passive clamp's resistor with a second switch and a clamp capacitor. The clamp switch resets the transformer and returns the leakage energy to the input or output instead of dissipating it. Its key benefit is efficiency. It also lets the main switch turn on with zero voltage, which cuts switching loss, covered in [Level 3](../level-3/isolated-dc-dc.md).

The cost is a second switch, its driver, and a timing relationship that must be managed carefully.

## Resonant snubber

**Worked example 193.** A snubber inductance of $1\ \mu\text{H}$ with a $100\ \text{pF}$ capacitance rings at $f = 1/(2\pi\sqrt{10^{-6}\cdot10^{-10}}) = 15.9\ \text{MHz}$. Check this frequency against the EMI limits, because the ring sits in the conducted and radiated bands.

A resonant snubber uses a small inductor with the switch capacitance to shape the voltage transition. The voltage rises and falls in a controlled resonant curve rather than a sharp edge. It reduces the switching loss and the overshoot together, but its resonance depends on the operating point, so it must be checked over the full range.

## Energy-recovery snubber

**Worked example 194.** A $10\ \text{nF}$ snubber capacitor charged to $300\ \text{V}$ stores $\tfrac{1}{2}\cdot10^{-8}\cdot300^2 = 0.45\ \text{mJ}$ per event. If a resistor dissipated that energy at $100\ \text{kHz}$, it would dissipate $45\ \text{W}$. A recovery circuit returns most of that energy to the supply instead.

An energy-recovery snubber returns the stored snubber energy to the supply or load rather than to a resistor. It keeps the benefit of a snubber while cutting its loss. Its complexity and cost are higher than an RC snubber, and it suits medium and high power.

## TVS clamps

**Worked example 195.** A $400\ \text{V}$ nominal bus with $10\%$ high-line tolerance reaches $440\ \text{V}$. The TVS standoff voltage must exceed that, so it does not conduct in normal operation. Its clamping voltage sits above the standoff, and the surge energy rating must cover the largest expected transient.

A transient voltage suppressor (TVS) diode clamps a surge at a set voltage. It is a protection device for large, rare transients, such as lightning or load dumps, not for the repetitive switching overshoot. Its power rating must cover the surge energy, and it is sized for the rare event, not the steady state.

## Snubber thermal analysis

**Worked example 196.** The RC snubber in the $220\ \text{pF}$ problem above dissipates $2.3\ \text{W}$. With a derating to $50\%$ of rating, the resistor must be rated at least $4.6\ \text{W}$, so a $5\ \text{W}$ part is the minimum choice.

The snubber resistor dissipates its energy as heat, so its power rating and derating follow the same rules as any power component. A common practice derates a resistor to half its rating. Check the snubber's power at the worst-case voltage, frequency, and current, and confirm the resistor's surface temperature at the worst-case ambient.

## Leakage-energy management and damping-network design

Leakage energy in a transformer, $\tfrac{1}{2}L_{lk}I^2$, must leave the switch at turn-off. Management means either clamping it (RCD or active clamp) or damping the resonance it forms with the switch capacitance. A damping network is a resistor, alone or with a capacitor, sized near the loop's characteristic impedance $Z_0 = \sqrt{L/C_{oss}}$, as in worked example 189. Its loss, $C_s V^2 f$ for an RC snubber, must fit the thermal budget.

## Practice problems

**Problem 1.** A 150 nH loop has $C_{oss} = 100\ \text{pF}$. Find the ringing frequency and the damping resistance estimate.

??? success "Solution"
    $LC = 1.5\times10^{-7}\cdot10^{-10} = 1.5\times10^{-17}$, so $\sqrt{LC} = 3.87\times10^{-9}$.

    $f_{ring} = 1/(2\pi\cdot3.87\times10^{-9}) \approx 41\ \text{MHz}$.

    $Z_0 = \sqrt{1.5\times10^{-7}/10^{-10}} = \sqrt{1500} = 38.7\ \Omega$.

**Problem 2.** An RC snubber uses $C_s = 220\ \text{pF}$ at $V = 400\ \text{V}$ and $f_{sw} = 65\ \text{kHz}$. Find the snubber power. Then find how much $C_s$ the design can accept for a snubber loss of $0.5\ \text{W}$.

??? success "Solution"
    $P = 220\times10^{-12}\cdot400^2\cdot65\times10^{3} = 220\times10^{-12}\cdot1.6\times10^{5}\cdot6.5\times10^{4} = 2.29\ \text{W}$.

    For $0.5\ \text{W}$: $C_s = 0.5/(400^2\cdot65\times10^{3}) = 0.5/(1.04\times10^{10}) = 48\ \text{pF}$.

**Problem 3.** A flyback has $L_{lk} = 2\ \mu\text{H}$, $I_{pk} = 3\ \text{A}$, $f_{sw} = 50\ \text{kHz}$, $V_r = 100\ \text{V}$, and $V_c = 150\ \text{V}$. Find the clamp power.

??? success "Solution"
    $P = \tfrac{1}{2}\cdot2\times10^{-6}\cdot9\cdot5\times10^{4}\cdot150/50 = 0.45\ \text{W}\cdot3 = 1.35\ \text{W}$.

    Clamp voltage margin: $150 - 100 = 50\ \text{V}$. Raising $V_c$ to $200\ \text{V}$ reduces the factor to $200/100 = 2$, cutting the loss to $0.9\ \text{W}$, but it raises the switch peak by $50\ \text{V}$. That is the trade-off to document.

**Problem 4.** A flyback's switch is rated 650 V. The input is $380\ \text{V}$, the reflected voltage is $110\ \text{V}$, and the clamp is $160\ \text{V}$. Find the switch peak and check the margin.

??? success "Solution"
    Switch peak: $380 + 160 = 540\ \text{V}$.

    Margin: $650 - 540 = 110\ \text{V}$, about 17% of the rating. Add any measured leakage spike above the clamp before you accept the margin.

## Checkpoint

Estimate the ringing frequency and damping impedance of a switch node. Compute the loss of an RC snubber and of an RCD clamp, and explain why an active clamp can improve efficiency.
