# Advanced protection, diagnostics, and prognostics

Protection stops a fault from causing damage. Diagnostics identify which part has failed and why. Prognostics predict when a part will fail. This page covers fault detection and isolation, diagnosis of switch and gate-driver faults, detection of degradation in capacitors, inductors, and transformers, thermal runaway prevention, remaining useful life, and fault-tolerant control.

## Fault detection and isolation

A residual compares a measurement with its model prediction: $r = y_{meas} - y_{model}$. A fault is flagged when $|r|$ exceeds a threshold set above the normal noise and model error.

**Worked example 51.** A model predicts $12.00\ \text{V}$ at a node and the measurement is $12.30\ \text{V}$. The residual is $0.30\ \text{V}$. With a threshold of $0.10\ \text{V}$, the fault is flagged. A residual pattern across several sensors then shows which component is the likely cause.

Fault detection decides that something is wrong. Fault isolation decides which component is at fault. Detection compares a measured signal with a model or a threshold. Isolation uses the pattern of residuals across several signals to find the source.

## Semiconductor short-circuit detection

**Worked example 52.** A device tolerates a short circuit for $5\ \mu\text{s}$. Desaturation detection with a $2.8\ \mu\text{s}$ blanking time and $0.5\ \mu\text{s}$ of turn-off response acts at $3.3\ \mu\text{s}$, which is inside the $5\ \mu\text{s}$ withstand time with $1.7\ \mu\text{s}$ to spare. The diagnostic log records the trip time so that the margin can be confirmed on each event.

Short-circuit detection is the desaturation or current-limit protection covered in [Protection and functional safety](../level-6/protection-and-safety.md). A diagnostic layer adds an event log, so the cause of each trip can be reviewed.

## Open-switch fault diagnosis

**Worked example 53.** A leg should carry $5\ \text{A}$ average. One leg measures $2.5\ \text{A}$, a $50\%$ deviation. A $10\%$ threshold flags it. The deviation is the signature of an open device, because the current that should flow through that switch has no path.

An open switch stops conducting in one direction. It shows as a distortion in the output current and an offset in the average current. Compare the measured average current of each leg against its expected value, and flag a sustained deviation.

## Gate-driver fault monitoring

**Worked example 54.** The gate plateau of a driver is expected at $6\ \text{V}$. A measured plateau of $4.5\ \text{V}$ is $25\%$ low. A $10\%$ window flags the driver, which may be supplying less drive current than designed or losing its supply.

A gate driver fault shows as a slower or missing turn-on edge, or an unexpected gate voltage. Monitor the gate voltage at its plateau and at the off state. A driver whose off-state voltage rises is at risk of false turn-on.

## Capacitor degradation detection

ESR follows from the voltage step at a known current step, $ESR \approx \Delta V_{ESR}/\Delta I$. Capacitance follows from a controlled discharge at a known current, $C = I\,\Delta t/\Delta V$. **Worked example 487.** A $1\ \text{A}$ current drawn for $10\ \mu\text{s}$ drops the voltage by $0.5\ \text{V}$, so $C = 1\cdot10^{-5}/0.5 = 20\ \mu\text{F}$. Trend both values over the service life, because a slow drift in either one is the degradation signal.

Track the ESR from the ripple voltage and current: $ESR \approx \Delta V_{ESR}/\Delta I$. A rising ESR shows the aging covered in [Passive components](../level-2/passive-components.md).

## Inductor saturation detection

**Worked example 525.** When the inductance drops from $100\ \mu\text{H}$ to $60\ \mu\text{H}$ at the same voltage, $di/dt$ rises by $100/60 = 1.67$. The detector compares the measured $di/dt$ with its expected value and flags a ratio above $1.3$, so saturation is caught before the current reaches the device limit.

A saturating inductor's inductance falls, so the current rises faster for the same voltage. From $L = V\,\Delta t/\Delta I$:

**Worked example 55.** If the inductance falls by half, the current rate $di/dt = V/L$ doubles at the same voltage. Monitoring $di/dt$ against its expected value detects saturation before the current becomes dangerous.

## Transformer fault detection

**Worked example 56.** A transformer with an expected turns ratio of $10.0:1$ measures $9.6:1$. The error is $(10.0 - 9.6)/10.0 = 4\%$. A $2\%$ limit flags it. A shorted turn reduces the effective turns on one winding, which shifts the ratio this way.

A shorted turn changes the magnetizing inductance and the leakage. Monitor the magnetizing current and the turns-ratio consistency between windings. A change in either beyond its normal band flags the fault.

## Insulation fault detection

**Worked example 57.** An insulation resistance that falls from $500\ \text{k}\Omega$ to $50\ \text{k}\Omega$ over a day has dropped by a factor of ten. The trend shows a developing fault well before the $50\ \text{k}\Omega$ trip level would be reached by a sudden failure, so the monitor raises a warning on the trend, not only on the threshold.

Covered in [Protection and functional safety](../level-6/protection-and-safety.md), using the insulation resistance measurement.

## Thermal runaway prevention

Thermal runaway occurs when losses rise with temperature faster than the cooling can remove heat. The condition is $dP/dT > 1/R_{th}$. Monitor the temperature, and reduce the power limit when the temperature rises faster than expected.

**Worked example 58.** A device whose loss rises by $0.05\ \text{W/K}$ with a thermal resistance of $25\ \text{K/W}$ is at risk when $dP/dT = 0.05 > 1/25 = 0.04$. Its temperature keeps rising until the limit is reached. The margin is negative, so the design must reduce the loss or improve the cooling.

## Remaining useful life estimation

A linear degradation model predicts the time to a limit from a measured trend:

$$
t_{rem} = \frac{X_{limit} - X_{now}}{\text{rate}}
$$

**Worked example 59.** A capacitor's ESR rises from $20\ \text{m}\Omega$ to $60\ \text{m}\Omega$ at a limit, and its current value is $20\ \text{m}\Omega$ with a measured rate of $0.5\ \text{m}\Omega$ per month. The time remaining is $(60 - 20)/0.5 = 80$ months. Report the estimate with its uncertainty, which grows as the extrapolation lengthens.

## Condition-based and predictive maintenance

**Worked example 60.** A capacitor's ESR limit is $75\ \text{m}\Omega$. Condition-based maintenance schedules a replacement when the ESR reaches $80\%$ of the limit, which is $0.8\cdot75 = 60\ \text{m}\Omega$. Predictive maintenance uses the ESR trend to place that replacement in the next planned outage.

Condition-based maintenance acts when a measured condition reaches a threshold. Predictive maintenance acts on the predicted time to failure. Both need the sensors and the trend data, as described in [Advanced technologies](../level-8/advanced-technologies.md).

## Sensor redundancy and voting

Two-out-of-three (2oo3) voting takes the majority of three independent sensors. If each has reliability $R$, the voting system is reliable when at least two of three work:

$$
R_{2oo3} = 3R^2 - 2R^3
$$

**Worked example 61.** With $R = 0.9$, $R_{2oo3} = 3\cdot0.81 - 2\cdot0.729 = 0.972$. The voted result is more reliable than one sensor at $0.9$, and it tolerates one failed sensor without losing the measurement.

## Fault-tolerant converter control

**Worked example 62.** Three $50\ \text{A}$ converters share a $120\ \text{A}$ load, so each carries $40\ \text{A}$. If one fails, the two survivors can carry at most $100\ \text{A}$. The controller sheds $20\ \text{A}$ of load, or the system accepts a lower output, so that neither survivor is overloaded.

A fault-tolerant controller keeps operating after a component fails, often with reduced capability. Examples include operating a three-phase inverter with one leg open and reconfiguring a parallel converter after one unit fails.

## Graceful degradation

**Worked example 63.** Four $25\ \text{A}$ converters give $100\ \text{A}$. After one fails the system offers $75\ \text{A}$, and after a second it offers $50\ \text{A}$. Each step announces the reduced capability, so the operator can plan the repair instead of meeting an unannounced shutdown.

Graceful degradation reduces the output capability in steps as faults appear, instead of shutting down. The system announces the reduced state, so the operator can plan a repair.

## Self-diagnostic power systems

**Worked example 64.** A start-up self-test takes $20\ \text{ms}$ within a $1\ \text{s}$ boot budget, which is $2\%$ of the budget. The test must not disturb the power path, so it runs before the outputs are enabled, and its duration is checked against the budget in every release.

A self-diagnostic system runs built-in tests at startup and during operation. It checks sensors, drivers, and memory, and it logs the result. Its tests must not disturb the power path.

## Practice problems

**Problem 1.** An inductor's inductance falls from $100\ \mu\text{H}$ to $60\ \mu\text{H}$. By what factor does $di/dt$ change at the same voltage?

??? success "Solution"
    $di/dt = V/L$, so the factor is $100/60 = 1.67$.

**Problem 2.** A capacitor's ESR is $25\ \text{m}\Omega$ now, has a limit of $75\ \text{m}\Omega$, and rises at $1\ \text{m}\Omega$ per month. Find the remaining life.

??? success "Solution"
    $(75 - 25)/1 = 50$ months.

**Problem 3.** Each of three sensors has reliability $0.95$. Find the 2oo3 reliability.

??? success "Solution"
    $3\cdot0.9025 - 2\cdot0.857375 = 2.7075 - 1.71475 = 0.9928$.

## Checkpoint

Estimate a remaining useful life from a trend with a stated uncertainty, check a thermal runaway margin, and compute the reliability of a voted sensor set.
