# Three-phase power and losses

## AC power

For a sinusoidal voltage and current with RMS values $V$ and $I$ and phase angle $\varphi$ between them:

$$
P = VI\cos\varphi \;\;(\text{W}), \qquad Q = VI\sin\varphi \;\;(\text{var}), \qquad S = VI \;\;(\text{VA})
$$

$$
S^2 = P^2 + Q^2, \qquad \text{PF} = \frac{P}{S} = \cos\varphi \quad \text{(for sinusoidal waveforms)}
$$

The displacement factor is $\cos\varphi$. The power factor also includes the effect of distorted waveforms, so it can be lower than the displacement factor.

## Three-phase systems

**Worked example 541.** A balanced $400\ \text{V}$ line-to-line system has a phase voltage of $400/\sqrt{3} = 231\ \text{V}$. With a line current of $10\ \text{A}$ at unity power factor, the real power is $\sqrt{3}\cdot400\cdot10 = 6.9\ \text{kW}$, which equals three times the power of one phase: $3\cdot231\cdot10 = 6.9\ \text{kW}$.

For a balanced three-phase system with line-to-line RMS voltage $V_{LL}$ and line current $I_L$:

$$
P = \sqrt{3}\,V_{LL} I_L \cos\varphi, \qquad S = \sqrt{3}\,V_{LL} I_L, \qquad Q = \sqrt{3}\,V_{LL} I_L \sin\varphi
$$

Equivalently, $P = 3 V_{ph} I_L \cos\varphi$ with $V_{ph} = V_{LL}/\sqrt{3}$.

## Harmonics and THD

**Worked example 558.** A fundamental of $10\ \text{A}$ with a fifth harmonic of $1\ \text{A}$ and a seventh of $0.5\ \text{A}$ gives $\text{THD} = \sqrt{1^2 + 0.5^2}/10 = 11.2\%$. The fifth dominates the sum, so it is the harmonic to filter first.

For a distorted current with fundamental $I_1$ and harmonics $I_h$:

$$
\text{THD}_I = \frac{\sqrt{\sum_{h\ge2} I_h^2}}{I_1}
$$

Nonlinear loads, including diode rectifiers without PFC, draw current pulses that produce harmonics. Grid codes limit these harmonics, which is why Level 3 covers PFC.

## Per-unit values

**Worked example 542.** With a base of $10\ \text{kVA}$ and $400\ \text{V}$ line-to-line, the base impedance is $16\ \Omega$ (worked earlier). An impedance of $2.4\ \Omega$ is $2.4/16 = 0.15\ \text{pu}$. The same per-unit value applies at any voltage level, so a transformer's per-unit impedance can be compared directly with another's.

Choose a base power $S_{base}$ and a base voltage $V_{base}$. For a single-phase-equivalent system:

$$
Z_{base} = \frac{V_{base}^2}{S_{base}}
$$

Per-unit impedances make results from different voltage levels comparable.

## Worked example 30: three-phase power

A balanced load draws $I_L = 10\ \text{A}$ from a $400\ \text{V}$ line-to-line supply at a lagging power factor of $0.8$.

- Apparent power: $S = \sqrt{3}\cdot400\cdot10 \approx 6928\ \text{VA}$.
- Real power: $P = S\cdot0.8 \approx 5542\ \text{W}$.
- Reactive power: $Q = S\cdot0.6 \approx 4157\ \text{var}$.

Check per phase: $V_{ph} = 230.9\ \text{V}$, so $P = 3\cdot230.9\cdot10\cdot0.8 \approx 5542\ \text{W}$.

## Origin of losses

Losses in a switching device come from the physics of the device, not from an abstract efficiency figure.

**Conduction loss.** A device that is on carries current through a resistance. In a MOSFET this is $R_{DS(on)}$. In a diode it is the forward voltage $V_F$ times the current. The loss is

$$
P_{cond} = I_{rms}^2 R_{DS(on)} \quad \text{or} \quad P_{cond} = V_F I_{avg}
$$

**Switching loss.** During a transition the device has both high voltage and non-zero current, so it dissipates energy. For a hard-switched turn-on with linear voltage and current ramps, the energy per transition is approximately

$$
E_{sw} \approx \frac{1}{2} V I (t_r + t_f)
$$

The power is $P_{sw} = E_{sw} f_{sw}$ for a switching frequency $f_{sw}$.

**Output-capacitance loss.** Each hard turn-on discharges the device output capacitance $C_{oss}$, and the stored energy $\tfrac{1}{2}C_{oss}V^2$ is dissipated in the channel:

$$
P_{Coss} = \frac{1}{2} C_{oss} V^2 f_{sw}
$$

**Reverse-recovery loss.** A PN diode must remove stored charge $Q_{rr}$ before it blocks, which costs approximately $\tfrac{1}{2}Q_{rr}V$ per event.

## Worked example 31: loss sources at 400 V

A device has $C_{oss} = 100\ \text{pF}$ at $400\ \text{V}$ and switches at $100\ \text{kHz}$ with hard turn-on.

$$
P_{Coss} = \frac{1}{2}\cdot100\times10^{-12}\cdot(400)^2\cdot10^5 = 0.8\ \text{W}
$$

At this frequency the capacitive loss alone is 0.8 W, so it can dominate the device's power budget.

## Total harmonic distortion and harmonic filtering

**Worked example 32.** Harmonics of $10\%$ (3rd), $5\%$ (5th), and $2\%$ (7th) of the fundamental give $\text{THD} = \sqrt{0.10^2 + 0.05^2 + 0.02^2} = \sqrt{0.0129} = 11.4\%$. The 3rd harmonic dominates, so a filter tuned to it gives the largest reduction.

Total harmonic distortion (THD) is the ratio of the RMS value of the harmonics to the fundamental, as defined above. A harmonic filter is a passive or active network that removes specific harmonics from the line. A passive filter is a tuned LC branch at the harmonic frequency, and an active filter injects the opposite harmonic current. Both reduce the distortion that a load draws from the grid.

## Practice problems

**Problem 1.** A balanced three-phase load takes $15\ \text{A}$ from a $208\ \text{V}$ line-to-line supply at a power factor of $0.9$. Find $P$, $Q$, and $S$.

??? success "Solution"
    $S = \sqrt{3}\cdot208\cdot15 \approx 5406\ \text{VA}$.

    $P = S\cdot0.9 \approx 4863\ \text{W}$.

    $Q = S\sin(\cos^{-1}0.9) = 5406\cdot0.436 \approx 2357\ \text{var}$.

**Problem 2.** A $10\ \text{kVA}$, $400\ \text{V}$ line-to-line base is chosen. Find the base impedance and express a $1.6\ \Omega$ per-phase impedance in per unit.

??? success "Solution"
    Per-phase base voltage: $V_{base} = 400/\sqrt{3} = 230.9\ \text{V}$. Per-phase base power: $10\,000/3 = 3333\ \text{VA}$.

    $Z_{base} = 230.9^2/3333 = 16\ \Omega$.

    $Z_{pu} = 1.6/16 = 0.1\ \text{pu}$.

**Problem 3.** A MOSFET has $R_{DS(on)} = 30\ \text{m}\Omega$ and carries a $2.5\ \text{A}$ RMS current. Find the conduction loss. Then find the switching loss if $t_r + t_f = 10\ \text{ns}$, $V = 12\ \text{V}$, $I = 2\ \text{A}$, and $f = 500\ \text{kHz}$.

??? success "Solution"
    Conduction: $P_{cond} = 2.5^2\cdot0.030 = 0.1875\ \text{W}$.

    Switching energy: $E_{sw} = \tfrac{1}{2}\cdot12\cdot2\cdot10\times10^{-9} = 120\ \text{nJ}$.

    Switching power: $P_{sw} = 120\times10^{-9}\cdot500\times10^3 = 0.06\ \text{W}$.

    The conduction loss dominates here, so lowering $R_{DS(on)}$ is the first lever to pull.

**Problem 4.** Explain in a few sentences why a diode's reverse-recovery current adds loss in a boost converter, and name one device type that avoids it.

??? success "Solution"
    When the diode turns off, its stored charge $Q_{rr}$ must be swept out before the diode can block. During that time a reverse current flows while the switch turns on, and the diode sees the full output voltage. The loss per event is about $\tfrac{1}{2}Q_{rr}V_{out}$, and it rises with switching frequency. A Schottky diode has no minority-carrier storage, so its reverse-recovery loss is negligible. Silicon Schottky diodes are limited to low voltages, while SiC Schottky diodes cover higher voltages.

## Checkpoint

Compute real, reactive, and apparent power for a balanced three-phase load from its line voltage and current. Explain in physical terms why a switch loses energy during transitions.
