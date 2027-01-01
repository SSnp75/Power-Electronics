# Feedback control methods

The modeling page gives the plant. This page covers the controllers built on it: open and closed loops, voltage-mode, peak, average, and valley current-mode, hysteretic control, PID and the Type I, II, and III compensators, feedforward, cascaded loops, and transient optimization.

## Open-loop and closed-loop control

In open loop, the output is set by the command with no feedback, so load and line changes move the output. In closed loop, the controller measures the output and corrects the error.

For a loop gain $T(s)$, the closed-loop response to a disturbance is reduced by the factor $1/(1 + T)$. At DC, a loop gain of $100$ reduces a disturbance by $1/101$, or about $1\%$ of its open-loop effect.

## Voltage-mode control

**Worked example 208.** A voltage-mode PWM compares a control voltage with a $2\ \text{V}$ ramp, so $D = V_c/2$. At $V_c = 1.0\ \text{V}$, $D = 0.5$. A $10\%$ rise in $V_c$ to $1.1\ \text{V}$ gives $D = 0.55$, a $10\%$ rise in duty.

Voltage-mode control compares the output voltage with a reference and sets the duty cycle through a PWM comparator and a ramp. The plant has an LC double pole, so the compensator must supply phase lead near crossover. It is simple, but the loop gain depends on input voltage, which requires line feedforward for good line regulation.

## Peak current-mode control

Peak current-mode control adds an inner loop. The inductor current, sensed each cycle, is compared with a control voltage set by the outer loop. When the current reaches the limit, the switch turns off. The inner loop turns the LC double pole into a single pole at the load, which makes the outer loop simpler to compensate. It also gives cycle-by-cycle current limiting.

Its weakness is subharmonic oscillation at duty cycles above $50\%$. Adding a slope-compensation ramp removes it.

**Slope-compensation rule.** Stability for $D > 0.5$ needs the added ramp slope $m_c$ to be at least half the inductor's down-slope $m_2$:

$$
m_c \ge \tfrac{1}{2}m_2, \qquad m_2 = \frac{V_{out}}{L}\cdot R_{sense}\ \text{(in volts per second at the sense resistor)}
$$

**Worked example 209.** A buck with $V_{out} = 5\ \text{V}$, $L = 10\ \mu\text{H}$, and $R_{sense} = 0.05\ \Omega$ has a down-slope of $m_2 = (5/10^{-5})\cdot0.05 = 25\ \text{mV/}\mu\text{s}$. The ramp must be at least $12.5\ \text{mV/}\mu\text{s}$.

## Average current-mode control

**Worked example 210.** At $f_{sw} = 500\ \text{kHz}$, a current-loop crossover of $f_{sw}/10 = 50\ \text{kHz}$ is a common ceiling, which leaves room for sampling and the PWM delay. A crossover at $150\ \text{kHz}$ would sit at the edge of the switching band and lose phase margin.

Average current-mode control measures the average inductor current with a sense amplifier and regulates it through an error amplifier. No peak-to-average error remains, and subharmonic oscillation does not arise in the same way. The loop bandwidth is set by the current loop and the outer voltage loop, and the design needs a well-designed current sense with bandwidth well above the loop crossover.

## Valley current-mode control

**Worked example 211.** The switch turns on when the valley current falls to the control level $I_c = 2.0\ \text{A}$. With a ripple of $\Delta I = 1.0\ \text{A}$, the current peaks at $2.0 + 1.0 = 3.0\ \text{A}$, and the average inductor current is about $I_c + \Delta I/2 = 2.5\ \text{A}$.

Valley current-mode control samples the current at the valley of the ripple, and the switch turns on when the current falls to the control level. Its limitation is the maximum duty cycle, which is set by the current at the valley. It suits converters that operate at low duty cycle.

## Hysteretic control

A hysteretic controller switches whenever the output or current crosses a band around its reference. It responds almost instantly, because it has no compensator. The switching frequency varies with the load, line, and band, and the output ripple is set by the band.

For a buck with output ripple band $\pm h$ on the output voltage, the ripple is approximately the band width, $2h$. The trade-off is variable frequency, which makes EMI filtering harder.

## PID control

A PID controller forms its output from the error $e$:

$$
u(t) = K_p\, e(t) + K_i\int e(t)\,dt + K_d\frac{de(t)}{dt}
$$

The proportional term sets the gain, the integral term removes steady-state error, and the derivative term adds phase lead. In power converters, the derivative term amplifies switching noise, so most converter loops use a PI or a lead-lag (Type II or III) network rather than a full PID.

## Type I, Type II, and Type III compensators

These are the standard analog compensator forms for a voltage-mode loop.

- **Type I:** an integrator only, $G_c(s) = K/s$. It gives high DC gain and $-90^\circ$ of phase. It suits a plant with little phase lag near crossover.
- **Type II:** an integrator, one zero, and one pole at high frequency, $G_c(s) = K(1 + s/\omega_z)/[s(1 + s/\omega_p)]$. It adds up to about $90^\circ$ of phase near crossover, which suits a current-mode loop or a voltage-mode loop with a low-ESR output.
- **Type III:** an integrator, two zeros, and two poles. It adds up to about $180^\circ$ of phase near crossover, which a voltage-mode loop with the LC double pole needs.

**Placement rule.** Put the Type II zero below crossover, and the pole above it, at a frequency that attenuates switching noise.

**Worked example 212.** A Type II compensator with $\omega_z = 2\pi\cdot5\ \text{kHz}$ and $\omega_p = 2\pi\cdot100\ \text{kHz}$ places crossover at $f_c = 30\ \text{kHz}$. At $30\ \text{kHz}$ the zero adds about $\arctan(30/5) = 80.5^\circ$ of phase lead, and the pole costs $\arctan(30/100) = 16.7^\circ$. The net boost is about $64^\circ$, which is the phase margin budget before the plant's own lag.

## Load-transient optimization

**Worked example 551.** The response time of a loop scales roughly as $1/(2\pi f_c)$. A crossover of $10\ \text{kHz}$ gives about $16\ \mu\text{s}$, and $20\ \text{kHz}$ gives about $8\ \mu\text{s}$. With the same step and capacitance, the droop is halved by doubling the crossover.

Load transients come from the output capacitor's response and the loop's response time. The droop is approximately $\Delta V \approx \Delta I\,\Delta t / C$, as in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md). Three levers reduce it:

1. Raise the crossover, which shortens $\Delta t$.
2. Increase the output capacitance.
3. Use feedforward or a faster control mode.

## Feedforward control

Feedforward adjusts the control from a measured disturbance, before the output responds. Line feedforward is the common example. For a buck in voltage mode, setting the duty cycle as $d = V_{ref}/V_{in}$ cancels most of the input-voltage effect on the output, so the loop only corrects the residual error.

**Worked example 213.** A buck must hold $5\ \text{V}$ with $V_{in}$ between $9$ and $15\ \text{V}$. Feedforward sets $d$ from $5/V_{in}$, which ranges from $0.33$ at $15\ \text{V}$ to $0.56$ at $9\ \text{V}$. The loop then corrects only the remaining error.

## Cascaded control loops

**Worked example 214.** An outer voltage loop at $5\ \text{kHz}$ with an inner current loop at $50\ \text{kHz}$ has a bandwidth ratio of $10$, which meets the rule of five. If the inner loop were moved to $15\ \text{kHz}$, the ratio would drop to $3$, and the two loops would interact.

A cascaded loop nests an inner loop inside an outer loop. A common example is a voltage outer loop feeding a current inner loop, as in peak or average current-mode control. The inner loop must be much faster than the outer, typically at least five times faster, so that the two loops do not interact.

## Open-loop control and Type I compensators

**Worked example 215.** A Type I compensator $K/s$ contributes $-90^\circ$ of phase at every frequency. A plant that already has $-90^\circ$ at crossover gives a total of $-180^\circ$, which leaves zero phase margin. The Type I compensator therefore suits plants whose lag near crossover is small.

Open-loop control sets the duty cycle from a table or a feedforward formula and never measures the output. It is fast and simple, and it suits a converter whose load and input are nearly constant. Its error depends entirely on the plant's repeatability. A Type I compensator, the integrator described above, is the simplest closed-loop option and is used when the plant's phase lag near crossover is small.

## Practice problems

**Problem 1.** A peak current-mode buck has $V_{out} = 3.3\ \text{V}$, $L = 4.7\ \mu\text{H}$, and $R_{sense} = 0.02\ \Omega$. Find the down-slope and the minimum slope-compensation ramp.

??? success "Solution"
    Down-slope: $(3.3/4.7\times10^{-6})\cdot0.02 = 14.0\ \text{mV/}\mu\text{s}$.

    Minimum ramp: $7.0\ \text{mV/}\mu\text{s}$.

**Problem 2.** A Type II compensator has $f_z = 2\ \text{kHz}$ and $f_p = 80\ \text{kHz}$, and crossover is $20\ \text{kHz}$. Find the phase boost at crossover.

??? success "Solution"
    Zero lead: $\arctan(20/2) = 84.3^\circ$. Pole lag: $\arctan(20/80) = 14.0^\circ$.

    Net boost: $70.3^\circ$.

**Problem 3.** A converter's loop gain at DC is $200$. Find the residual error factor for a disturbance.

??? success "Solution"
    $1/(1 + 200) = 0.005$, or $0.5\%$ of the open-loop disturbance.

**Problem 4.** An inner current loop crosses at $50\ \text{kHz}$. Find the largest outer-loop crossover that keeps a fivefold separation.

??? success "Solution"
    $50/5 = 10\ \text{kHz}$.

## Checkpoint

Derive the slope-compensation requirement for peak current mode, and compute the phase boost of a Type II compensator at a chosen crossover. Explain why a cascaded loop needs a faster inner loop.
