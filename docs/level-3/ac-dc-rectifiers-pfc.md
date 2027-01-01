# AC-DC converters: rectifiers and power factor correction

AC-DC converters take mains power and deliver regulated DC. This page covers uncontrolled and controlled rectifiers, and the power factor correction (PFC) stages that make a converter meet harmonic limits.

## Uncontrolled rectifiers

A diode bridge feeds a large capacitor. The output DC voltage is close to the peak of the input:

$$
V_{dc} \approx \sqrt{2}\,V_{rms}\quad\text{(single phase, with a large capacitor)}
$$

The capacitor charges only near the input peak, so the input current flows in short, high-amplitude pulses. These pulses produce a power factor of roughly 0.5 to 0.7 and high harmonic distortion, often above 80% THD.

**Three-phase six-pulse bridge.** With an inductive load and no capacitor:

$$
V_{dc} = 1.35\,V_{LL}
$$

**Single-phase full bridge with inductive load:** $V_{dc} = 0.9\,V_{rms}$.

## Controlled rectifiers

A thyristor (SCR) rectifier controls the output by delaying the firing angle $\alpha$:

$$
V_{dc} = 1.35\,V_{LL}\cos\alpha \quad\text{(three-phase, fully controlled, continuous current)}
$$

A half-controlled bridge uses diodes in one leg, which simplifies firing but limits regeneration. A fully controlled bridge can regenerate energy to the grid when $\alpha > 90^\circ$. SCR converters are still common at very high power, but they draw lagging current and harmonics.

## Power factor and harmonics

Recall from [Level 1](../level-1/three-phase-and-losses.md) that the power factor is $P/S$. For distorted current it splits into a displacement part and a distortion part:

$$
\text{PF} = \cos\varphi_1 \cdot \frac{I_1}{I_{rms}}
$$

where $I_1/I_{rms}$ is the distortion factor. Reducing harmonic current raises the distortion factor toward 1.

Limits on harmonic current come from standards such as IEC 61000-3-2 for equipment below 16 A per phase. Check the applicable edition and class for your product.

## Boost PFC

A boost converter after the bridge shapes the input current to follow the input voltage, which makes the input look resistive. Its key requirement is an output voltage higher than the input peak:

$$
V_{out} > \sqrt{2}\,V_{in,rms}
$$

**Worked example 131.** For a 230 V mains input, the peak is $\sqrt{2}\cdot230 = 325\ \text{V}$. A 400 V bus gives margin for line variation and transients.

In continuous conduction mode, the average-current PFC controller regulates the inductor current to a sinusoidal reference scaled by the output error. The boost inductor ripple is

$$
\Delta I_L = \frac{V_{in}D}{L f_{sw}}
$$

evaluated at the instantaneous input voltage, which varies over the half cycle.

## Interleaved and bridgeless PFC

**Worked example 132.** At $5\ \text{A}$ peak input, a diode bridge with two $1.0\ \text{V}$ diodes conducting loses $2\cdot1.0\cdot5 = 10\ \text{W}$. A bridgeless path with two MOSFETs of $R_{DS(on)} = 0.05\ \Omega$ loses $2\cdot5^2\cdot0.05 = 2.5\ \text{W}$. The bridgeless option cuts the rectifier loss to a quarter at this current.

- **Interleaved boost:** two or more boost legs shifted in phase. The input and output ripple both fall, and the current splits across the legs, which lowers conduction loss per leg.
- **Bridgeless PFC:** removes the input diode bridge from the current path. Two MOSFETs and two diodes (or a pair of MOSFETs in a totem-pole arrangement) carry current, which cuts the loss of two diode drops in every cycle.
- **Totem-pole PFC:** a bridgeless boost that uses a fast high-frequency leg and a line-frequency leg. Wide-bandgap devices make it practical at high efficiency.

## Vienna rectifier

**Worked example 133.** On a $800\ \text{V}$ DC output, each Vienna switch blocks $V_{dc}/2 = 400\ \text{V}$, so a $600\ \text{V}$ device is adequate where a two-level boost would need an $800\ \text{V}$ or higher device.

A three-phase, three-switch, three-level PFC with a neutral connection. It uses fewer switches than a full active rectifier and keeps each switch at half the bus voltage, which makes it common in telecom and industrial rectifiers.

## Three-phase PFC

A three-phase active rectifier uses six switches in a bridge and a boost-type inductor per phase. It draws sinusoidal line current at near-unity power factor and can regenerate energy back to the grid. The DC bus must exceed the peak line-to-line voltage, $\sqrt{2}\,V_{LL}$. For a 400 V line-to-line grid, that is $566\ \text{V}$, so the bus is typically 650 V or higher.

## Bidirectional AC-DC

**Worked example 134.** A $10\ \text{kW}$ active front end on a $400\ \text{V}$ line-to-line grid at unity power factor carries $I = 10\,000/(\sqrt{3}\cdot400) = 14.4\ \text{A}$ in either direction. Its current rating covers both rectifying and regenerating operation.

A bidirectional converter (an active front end) works as a rectifier when power flows from the grid and as an inverter when power flows back. Grid-tied battery systems and regenerative motor drives use this topology.

## Single-phase and three-phase diode rectifiers

**Worked example 563.** A three-phase six-pulse bridge on $400\ \text{V}$ line-to-line gives $V_{dc} = 1.35\cdot400 = 540\ \text{V}$, with a ripple at six times the line frequency. A single-phase bridge on $230\ \text{V}$ into a large capacitor reaches about $325\ \text{V}$, the peak of the input.

A single-phase diode rectifier feeds a capacitor. The output voltage follows the peak of the input, and the current flows in short pulses, as described above. A three-phase diode rectifier (six-pulse bridge) produces a DC voltage of $1.35\,V_{LL}$ with a ripple at six times the line frequency, which is lower than the single-phase ripple at the same power.

## Interleaved PFC

**Worked example 135.** Two interleaved boost phases at $D = 0.3$ have a combined input ripple of $|1 - 2\cdot0.3| = 0.4$ of one phase's ripple, so the input filter sees $40\%$ of the single-phase ripple.

Interleaved PFC runs two or more boost stages out of phase. It shares the current, lowers the input and output ripple, and uses smaller magnetics per phase. Its design follows the interleaving rule in [Modulation techniques](../level-4/modulation-techniques.md).

## PWM and regenerative rectifiers

**Worked example 136.** A regenerative drive returning $5\ \text{kW}$ for $2\ \text{s}$ while a load slows down sends back $5000\cdot2 = 10\ \text{kJ}$ to the grid. The rectifier must be rated for that power and its control must stop the regeneration before the DC bus overvoltage limit.

A PWM rectifier is an active rectifier: its switches shape the input current to follow the grid voltage, so it draws near-sinusoidal current at unity power factor. A regenerative rectifier is a PWM rectifier that can reverse power flow and return energy to the grid, which is how a motor drive or an elevator returns braking energy. The control and filter follow the rules in [DC-AC inverters](dc-ac-inverters.md).

## Practice problems

**Problem 1.** A single-phase bridge with a large capacitor is fed from $230\ \text{V}$ RMS. Find the DC output voltage when the capacitor is large enough to hold the peak.

??? success "Solution"
    $V_{dc} \approx \sqrt{2}\cdot230 = 325\ \text{V}$, minus about $1.4\ \text{V}$ for two diode drops, so about $324\ \text{V}$.

**Problem 2.** A fully controlled three-phase SCR bridge runs from $400\ \text{V}$ line-to-line. Find the output voltage at a firing angle of $60^\circ$.

??? success "Solution"
    $V_{dc} = 1.35\cdot400\cos60^\circ = 1.35\cdot400\cdot0.5 = 270\ \text{V}$.

**Problem 3.** A boost PFC runs from $230\ \text{V}$ RMS mains with $L = 500\ \mu\text{H}$ and $f_{sw} = 65\ \text{kHz}$. At the input peak, $V_{out} = 400\ \text{V}$. Find the duty cycle and the inductor ripple at the peak input voltage.

??? success "Solution"
    Duty cycle at the peak: $D = 1 - V_{in}/V_{out} = 1 - 325/400 = 0.1875$.

    Ripple: $\Delta I_L = V_{in}D/(Lf_{sw}) = 325\cdot0.1875/(500\times10^{-6}\cdot65\times10^3) = 60.9/32.5 = 1.87\ \text{A}$.

    The ripple is largest where the ratio is largest. At low input voltage the duty cycle is higher but the input is smaller, so check the whole half cycle rather than only the peak.

**Problem 4.** At $5\ \text{A}$ peak input, compare the conduction loss of a diode bridge (two diodes conducting, $V_F = 1.0\ \text{V}$ each) with a bridgeless PFC in which two MOSFETs conduct, each with $R_{DS(on)} = 0.05\ \Omega$.

??? success "Solution"
    Diode bridge: $P = 2\cdot V_F\cdot I = 2\cdot1.0\cdot5 = 10\ \text{W}$ at peak current.

    Bridgeless: $P = 2\cdot I^2 R_{DS(on)} = 2\cdot25\cdot0.05 = 2.5\ \text{W}$ at peak current.

    At this current the bridgeless path loses a quarter of the bridge loss. The diode-drop loss is linear in current and the MOSFET loss is quadratic, so the bridgeless advantage grows at light load and shrinks at high current. At $20\ \text{A}$ both options lose $40\ \text{W}$. Compare the two over the full line cycle before you choose a topology.

## Checkpoint

Explain why a diode bridge into a capacitor produces a poor power factor. Size the boost PFC bus voltage from the peak input and compute the inductor ripple across the half cycle.
