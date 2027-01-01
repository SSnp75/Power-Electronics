# Power quality and grid interaction

A converter connected to the grid is part of the grid. Its harmonics, its reactive power, and its response to voltage dips all affect other equipment. This page covers grid impedance, weak-grid operation, synchronization and virtual-machine control, harmonic compensation, reactive-power devices, fault ride-through, and grid-code compliance.

## Grid impedance and short-circuit ratio

The grid's impedance sets how much a converter's current changes the grid voltage. The short-circuit ratio compares the grid's short-circuit power with the converter's rating:

$$
SCR = \frac{S_{sc}}{P_{rated}}
$$

**Worked example 435.** A point of connection with $S_{sc} = 10\ \text{MVA}$ and a $1\ \text{MW}$ converter has $SCR = 10$. Values well below that, often called a weak grid, make the converter's control interact more strongly with the grid. The usual threshold for "weak" depends on the source; use the grid operator's definition.

## Weak-grid operation

**Worked example 436.** A $2\ \text{MW}$ converter on a point with $S_{sc} = 4\ \text{MVA}$ has $SCR = 4/2 = 2$. At this ratio the grid voltage moves noticeably with the converter's current, so the control must be tested against the weak-grid impedance model.

On a weak grid, the grid voltage moves with the converter's current, and the PLL can lose synchronization during disturbances. Designs for weak grids use grid-forming control or a reduced current loop bandwidth, and they test the interaction with the grid impedance model.

## Grid-following versus grid-forming

**Worked example 437.** During a fault, a grid-following inverter limits its current to $1.2\ \text{pu}$ while the voltage at its terminals falls to $0.5\ \text{pu}$. The real power it delivers is about $V\cdot I = 0.5\cdot1.2 = 0.6\ \text{pu}$ at unity power factor. A grid-forming unit under the same limit sets its own voltage instead, so the two behave differently at the same fault.

A grid-following converter injects a current locked to the measured grid voltage. A grid-forming converter sets its own voltage and frequency, as described in [DC-AC inverters](../level-3/dc-ac-inverters.md). The first depends on a strong grid to synchronize to, and the second can supply a weak or islanded system.

## Phase-locked loops

**Worked example 438.** A $0.5\ \text{Hz}$ frequency error rotates the phase reference by $360\cdot0.5 = 180^\circ$ per second. A PLL must track this rotation with a small steady error, so its bandwidth must be well above the rate of frequency change it is expected to follow.

A PLL measures the phase and frequency of the grid voltage. Its bandwidth sets how fast it follows a change, and a low bandwidth is less sensitive to noise. A PLL's dynamics interact with the grid impedance, so a PLL that is stable on a strong grid can become unstable on a weak one.

## Virtual synchronous machines

A virtual synchronous machine (VSM) makes a converter behave like a synchronous generator, using the swing equation:

$$
2H\frac{d\omega}{dt} = P_m - P_e - D\,\omega
$$

where $H$ is the virtual inertia constant in seconds, $D$ the damping, $P_m$ the mechanical power set point, and $P_e$ the electrical power.

**Worked example 439.** A VSM with $H = 5\ \text{s}$ facing a $1\ \text{pu}$ power imbalance accelerates at $d\omega/dt = 1/(2\cdot5) = 0.1\ \text{pu/s}$ in the absence of damping. Larger $H$ slows the frequency change, which helps a weak grid but makes the converter's response slower.

## Droop control and virtual impedance

Droop control, from [Renewable energy converters](../level-7/renewable-energy-converters.md), sets frequency and voltage from power and reactive power. A virtual impedance $Z_v = R_v + jX_v$ added in the control adds a voltage drop proportional to current, which shapes the output impedance and damps interaction with the grid.

**Worked example 440.** A virtual reactance of $X_v = 0.1\ \text{pu}$ carrying $1\ \text{pu}$ of current adds a $0.1\ \text{pu}$ voltage drop, so the converter's terminal voltage falls by that amount under load, and the reactive power sharing follows.

## Harmonic compensation and active power filters

**Worked example 441.** A load draws $20\ \text{A}$ RMS at the fifth harmonic. An active power filter must inject $20\ \text{A}$ RMS at that order, opposite in phase, so that the grid current at that harmonic falls to nearly zero. Its rating is set by the harmonic current it cancels, not by the load's total current.

An active power filter injects current at the harmonic frequencies, cancelling the load's harmonics. Its rating is set by the harmonic current it must cancel. A shunt active filter draws the compensating current from the grid side, and a series active filter compensates voltage.

## Static VAR compensators and STATCOMs

**Worked example 442.** A capacitive reactance of $X_c = 12\ \Omega$ on an $11\ \text{kV}$ bus supplies $Q = V^2/X_c = (11\,000)^2/12 = 10.1\ \text{MVAr}$. The SVC switches capacitor steps to reach this level, and the STATCOM reaches it continuously with a voltage-source converter.

A static VAR compensator (SVC) uses thyristor-controlled reactors and capacitors to supply or absorb reactive power. A STATCOM uses a voltage-source converter for the same job, with faster response and better performance at low voltage. Both hold the voltage at their point of connection.

## Dynamic voltage restorers and unified power quality conditioners

**Worked example 443.** A $400\ \text{V}$ load sags to $320\ \text{V}$ on the supply side. A dynamic voltage restorer injects $400 - 320 = 80\ \text{V}$ in series, a $20\%$ correction, to hold the load at its rated voltage during the sag.

A dynamic voltage restorer (DVR) is a series converter that injects a voltage to correct a sag on the load side. A unified power quality conditioner (UPQC) combines a series and a shunt converter, correcting both voltage and current disturbances.

## Fault ride-through

Fault ride-through (FRT) requires a converter to stay connected during a voltage dip and supply reactive current to support the grid. Grid codes specify the dip depth and duration and the reactive current gain. The reactive current is often proportional to the voltage dip.

**Worked example 444.** A grid code that requires a reactive current gain of $k = 2$ (per unit reactive current per per unit voltage dip) means a $0.3\ \text{pu}$ voltage dip requires $\Delta I_q = 2\cdot0.3 = 0.6\ \text{pu}$ of reactive current. The exact gain and dip limits come from the grid code that applies, so check it before you design the control.

## Harmonic resonance

A capacitor bank in parallel with the grid creates a resonance. The harmonic order of the resonance is

$$
h_r = \sqrt{\frac{S_{sc}}{Q_c}}
$$

where $Q_c$ is the capacitor bank's reactive power. A resonance near a dominant harmonic, such as the fifth, amplifies it.

**Worked example 445.** With $S_{sc} = 100\ \text{MVA}$ and $Q_c = 5\ \text{MVAr}$, $h_r = \sqrt{20} = 4.5$. The resonance sits between the fourth and fifth harmonics, close to the dominant fifth, so the bank needs detuning or a reactor.

## Grid-code compliance and power-quality monitoring

**Worked example 446.** A grid code requires the inverter to stay connected during a dip to $0.5\ \text{pu}$ and to inject reactive current with a gain of $k = 2$. The injected reactive current is $\Delta I_q = k\cdot(1 - 0.5) = 1.0\ \text{pu}$. The code's dip limits and gain are the values to check, since they differ by market.

Grid codes set limits on harmonic current and voltage, on power factor, and on response to faults. Harmonic limits are commonly referenced to IEEE 519 in North America, and the applicable edition and the customer's agreement define the limit. Power-quality monitoring records the harmonic spectrum, flicker, and events, so compliance can be shown over time.

## Harmonic power-flow analysis

**Worked example 600.** A $4\ \text{A}$ seventh-harmonic current flowing through a $0.3\ \Omega$ grid impedance at that harmonic produces $V_7 = 0.3\cdot4 = 1.2\ \text{V}$. That voltage adds to the fundamental at the bus, so the power-flow study carries each harmonic through the network separately.

A harmonic current $I_h$ flowing through the grid impedance at that harmonic produces a harmonic voltage $V_h = Z_h I_h$. Power-flow analysis adds these harmonic voltages to the fundamental to find the voltage at each bus.

**Worked example 471.** A $10\ \text{A}$ fifth-harmonic current through a $0.2\ \Omega$ grid impedance at that harmonic gives $V_5 = 2\ \text{V}$ at the point of connection.

## Grid impedance modeling

**Worked example 591.** A grid impedance of $0.5\ \text{pu}$ resistance and $1\ \text{pu}$ reactance has magnitude $\sqrt{0.25 + 1} = 1.12\ \text{pu}$ and angle $\arctan(2) = 63.4^\circ$. A stiffer grid has a smaller magnitude, and the angle sets how much of a converter's current becomes reactive at the point of connection.

The grid is modeled as a series impedance $Z = R + j\omega L$ at the point of connection.

**Worked example 472.** A grid inductance of $1\ \text{mH}$ at $50\ \text{Hz}$ has reactance $X = 2\pi\cdot50\cdot10^{-3} = 0.314\ \Omega$.

## Practice problems

**Problem 1.** A $2\ \text{MW}$ converter is connected to a point with $S_{sc} = 30\ \text{MVA}$. Find the short-circuit ratio.

??? success "Solution"
    $SCR = 30/2 = 15$.

**Problem 2.** A VSM has $H = 4\ \text{s}$. Find the initial frequency rate for a $0.5\ \text{pu}$ power imbalance without damping.

??? success "Solution"
    $d\omega/dt = 0.5/(2\cdot4) = 0.0625\ \text{pu/s}$.

**Problem 3.** A $400\ \text{kVAr}$ capacitor bank is connected where $S_{sc} = 20\ \text{MVA}$. Find the harmonic order of the resonance.

??? success "Solution"
    $h_r = \sqrt{20\,000/400} = \sqrt{50} = 7.1$. The resonance falls near the seventh harmonic.

## Checkpoint

Compute the short-circuit ratio and the resonance order of a capacitor bank, and size the reactive current a converter must inject during a stated voltage dip.
