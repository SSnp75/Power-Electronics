# Isolated DC-DC converters

Isolated converters use a transformer to separate input and output. They are needed for safety isolation, for stepping voltage by a large ratio, and for multiple outputs. Every isolated topology below uses a transformer with turns ratio $n = N_s/N_p$.

## Flyback

The flyback converter stores energy in the transformer magnetizing inductance during on time and delivers it to the output during off time. It is a buck-boost with a transformer.

**Conversion ratio (ideal CCM):**

$$
V_{out} = V_{in}\,\frac{N_s}{N_p}\,\frac{D}{1-D}
$$

**Switch stress.** When the switch is off, the primary sees the reflected output voltage $V_r = V_{out}N_p/N_s$ in addition to $V_{in}$. Leakage inductance produces a voltage spike above this level. A clamp (RCD or active) limits the spike and recycles the leakage energy.

**Worked example 159.** A flyback takes $V_{in} = 400\ \text{V}$ and delivers $12\ \text{V}$ with $N_p/N_s = 10$. The reflected voltage is $V_r = 12\cdot10 = 120\ \text{V}$. The switch sees $400 + 120 = 520\ \text{V}$ plus the leakage spike. A 650 V device with margin is a typical choice.

The flyback is common below about 150 W because its transformer stores all the energy and its single switch keeps the parts count low.

## Forward

The forward converter transfers energy directly through the transformer during on time. It needs a separate reset winding or a demagnetizing circuit, because the core must return to zero flux each cycle.

$$
V_{out} = V_{in}\,\frac{N_s}{N_p}\,D
$$

The reset requires $D < 0.5$. The two-switch forward applies the input across the primary with both switches, and the clamp diodes return the magnetizing energy to the input, so each switch sees only $V_{in}$.

## Push-pull

**Worked example 530.** A push-pull stage on a $200\ \text{V}$ input with turns ratio $n = 0.1$ and duty $D = 0.4$ per switch gives $V_{out} = 2nV_{in}D = 2\cdot0.1\cdot200\cdot0.4 = 16\ \text{V}$. Each switch sees $2V_{in} = 400\ \text{V}$ when off, which is the cost of the center-tapped primary.

Push-pull drives a center-tapped primary with two switches alternately. Each switch sees $2V_{in}$ when off. Volt-second balance needs matched switches, or flux walks toward saturation.

$$
V_{out} = 2\,V_{in}\,\frac{N_s}{N_p}\,D
$$

with $D$ the duty cycle of each switch, at most 0.5.

## Half-bridge

**Worked example 498.** A half-bridge on $400\ \text{V}$ with turns ratio $n = 0.3$ and switch duty $D = 0.4$ gives $V_{out} = n\,V_{in}\,D = 0.3\cdot400\cdot0.4 = 48\ \text{V}$. Each switch blocks only the capacitor-divided half bus, $200\ \text{V}$, which is the half-bridge's advantage over the single-switch forward.

Two switches and two capacitors form a half-bridge. The primary sees $\pm V_{in}/2$:

$$
V_{out} = V_{in}\,n\,D
$$

where $D$ is the duty cycle of each switch, at most 0.5. The capacitor divider self-balances, so the transformer is not driven with a DC bias.

## Full-bridge

**Worked example 561.** At $D = 0.45$ with $n = 0.1$ and $V_{in} = 400\ \text{V}$, the full bridge gives $V_{out} = 2nV_{in}D = 36\ \text{V}$. Every switch blocks $V_{in}$, so the device rating follows the bus voltage, not the output.

Four switches apply $\pm V_{in}$ to the primary. It delivers twice the power of a half-bridge at the same switch voltage:

$$
V_{out} = 2\,V_{in}\,n\,D
$$

with $D$ the duty cycle of each diagonal pair, at most 0.5.

**Worked example 160.** A full bridge takes $V_{in} = 400\ \text{V}$ with $N_s/N_p = 0.1$ and $D = 0.4$. Then $V_{out} = 2\cdot400\cdot0.1\cdot0.4 = 32\ \text{V}$.

## Phase-shifted full bridge

**Worked example 161.** ZVS needs enough energy in the leakage inductance to charge and discharge the switch capacitances during the dead time. With $L_{lk} = 5\ \mu\text{H}$ carrying $10\ \text{A}$, the stored energy is $\tfrac{1}{2}\cdot5\times10^{-6}\cdot100 = 250\ \mu\text{J}$. If that energy exceeds the energy needed to swing the switch capacitances, the transition is zero-voltage. At light load the current falls and this margin shrinks, which is why ZVS is hardest at light load.

The phase-shifted full bridge uses the phase shift between the two legs as the control variable. The leg switches run at a constant 50% duty, and the phase shift sets the effective duty applied to the transformer. Its key advantage is zero-voltage switching (ZVS) of all four switches over a wide load range, which the leakage inductance and output capacitances make possible.

## LLC resonant converter

An LLC converter operates near the resonance of a series inductor $L_r$, series capacitor $C_r$, and a magnetizing inductance $L_m$ in parallel with the primary:

$$
f_r = \frac{1}{2\pi\sqrt{L_r C_r}}
$$

Its voltage gain depends on frequency: it rises above unity below resonance and falls above it. Operating above resonance makes the switches turn on with ZVS, and the secondary rectifiers turn off near zero current. These two properties make LLC converters efficient at high frequency.

**Worked example 162.** With $L_r = 20\ \mu\text{H}$ and $C_r = 47\ \text{nF}$:

$$
f_r = \frac{1}{2\pi\sqrt{20\times10^{-6}\cdot47\times10^{-9}}} \approx 164\ \text{kHz}
$$

Over the operating range, the converter regulates by changing frequency around this point.

## Bidirectional isolated converters and the dual active bridge

A bidirectional isolated converter moves power in both directions through a transformer. The dual active bridge below is the standard example.

A dual active bridge (DAB) has an active bridge on each side of a transformer (or coupled inductor). The power flow is set by the phase shift $\varphi$ between the two bridges:

$$
P = \frac{n V_1 V_2\, \varphi(\pi - \varphi)}{2\pi^2 f_{sw} L}
$$

with $\varphi$ in radians, $0 < \varphi < \pi$. Power flow reverses when the phase shift reverses, so the DAB is bidirectional by nature. Its main use is battery-connected and solid-state transformer stages.

**Worked example 163.** A DAB has $V_1 = V_2 = 400\ \text{V}$, $n = 1$, $L = 20\ \mu\text{H}$, $f_{sw} = 100\ \text{kHz}$, and $\varphi = \pi/2$:

$$
P = \frac{400\cdot400\cdot(\pi/2)(\pi/2)}{2\pi^2\cdot10^{5}\cdot2\times10^{-5}} = \frac{394\,800}{39.5} \approx 10\ \text{kW}
$$

## Transformer reset methods

**Worked example 164.** With a reset winding of equal turns, the core resets during the off time with the same volt-seconds as the on time, so the off interval must be at least as long as the on interval. A duty cycle of $D = 0.4$ leaves an off time of $0.6\,T$, which is enough to reset the core. At $D = 0.6$ it would not be, and the core would walk toward saturation.

A transformer core that sees one-sided excitation needs a reset path. The options are:

- **Reset winding:** a third winding that returns flux to zero. Simple, but adds cost and a voltage stress.
- **Active clamp:** a clamp switch and capacitor reset the core and recover leakage energy.
- **RCD clamp:** a resistor-capacitor-diode clamp dissipates leakage energy. Simple, with high loss at high power.
- **Bipolar excitation:** a full or half bridge drives both directions, so the core is reset by the drive itself.

## Synchronous rectification

**Worked example 562.** At $20\ \text{A}$, a $0.5\ \text{V}$ diode drop dissipates $10\ \text{W}$. A $5\ \text{m}\Omega$ synchronous MOSFET dissipates $20^2\cdot0.005 = 2\ \text{W}$, an $80\%$ reduction in rectifier loss at this current. At low current the fixed diode drop matters less, so the saving shrinks.

A MOSFET replaces the output diode. Its low $R_{DS(on)}$ cuts conduction loss, which matters most at low output voltages where a diode's $V_F$ is a large fraction of the output. The controller must turn the MOSFET on and off in step with the transformer voltage, and a body-diode conduction period during dead time adds loss if timing is poor.

## Practice problems

**Problem 1.** A flyback has $V_{in} = 300\ \text{V}$, $V_{out} = 5\ \text{V}$, $N_p/N_s = 12$, and $D = 0.45$ in CCM. Find the ideal output voltage and the switch peak voltage.

??? success "Solution"
    Turns ratio: $N_s/N_p = 1/12$. Check the output: $V_{out} = 300\cdot(1/12)\cdot0.45/0.55 = 300\cdot0.0833\cdot0.818 = 20.4\ \text{V}$.

    That does not match the $5\ \text{V}$ target, so $D$ must be lower. Solve $5 = 25\cdot D/(1-D)$ with $25 = 300/12$: $D/(1-D) = 0.2$, so $D = 0.167$.

    The reflected voltage at $D = 0.167$ is $V_r = 5\cdot12 = 60\ \text{V}$, so the switch peak is $300 + 60 = 360\ \text{V}$ before the leakage spike.

**Problem 2.** A half-bridge takes $400\ \text{V}$ and feeds $48\ \text{V}$ at full duty. Find the turns ratio that reaches $48\ \text{V}$ at $D = 0.45$.

??? success "Solution"
    $V_{out} = V_{in}\,n\,D$, so $n = 48/(400\cdot0.45) = 0.267$, or $N_s/N_p = 0.267$.

**Problem 3.** Compare a forward and a full bridge, both delivering 200 W at 48 V with $D = 0.4$ and $V_{in} = 400\ \text{V}$. Which needs the higher transformer turns ratio?

??? success "Solution"
    Forward: $n = V_{out}/(V_{in}D) = 48/(400\cdot0.4) = 0.3$.

    Full bridge: $n = V_{out}/(2V_{in}D) = 48/(2\cdot400\cdot0.4) = 0.15$.

    The full bridge needs half the ratio because it applies $\pm V_{in}$ to the primary. Each switch in the full bridge sees $V_{in}$, the same as the forward's switch.

**Problem 4.** A DAB has $V_1 = 800\ \text{V}$ and $V_2 = 400\ \text{V}$ referred to the same side, so $n = 1$. It has $L = 40\ \mu\text{H}$ and $f_{sw} = 100\ \text{kHz}$. Find the power at a phase shift of $\varphi = \pi/3$.

??? success "Solution"
    $\varphi(\pi - \varphi) = (\pi/3)(2\pi/3) = 2.193$.

    $P = 800\cdot400\cdot2.193/(2\pi^2\cdot10^5\cdot4\times10^{-5}) = 701\,800/78.96 \approx 8.9\ \text{kW}$.

    If $V_2$ is on the other side of the transformer, multiply it by the turns ratio first, then use $n = 1$. Do not apply $n$ twice.

## Checkpoint

Derive the output voltage of a flyback and a full bridge from volt-second balance. Compute the reflected voltage and switch stress, and explain the ZVS advantage of the LLC and phase-shifted bridge.
