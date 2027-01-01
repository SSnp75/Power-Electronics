# Converter modeling and stability

A control design starts from a model of the converter. This page covers how that model is built: switched models, state-space averaging, the large-signal and small-signal forms, the input, output, and line-to-output transfer functions, right-half-plane zeros, sampled-data effects, and impedance-based stability for interconnected converters.

## Switched circuit models

**Worked example 216.** A buck's switch node sits at $V_{in} = 12\ \text{V}$ when the switch conducts and at $0\ \text{V}$ when it does not. With $D = 0.4$, the average switch-node voltage is $0.4\cdot12 = 4.8\ \text{V}$.

In each switch state, the converter is a linear circuit. A buck has one circuit with the switch on and one with the switch off. The instantaneous behavior switches between the two, which is too fast to control directly.

## State-space averaging

Average the state equations over one switching period. With the switch on for a fraction $D$ of the period and off for $1 - D$, the average of a state derivative is

$$
\langle \dot x \rangle = D\,\dot x_{on} + (1-D)\,\dot x_{off}
$$

For a buck with inductor current $i_L$ and output voltage $v_o$, the averaged equations are

$$
L\frac{d\langle i_L\rangle}{dt} = D\,V_{in} - \langle v_o\rangle, \qquad C\frac{d\langle v_o\rangle}{dt} = \langle i_L\rangle - \frac{\langle v_o\rangle}{R}
$$

These are the large-signal averaged equations. They are nonlinear because $D$ multiplies $V_{in}$, and they hold as long as the converter stays in continuous conduction and the switching frequency is well above the loop bandwidth.

## Circuit averaging

**Worked example 217.** The averaged switch-node voltage from worked example 216 is $D\,V_{in} = 4.8\ \text{V}$. The averaged circuit therefore replaces the switch and diode with a controlled source of value $D\,V_{in}$, and it reproduces the average behavior of the switched circuit.

Circuit averaging replaces the switch and diode with an averaged model, such as the PWM switch model. It gives the same result as state-space averaging in a form that maps onto circuit simulation, and it is the usual way to build a small-signal model in a simulator.

## Small-signal linearization

Take the product of duty and voltage, $d\cdot v$, with $d = D + \hat d$ and $v = V + \hat v$. Expanding gives $DV + D\hat v + V\hat d + \hat d\,\hat v$. The steady part is $DV$, the first-order small-signal part is $D\hat v + V\hat d$, and the product $\hat d\,\hat v$ is second order and is dropped. **Worked example 500.** With $D = 0.5$ and $V = 12\ \text{V}$, a $0.01$ duty perturbation changes the term by $V\hat d = 0.12\ \text{V}$, and the linear model keeps only that term.

Write each variable as its steady-state value plus a small perturbation: $d = D + \hat d$, $v_o = V_o + \hat v_o$, $i_L = I_L + \hat i_L$. Keep the first-order terms and drop the products of perturbations. For the buck, the result is a set of linear equations in the perturbations, which give the transfer functions below.

## Duty-to-output, control-to-output, and line-to-output

The key small-signal transfer functions are:

- **Duty-to-output** $G_{vd}(s) = \hat v_o/\hat d$. This is the control-to-output function in a voltage-mode loop, covered in [Small-signal models and compensation](small-signal-and-compensation.md).
- **Line-to-output** $G_{vg}(s) = \hat v_o/\hat v_{in}$. For an ideal buck in open loop, $G_{vg}(0) = D$. Line-to-output rejection depends on how the loop reacts to input changes.
- **Control-to-output in current mode** has a single pole instead of a double pole. Current mode is covered on [Feedback control methods](feedback-control-methods.md).

**Worked example 218.** For a buck at $D = 0.5$ with $V_{in} = 12\ \text{V}$, the DC duty-to-output gain is $G_{vd}(0) = V_{in} = 12\ \text{V}$, and the line-to-output gain is $D = 0.5$. A $1\%$ input ripple produces a $0.5\%$ output ripple at low frequency.

## Input and output impedance

The input impedance of a converter is $Z_{in} = \hat v_{in}/\hat i_{in}$. A closed-loop constant-power load has a negative incremental input impedance, because its input current rises as its input voltage falls:

$$
Z_{in} = \frac{V_{in}^2}{P} \quad\text{(magnitude, with negative sign for a constant-power load)}
$$

**Worked example 219.** A $48\ \text{V}$ input supplies a $100\ \text{W}$ constant-power load. Its incremental impedance is $-48^2/100 = -23\ \Omega$. A source with a $2\ \Omega$ output impedance may or may not stabilize it, which is the subject of the impedance-based method below.

The output impedance $Z_o = \hat v_o/\hat i_o$ sets how far the output voltage moves under a load step, as covered in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md).

## Pole-zero analysis

**Worked example 220.** The ESR of an output capacitor adds a zero at $f_{ESR} = 1/(2\pi R_{ESR}C)$. For $C = 100\ \mu\text{F}$ and $R_{ESR} = 20\ \text{m}\Omega$, $f_{ESR} = 1/(2\pi\cdot0.02\cdot10^{-4}) \approx 79.6\ \text{kHz}$. Above this frequency the ESR dominates the capacitor's impedance and adds phase lead, which is why a capacitor's ESR can help stability in voltage-mode loops.

A transfer function's poles set its dynamics, and its zeros shape the gain and phase. A buck has a double pole at the LC resonance, and an ESR zero. A boost or flyback in continuous conduction has a right-half-plane zero.

## Right-half-plane zeros

A right-half-plane (RHP) zero adds phase lag, not lead. It limits the crossover frequency, because the loop gain must fall below 0 dB before the RHP zero's phase lag becomes too large.

For a boost in continuous conduction, the RHP zero is at

$$
\omega_{rhp} = \frac{R(1-D)^2}{L}\ \text{rad/s}, \qquad f_{rhp} = \frac{\omega_{rhp}}{2\pi}
$$

**Worked example 221.** A boost with $R = 10\ \Omega$, $D = 0.5$, and $L = 10\ \mu\text{H}$:

$$
\omega_{rhp} = \frac{10\cdot0.25}{10^{-5}} = 2.5\times10^{5}\ \text{rad/s}, \qquad f_{rhp} \approx 39.8\ \text{kHz}
$$

A crossover near $40$ kHz would suffer large phase lag from the RHP zero. Design the crossover well below $f_{rhp}$, typically at one fifth or less.

## Continuous-time and discrete-time models

A continuous pole $s$ corresponds to a discrete pole $z = e^{sT_s}$ for sampling period $T_s$. **Worked example 490.** A pole at $s = -1000\ \text{rad/s}$ with $T_s = 1\ \text{ms}$ gives $z = e^{-1} = 0.368$. The discrete model therefore keeps the same stability, but its frequency response bends near the Nyquist frequency $1/(2T_s)$.

A continuous-time model uses $s$ as its variable, and a discrete-time model uses $z$ with a sample period $T_s$. A digital controller samples the output, so its loop is a discrete-time system even if the plant is continuous.

## Nonlinear and large-signal models

**Worked example 222.** A buck with a $5\ \text{A}$ current limit that is asked to supply $6\ \text{A}$ cannot hold its output. The output sags until the average current equals the limit, and the large-signal model predicts that sag. A small-signal model linearized at the $6\ \text{A}$ point would not show the limit at all.

Large-signal models capture the behavior far from the operating point: current limit, saturation of the magnetic component, and mode changes between CCM and DCM. Use them to check startup, load steps, and faults, which small-signal models cannot predict.

## Sampled-data modeling

A digital controller holds its output constant for one sample period. This zero-order hold adds an equivalent delay of about $T_s/2$ at low frequency, which gives a phase lag of

$$
\phi \approx 360^\circ\cdot f_c\cdot\frac{T_s}{2}
$$

**Worked example 223.** With $T_s = 2\ \mu\text{s}$ and $f_c = 50\ \text{kHz}$, the lag is $360\cdot5\times10^{4}\cdot10^{-6} = 18^\circ$. This adds to the computation and PWM delays covered in [Digital power control](digital-power-control.md).

## Impedance-based stability

When one converter feeds another, the two can interact and oscillate even when each is stable alone. Middlebrook's criterion says the system is stable when the source output impedance is much smaller than the load input impedance at every frequency:

$$
|Z_{o,source}(j\omega)| < |Z_{in,load}(j\omega)|
$$

The ratio of the two, the minimum-over-frequency of $|Z_{in}|/|Z_o|$, is the stability margin. A margin of about $3$ to $10$ is a common target.

**Worked example 224.** A source's output impedance peaks at $2\ \Omega$, and a constant-power load's $|Z_{in}|$ is at least $23\ \Omega$ (from worked example 219). The ratio is $23/2 = 11.5$. The system passes the criterion with margin.

## Practice problems

**Problem 1.** A buck has $D = 0.25$ and $V_{in} = 20\ \text{V}$. Find the DC duty-to-output gain and the line-to-output gain.

??? success "Solution"
    $G_{vd}(0) = V_{in} = 20\ \text{V}$. $G_{vg}(0) = D = 0.25$.

**Problem 2.** A $24\ \text{V}$ input feeds a $60\ \text{W}$ constant-power load. Find the incremental input impedance.

??? success "Solution"
    $Z_{in} = -24^2/60 = -9.6\ \Omega$.

**Problem 3.** A boost runs with $R = 20\ \Omega$, $D = 0.6$, and $L = 22\ \mu\text{H}$. Find the RHP zero frequency and the maximum crossover at one fifth of it.

??? success "Solution"
    $\omega_{rhp} = 20\cdot0.16/(22\times10^{-6}) = 1.45\times10^{5}\ \text{rad/s}$, so $f_{rhp} = 23.1\ \text{kHz}$.

    Maximum crossover: $23.1/5 = 4.6\ \text{kHz}$.

**Problem 4.** A sampled loop at $T_s = 5\ \mu\text{s}$ has a target crossover of $20\ \text{kHz}$. Find the zero-order-hold phase lag.

??? success "Solution"
    $\phi = 180\cdot20\times10^3\cdot5\times10^{-6} = 18^\circ$.

    An $18^\circ$ loss is significant in a $60^\circ$ phase-margin design, so check the full digital delay, not only the hold.

## Checkpoint

Average the state equations of a converter, linearize them, and derive the duty-to-output gain at DC. Compute the RHP zero of a boost, and apply Middlebrook's criterion to a source and load pair.
