# Nonlinear dynamics and converter stability

A converter is nonlinear. Its small-signal model predicts stability near one operating point, but a large disturbance, a constant-power load, or a change of mode can make a stable design oscillate or fail. This page covers the tools used to analyze that behavior: bifurcations, period-doubling, Floquet analysis, Lyapunov stability, limit cycles, and impedance criteria for interacting converters.

## Nonlinear converter dynamics

**Worked example 566.** A period-doubling at a $2\ \text{kHz}$ switching rate makes the orbit repeat every two switching periods. The output then shows a $1\ \text{kHz}$ subharmonic, which appears as ripple at half the switching frequency and is the usual signature of this instability on a spectrum analyzer.

A converter's switching creates an implicit nonlinear map. Sampling the state once per switching period gives a discrete map $x_{n+1} = F(x_n)$. Its fixed point is the steady state, and its stability is set by the eigenvalues of the Jacobian of $F$ at that point.

## Limit cycles and subharmonic oscillations

A limit cycle is a periodic steady state that the system returns to after small disturbances. A subharmonic oscillation is a limit cycle whose period is a multiple of the switching period, which is the usual failure of peak current mode above $50\%$ duty. Slope compensation, covered in [Feedback control methods](../level-5/feedback-control-methods.md), removes it by moving the eigenvalue back inside the unit circle.

## Floquet analysis

For a periodic system with period $T$, the monodromy matrix $M$ maps the state over one period. Its eigenvalues, the Floquet multipliers $\lambda$, decide stability:

- $|\lambda| < 1$ for all multipliers: stable.
- A multiplier crossing $\lambda = +1$: a saddle-node or transcritical bifurcation.
- A multiplier crossing $\lambda = -1$: a period-doubling (flip) bifurcation, the usual first step to subharmonic and chaotic behavior.

**Worked example 418.** A measured multiplier of $-1.05$ lies outside the unit circle, so the period-one orbit is unstable and the converter will period-double. A multiplier of $-0.90$ is stable, with margin $0.10$ from the boundary.

## Period-doubling and bifurcation

**Worked example 419.** A gain sweep shows a stable period-one orbit up to a gain of $2.0$, where the Floquet multiplier crosses $-1$. Above that gain the orbit period-doubles to period two. The sweep locates the bifurcation, and the design keeps the gain well below it.

As a parameter such as the gain or the duty cycle increases, the fixed point can lose stability through a bifurcation. Period-doubling produces a period-2 orbit, then period-4, and so on, which ends in chaos. Bifurcation diagrams plot the steady-state values against the parameter, and they show where the converter leaves the safe operating range.

## Chaotic converter behavior

**Worked example 420.** A positive largest Lyapunov exponent of $0.3$ per switching period means nearby trajectories separate by $e^{0.3} = 1.35$ per period. Small differences in initial conditions grow quickly, which is the signature of chaos and the reason the operating point must stay well inside the stable region.

A chaotic converter has a bounded, aperiodic response that is sensitive to initial conditions. Chaos in a converter shows as irregular subharmonic content in the output and the inductor current. It is not an acceptable operating mode, and the design should keep the parameter range well inside the stable region.

## Lyapunov stability

A Lyapunov function $V(x) > 0$ decreases along the system's trajectory. For a scalar example with $\dot x = -ax$ and $V = x^2$:

$$
\dot V = 2x\dot x = -2a x^2 < 0 \quad \text{for } a > 0
$$

so the origin is stable. For converters, Lyapunov functions built from energy, such as $V = \tfrac{1}{2}Li^2 + \tfrac{1}{2}Cv^2$, give a stability argument for the large-signal behavior that small-signal models cannot provide.

## Sampled-data stability

A discrete pole $z$ is stable when $|z| < 1$. A continuous pole $s$ maps to $z = e^{sT_s}$ under sampling. **Worked example 489.** A stable continuous pole at $s = -1000\ \text{rad/s}$, sampled at $T_s = 1\ \text{ms}$, maps to $z = e^{-1} = 0.37$, which is inside the unit circle. Sampling keeps a stable pole stable, but the computation delay and the controller's own discrete poles can still push the loop outside the circle.

A digital loop is stable when its discrete poles lie inside the unit circle, $|z| < 1$. The sampled-data stability limit is set by the sampling delay, as in [Digital power control](../level-5/digital-power-control.md).

## Large-signal stability

**Worked example 421.** A $12\ \text{V}$ converter with a $0.2\ \Omega$ output impedance sees a load step from $10$ to $20\ \text{A}$. The output falls by $0.2\cdot10 = 2\ \text{V}$ from the step. The large-signal check confirms that the converter recovers within the required time and that the current limit is not reached during the step.

Large-signal stability concerns disturbances that take the system far from its operating point, such as a load step that saturates the current limit. Check it by simulation over the full range, because small-signal margins do not guarantee it.

## Constant-power-load instability

A constant-power load draws more current when its voltage falls. Its incremental input impedance is negative:

$$
Z_{in} = -\frac{V^2}{P}
$$

A source with output impedance $Z_o$ is stable with this load only when $|Z_o| < |Z_{in}|$ at every frequency.

**Worked example 422.** A $48\ \text{V}$ bus feeds a $100\ \text{W}$ constant-power load, so $|Z_{in}| = 48^2/100 = 23\ \Omega$. A source output impedance of $2\ \Omega$ gives a ratio of $11.5$, so the pair is stable with margin.

## Converter interaction stability and Middlebrook criteria

**Worked example 423.** A source with $|Z_o| = 0.5\ \Omega$ and a load with $|Z_{in}| = 4\ \Omega$ give a ratio of $8$ at the frequency of the worst peak. The criterion holds with a large margin. Check the ratio across the whole frequency range, because the worst case is often at a resonance rather than at DC.

Middlebrook's criterion, covered in [Converter modeling and stability](../level-5/modeling-and-stability.md), applies to two interconnected converters. For a cascade, the source output impedance must be smaller than the load input impedance at all frequencies. The same check applies at each interface in a multi-converter system.

## Cascaded and multi-converter system stability

**Worked example 424.** In a three-converter chain there are two interfaces. If the first has an impedance ratio of $8$ and the second $5$, both pass the criterion. If the second were $0.8$, the chain would fail at that interface even though each converter is stable alone.

In a chain of converters, each interface must pass the impedance test. A converter stable alone can destabilize a chain when it sits on a bus shared with another converter. Build a model of the whole bus, not one converter at a time.

## Bifurcation theory

A bifurcation is a qualitative change in steady-state behavior as a parameter crosses a critical value. For the map $x_{n+1} = r\,x_n(1-x_n)$, the fixed point $x^* = 1 - 1/r$ has multiplier $2 - r$. The multiplier reaches $-1$ at $r = 3$, where the fixed point gives way to a period-two orbit.

**Worked example 468.** At $r = 2.8$ the multiplier is $-0.8$, so the fixed point is stable. At $r = 3.2$ it is $-1.2$, outside the unit circle, and the orbit period-doubles. The bifurcation lies between those two values.

## Negative incremental impedance

A constant-power load holds $P = VI$ constant. Differentiating gives $I\,dV + V\,dI = 0$, so the incremental conductance is $dI/dV = -I/V = -P/V^2$. The incremental impedance is $dV/dI = -V^2/P$, which is negative. When the input voltage drops, the load draws more current, which drops the input voltage further. That positive feedback is the root of constant-power-load instability.

A constant-power load presents $Z_{in} = -V^2/P$ to its source.

**Worked example 469.** A $48\ \text{V}$ input feeding a $100\ \text{W}$ constant-power load presents $-48^2/100 = -23\ \Omega$.

## Cascaded converter stability

A cascade is checked interface by interface. Each interface needs its own source and load impedances, and a change in one converter can move the impedance seen at another. **Worked example 516.** If the first converter's output impedance rises from $0.5$ to $2\ \Omega$ through a control change, the ratio at the next interface falls from $8$ to $2$, so the margin shrinks even though the converter is still stable alone.

In a chain of converters, every interface must satisfy the impedance criterion.

**Worked example 470.** An interface with $|Z_o| = 0.5\ \Omega$ and $|Z_{in}| = 4\ \Omega$ has a ratio of $8$, so it passes. The other interfaces in the chain need the same check.

## Practice problems

**Problem 1.** A Floquet multiplier is $-0.97$. Is the period-one orbit stable? What bifurcation is approaching?

??? success "Solution"
    $|\lambda| = 0.97 < 1$, so it is stable, but it is close to the boundary at $\lambda = -1$. A small parameter change can cross it, causing period doubling.

**Problem 2.** A $250\ \text{W}$ constant-power load runs from a $24\ \text{V}$ bus. Find its input impedance. If the source output impedance is $0.5\ \Omega$, is the interface stable?

??? success "Solution"
    $Z_{in} = -24^2/250 = -2.3\ \Omega$, so $|Z_{in}| = 2.3\ \Omega$. The ratio is $2.3/0.5 = 4.6$. Stable, with margin above 1.

**Problem 3.** A scalar system $\dot x = -3x + u$ is stabilized by feedback $u = -1\cdot x$. Find the closed-loop decay rate.

??? success "Solution"
    $\dot x = -4x$, so the state decays as $e^{-4t}$. The time constant is $0.25\ \text{s}$.

## Checkpoint

Compute the Floquet multipliers of a sampled model, identify the bifurcation that a crossing indicates, and check a constant-power interface with the impedance criterion.
