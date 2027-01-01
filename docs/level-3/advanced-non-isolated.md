# Advanced non-isolated DC-DC converters

The buck, boost, and buck-boost converters cover most needs. The topologies on this page solve specific problems: a non-inverting output from a wide input range, continuous input or output current, very high voltage ratios, lower ripple, and bidirectional power flow. Each one is derived from the same two rules, volt-second balance and charge balance, as on the [buck, boost, and buck-boost](buck-boost-families.md) page.

## SEPIC

The single-ended primary-inductance converter (SEPIC) gives a non-inverting output that can be higher or lower than the input. It uses two inductors and a coupling capacitor $C_1$ between them.

$$
V_{out} = V_{in}\,\frac{D}{1-D}
$$

Its input current is continuous, which lowers input ripple. Its coupling capacitor carries the full load current pulses, so that capacitor needs a high ripple-current rating.

**Worked example 137.** A SEPIC takes $3.3\ \text{V}$ with $D = 0.6$:

$$
V_{out} = 3.3\cdot0.6/0.4 = 4.95\ \text{V}
$$

## Ćuk converter

The Ćuk converter uses an energy-transfer capacitor between two inductors. It gives an inverting output with continuous input and output current:

$$
V_{out} = -V_{in}\,\frac{D}{1-D}
$$

The energy-transfer capacitor carries the full inductor energy each cycle, so its ripple current is high. Its output filter can be small because the output current is continuous.

**Worked example 138.** A Ćuk takes $12\ \text{V}$ with $D = 0.4$: $V_{out} = -12\cdot0.4/0.6 = -8\ \text{V}$.

## Zeta converter

A zeta converter is a non-inverting buck-boost with an inductor-capacitor-inductor arrangement. Its conversion ratio matches the SEPIC:

$$
V_{out} = V_{in}\,\frac{D}{1-D}
$$

It has a continuous output current and a pulsating input current. It is less common than the SEPIC in industry, but the same design reasoning applies.

**Worked example 139.** A zeta takes $12\ \text{V}$ with $D = 0.7$: $V_{out} = 12\cdot0.7/0.3 = 28\ \text{V}$.

## Four-switch buck-boost

A four-switch buck-boost uses a full H-bridge on the input and output. It operates as a buck when the input is higher than the output, as a boost when the input is lower, and as a buck-boost in between. Its output is non-inverting, and transitions between modes are smooth because no mode switch is needed. Its cost is four switches, each with its gate driver.

In buck-boost mode, the conversion ratio is the same as the SEPIC's, $V_{out} = V_{in}D/(1-D)$, with $D$ the duty cycle in that mode.

## Interleaved buck and boost

Interleaving runs $N$ phases with equal phase offsets, as covered in [Modulation techniques](../level-4/modulation-techniques.md). For two interleaved buck phases, the output ripple relative to a single phase depends on duty cycle:

$$
\frac{\Delta I_{out}}{\Delta I_{L,single}} = |1 - 2D| \qquad (D < 0.5 \text{ shown})
$$

At $D = 0.5$ the ripple cancels, and at $D$ near $0$ or $1$ it approaches the single-phase value.

**Worked example 140.** For a two-phase buck at $D = 0.3$, the output ripple is $|1 - 0.6| = 0.4$ of a single phase's output ripple. The output capacitor sees 40% of the single-phase ripple.

## Multiphase converters

**Worked example 505.** A $30\ \text{A}$ load shared by three phases gives $10\ \text{A}$ per phase. Each phase device with $R_{DS(on)} = 10\ \text{m}\Omega$ dissipates $10^2\cdot0.010 = 1\ \text{W}$, so the three-phase total is $3\ \text{W}$. The same load on one phase gives $30^2\cdot0.010 = 9\ \text{W}$, so splitting the current cuts conduction loss to one third.

A multiphase converter has $N > 2$ phases. Each phase carries $I_{out}/N$ in steady state, which reduces conduction loss per inductor and spreads the heat. Current sharing requires matched phase timing and a current-sense signal per phase. Mismatch causes one phase to carry more current, so current balancing is a control requirement, not just a layout issue.

## Coupled-inductor converters

A coupled-inductor converter places two windings on one core with a turns ratio $n$. Coupling lets the converter reach a higher voltage gain at a lower duty cycle than a plain boost, and it can reduce the ripple in each winding. Its gain depends on the turns ratio and the leakage inductance, so derive it from volt-second balance in each winding rather than from a fixed formula. Leakage energy must be clamped, as in [Snubbers and clamps](../level-4/snubbers-and-clamps.md).

## Switched-capacitor converters

A switched-capacitor converter moves charge through capacitors, using switches to reconfigure them. It needs no inductor for energy storage, so it is small and has high power density.

The ideal conversion ratio is set by the topology. A 2:1 step-down with equal capacitors gives $V_{out} = V_{in}/2$ at no load. Under load, the output impedance depends on the switching frequency and the flying-capacitor value, and is roughly inversely proportional to $f_{sw}C_{fly}$ in the slow-switching limit. Charge-sharing loss at each switching event means efficiency depends on switching frequency.

**Worked example 141.** A 2:1 switched-capacitor takes $12\ \text{V}$ and delivers $6\ \text{V}$ at no load. At $1\ \text{A}$ load the output drops because of its output impedance, so it needs a regulator or a feedback loop if the output must hold within a tight tolerance.

## Hybrid switched-capacitor converters

A hybrid converter combines a switched-capacitor stage with an inductor-based stage. The capacitor stage sets the large voltage ratio at high efficiency, and the inductor stage regulates the output. This split lets each stage work near its best operating point.

**Worked example 142.** A $48\ \text{V}$ input feeds an ideal 2:1 switched-capacitor stage, which gives $24\ \text{V}$ at no load. A buck stage then regulates $12\ \text{V}$ at duty cycle $D = 12/24 = 0.5$. The overall ratio is $0.25$, and the buck's switches see only $24\ \text{V}$, not $48\ \text{V}$, which is the reason for the split.

## High-conversion-ratio converters

A single boost stage becomes inefficient at very high ratios, because its duty cycle approaches 1 and the switches and inductor carry high peak current. Cascading two converters multiplies their gains:

$$
\frac{V_{out}}{V_{in}} = \frac{1}{(1-D_1)(1-D_2)}
$$

**Worked example 143.** Two cascaded boosts, each with $D = 0.5$, give a total gain of $1/(0.5 \cdot 0.5) = 4$. A $5\ \text{V}$ input becomes $20\ \text{V}$. Two moderate-duty stages usually beat one stage at $D = 0.8$ for efficiency, but the cascade adds a stage, its losses, and its control loop.

## Bidirectional DC-DC converters

**Worked example 144.** A $48\ \text{V}$ battery charged at $2\ \text{kW}$ carries $2000/48 = 41.7\ \text{A}$. When power reverses and the battery discharges into the bus, the same current flows the other way, so the converter's current rating must cover both directions.

A bidirectional converter uses the same topology in both directions. A synchronous buck that steps a bus down to a battery also steps the battery's voltage up to the bus when power flows back. Battery charging and regenerative energy recovery depend on this capability. Control must switch smoothly between the two modes, and the converter's loss and current limits must hold in both.

## Operating modes: CCM, DCM, and BCM

**Worked example 145.** In a boost operating in boundary conduction mode, the on-time is $t_{on} = L I_{pk}/V_{in}$ and the off-time is $t_{off} = L I_{pk}/(V_{out} - V_{in})$. With $L = 10\ \mu\text{H}$, $I_{pk} = 2\ \text{A}$, $V_{in} = 5\ \text{V}$, and $V_{out} = 12\ \text{V}$: $t_{on} = 4\ \mu\text{s}$, $t_{off} = 2.86\ \mu\text{s}$, and $f = 1/6.86\ \mu\text{s} \approx 146\ \text{kHz}$. The frequency rises and falls with the load, as the boundary mode requires.

| Mode | Inductor current | Character |
|---|---|---|
| CCM (continuous conduction) | Never reaches zero | Ideal ratio holds, lowest peak current for a given load |
| DCM (discontinuous conduction) | Reaches zero each cycle | Conversion ratio depends on load; light-load efficiency can be good |
| BCM (boundary conduction) | Reaches zero at the end of each cycle | Variable frequency; used in PFC and high-efficiency adapters |

The boundary is the critical inductance, covered in the [buck, boost, and buck-boost](buck-boost-families.md) page. DCM's conversion ratio is load-dependent, so closed-loop control must track it.

## Volt-second and charge balance

**Worked example 146.** An inductor sees $+10\ \text{V}$ for $DT$ and $-5\ \text{V}$ for $(1-D)T$. Volt-second balance gives $10D = 5(1-D)$, so $D = 1/3$.

Volt-second balance fixes the inductor and transformer behavior, and charge balance fixes the capacitor current. Both must hold in steady state. A transient that breaks them, such as a step load, starts a transient that the loop must settle.

## Load transients

When load current steps, the output capacitor supplies the difference until the inductor current catches up. The output voltage droop is approximately

$$
\Delta V \approx \frac{\Delta I\cdot \Delta t}{C}
$$

where $\Delta t$ is the time until the loop responds. Faster control (higher crossover) or more output capacitance reduces the droop.

**Worked example 147.** A $5\ \text{A}$ load step with a $2\ \mu\text{s}$ response time and $100\ \mu\text{F}$ of output capacitance gives $\Delta V \approx 5\cdot2\times10^{-6}/100\times10^{-6} = 0.1\ \text{V}$.

## Start-up behavior

**Worked example 148.** Soft-starting a $100\ \mu\text{F}$ output capacitor to $5\ \text{V}$ over $10\ \text{ms}$ needs a charging current of $I = C\,dV/dt = 100\times10^{-6}\cdot500 = 0.05\ \text{A}$ with no load. A load adds to that current, so the ramp must be sized for the load present at start-up.

At start-up, the output capacitor is discharged and the inductor current can overshoot. A soft start ramps the reference or the duty cycle, so the inductor current and the capacitor charge current stay within limits. Check that the start-up ramp does not saturate the magnetics or exceed the switch current rating, and that the converter starts into a pre-biased output without sinking current.

## Efficiency optimization

Efficiency optimization trades the loss terms in the [loss budget](../level-4/magnetics-and-losses.md):

- **Light load:** switch to DCM, PFM, or pulse skipping to cut switching loss.
- **Heavy load:** use interleaving to reduce conduction loss in each phase and ripple in the output.
- **Device choice:** a lower $R_{DS(on)}$ raises gate charge, so the best device depends on the operating point.
- **Frequency:** a lower switching frequency reduces switching loss and raises magnetic size.

## Practice problems

**Problem 1.** A SEPIC runs from a $5\ \text{V}$ input with $D = 0.5$. Find the output. Then find the duty cycle needed for $9\ \text{V}$.

??? success "Solution"
    $V_{out} = 5\cdot0.5/0.5 = 5\ \text{V}$.

    For $9\ \text{V}$: $D/(1-D) = 9/5 = 1.8$, so $D = 1.8/2.8 = 0.643$.

**Problem 2.** A Ćuk converter from $24\ \text{V}$ must deliver $-12\ \text{V}$. Find $D$.

??? success "Solution"
    $-12 = -24 D/(1-D)$, so $D/(1-D) = 0.5$ and $D = 0.333$.

**Problem 3.** A two-phase interleaved buck runs at $D = 0.45$. Find the ripple ratio and the output ripple if a single phase gives $0.8\ \text{A}$ peak-to-peak.

??? success "Solution"
    Ratio: $|1 - 2(0.45)| = 0.1$.

    Output ripple: $0.1\cdot0.8 = 0.08\ \text{A}$ peak-to-peak. The ripple cancellation makes the output capacitor's job much easier at this duty.

**Problem 4.** A three-phase interleaved converter delivers $30\ \text{A}$ total. Find the current per phase, and the loss per phase if each phase's conduction loss is $I^2R$ with $R = 10\ \text{m}\Omega$. Compare with a single phase carrying all $30\ \text{A}$.

??? success "Solution"
    Per phase: $30/3 = 10\ \text{A}$. Loss per phase: $10^2\cdot0.01 = 1\ \text{W}$, for $3\ \text{W}$ total.

    Single phase: $30^2\cdot0.01 = 9\ \text{W}$. Splitting the current cuts conduction loss to one third, because loss scales with the square of the current in each device.

**Problem 5.** A 3:1 switched-capacitor converter takes $15\ \text{V}$. Find the ideal no-load output.

??? success "Solution"
    $V_{out} = 15/3 = 5\ \text{V}$.

## Checkpoint

Choose a non-isolated topology for a stated input range, output polarity, and ripple target. Derive the conversion ratio from volt-second balance, and compute the load-step droop from the output capacitance and loop response time.
