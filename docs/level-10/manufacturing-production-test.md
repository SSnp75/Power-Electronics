# Manufacturing and production test

A design that works in the lab must also be built the same way, every time, by a production line. This page covers design for manufacturing and assembly, production test strategies, calibration of sensors, yield and process capability, and traceability.

## Design for manufacturing and assembly

**Worked example 65.** Reducing a board's part count from $120$ to $90$ removes $30$ placement operations, a reduction of $25\%$. Fewer placements also mean fewer solder joints to inspect, which lowers both the cost and the defect opportunities.

Design for manufacturing (DFM) and design for assembly (DFA) reduce defects by making the board easy to build: adequate spacing for solder and inspection, footprints that match the assembly process, panel layout that suits the reflow and wave profiles, and few part types.

## Design for test

**Worked example 66.** A board has $40$ nets, and $30$ of them have test points. Direct probing reaches $30/40 = 75\%$ of the nets, and boundary scan or a functional test must cover the remaining $25\%$. Adding test points on those nets raises the direct coverage.

Design for test (DFT) adds access for the test: test points on critical nets, boundary-scan access, and a test mode that exercises the protection and the gate drivers without the full power.

## Automated production testing

**Worked example 67.** A functional test takes $2\ \text{minutes}$ per unit, so one tester passes $30$ units per hour. A line that builds $45$ units per hour needs a second tester, since the test, not the assembly, is the bottleneck.

A production test runs a fixed sequence on each unit and records the result. Stages include:

- **In-circuit test (ICT):** checks shorts, opens, and component values.
- **Boundary scan:** uses IEEE 1149.1 test access to check connections and logic on digital parts, without probes on every pin.
- **End-of-line functional test:** powers the unit and checks its outputs, efficiency, protection, and telemetry.
- **Burn-in:** runs the unit at stress to remove early failures, as in [Reliability testing](../level-6/reliability-testing.md).

## Power-stage and sensor calibration

**Worked example 571.** A sensor with gain $0.998$ and offset $0.05\ \text{A}$ reads $100\ \text{A}$ as $0.998\cdot100 + 0.05 = 99.85\ \text{A}$. The correction inverts the model, $x = (y - 0.05)/0.998$, so the corrected value returns to $100.00\ \text{A}$. Store the fitted constants with the unit's serial number.

A sensor is calibrated by fitting its output to the true value, $y = ax + b$. Two points determine the gain and offset.

**Worked example 68.** A current sensor reads $0.02\ \text{A}$ at true $0\ \text{A}$ and $10.05\ \text{A}$ at true $10\ \text{A}$. The offset is $b = 0.02\ \text{A}$. The gain correction is $a = 10/(10.05 - 0.02) = 0.997$. Applying $x = (y - b)/a$ corrects subsequent readings.

## Current-sensor and voltage-sensor calibration

**Worked example 69.** A current sensor reads $100.3\ \text{A}$ against a traceable $100\ \text{A}$ reference, an error of $0.3\%$. With a $\pm0.5\%$ specification it passes. A unit reading $100.6\ \text{A}$ (an error of $0.6\%$) fails and is recalibrated or rejected.

Repeat the two-point calibration at each production test, with a reference standard traceable to the national standard. Record the calibration date and the reference used.

## Gate-driver verification

**Worked example 70.** A driver's specification limits its rise time to $15\ \text{ns}$. A unit measured at $18\ \text{ns}$ fails the limit, even though it turns on correctly. The test checks the edge, because a slow edge raises switching loss and can cause shoot-through in a half bridge.

A production test verifies the gate driver's output: the gate voltage levels, the rise and fall times within a window, and the dead time. It checks that each driver is within its specification, not only that it turns on.

## Thermal interface inspection

**Worked example 71.** A thermal interface with $10\%$ of its $1\ \text{cm}^2$ area uncovered has $0.9\ \text{cm}^2$ of effective contact. Its thermal resistance rises by about $1/0.9 = 1.11$, or $11\%$. Inspection by thermal image under load catches such voids before the unit ships.

Inspect the thermal interface material (TIM) layer for coverage and thickness, using X-ray or a thermal image of the assembly under a test load. Gaps in the TIM raise the thermal resistance, as in [Heat-sink selection](../level-6/thermal-emi-reliability.md).

## Burn-in testing

**Worked example 72.** A lot has $2\%$ early-life failures. A burn-in that catches $90\%$ of them leaves $2\%\cdot(1 - 0.9) = 0.2\%$ of the shipped units as early failures. The burn-in's cost is the test time and energy, which the early-life data justify.

Burn-in runs the product at elevated temperature and load for a set time, to remove infant mortality. The burn-in time and temperature come from the early-life failure data of the product, not from a fixed rule.

## Production yield analysis

**Worked example 559.** For random defects with density $0.3\ \text{cm}^{-2}$ on a $2\ \text{cm}^2$ board, the Poisson yield is $Y = e^{-0.3\cdot2} = e^{-0.6} = 55\%$. Halving the board area raises the yield to $e^{-0.3} = 74\%$, so area is a direct lever on yield.

The rolled throughput yield (RTY) is the product of the yields of each step:

$$
RTY = Y_1 \cdot Y_2 \cdots Y_n
$$

**Worked example 73.** Three test steps with yields of $99\%$, $98\%$, and $97\%$ give $RTY = 0.99\cdot0.98\cdot0.97 = 94.1\%$. Improving the weakest step to $99\%$ gives $0.99\cdot0.98\cdot0.99 = 96.0\%$, so the weakest step gives the biggest gain.

## Statistical process control and process capability

A control chart tracks a measured parameter against limits at $\mu \pm 3\sigma$. Process capability compares the spread of the process with the specification:

$$
C_{pk} = \frac{\min(USL - \mu,\ \mu - LSL)}{3\sigma}
$$

**Worked example 74.** A parameter with specification limits $95$ and $105$, mean $100$, and standard deviation $1$ has $C_{pk} = \min(5, 5)/3 = 1.67$. A value of $1.33$ or more is a common target for a stable process, but the required value depends on the customer and the risk.

## Manufacturing traceability

**Worked example 75.** A lot of $500$ capacitors is used in $120$ boards. A report that the lot has a defect identifies those $120$ boards from the serial records in minutes. Without traceability, the plant would have to inspect every board built in the period, which can be thousands.

Traceability links each unit to its serial number, its component lots, its process steps, and its test results. When a field failure is reported, traceability finds every unit built from the same lot or process step.

## Failure analysis and corrective actions

**Worked example 76.** A defect rate of $2\%$ falls to $0.5\%$ after a corrective action. On $10\,000$ units, that prevents $(2 - 0.5)\%\cdot10\,000 = 150$ failures. The result is confirmed by the rate measured after the change, not only by the root cause analysis.

A failure analysis finds the root cause of a production defect, and a corrective action removes it from the process. Close the loop by checking that the defect rate falls after the change.

## In-circuit testing

**Worked example 579.** A $10\ \text{k}\Omega\ \pm1\%$ resistor measured at $12\ \text{k}\Omega$ is $20\%$ high, far outside its window. A shorted capacitor reads near zero ohms in the same test. The test identifies both the wrong part and the wrong value, which a visual check cannot separate.

In-circuit testing (ICT) measures components while they are on the board.

**Worked example 482.** A $10\ \text{k}\Omega\ \pm1\%$ resistor passes between $9.9$ and $10.1\ \text{k}\Omega$. A reading of $10.3\ \text{k}\Omega$ fails and points to a wrong part or an open joint.

## Power-stage calibration

**Worked example 580.** A $5.00\ \text{V}$ rail that measures $4.95\ \text{V}$ is $1\%$ low. The trim adds $+0.05\ \text{V}$ to the setpoint, and the corrected output is measured again to confirm it lands inside its tolerance.

A power stage is trimmed so that its output meets its target.

**Worked example 483.** A $3.30\ \text{V}$ rail measured at $3.27\ \text{V}$ is $0.9\%$ low. The trim adds $+0.03\ \text{V}$, and a second measurement confirms the result.

## Current-sensor calibration

**Worked example 572.** A sensor reads $0.04\ \text{A}$ at zero current and $20.08\ \text{A}$ at a $20\ \text{A}$ reference. The offset is $0.04\ \text{A}$, and the gain is $20/(20.08 - 0.04) = 0.998$. Repeat the calibration at the operating temperatures, because the offset drifts with temperature.

Apply the two-point method from the calibration section above, and store the resulting gain and offset in non-volatile memory so the values survive a reset.

## Practice problems

**Problem 1.** Four steps with yields of $98\%$, $99\%$, $99\%$, and $96\%$. Find the RTY.

??? success "Solution"
    $0.98\cdot0.99\cdot0.99\cdot0.96 = 0.9221$, so $92.2\%$.

**Problem 2.** A process has $USL = 12$, $LSL = 8$, $\mu = 10.2$, and $\sigma = 0.5$. Find $C_{pk}$.

??? success "Solution"
    $\min(12 - 10.2,\ 10.2 - 8) = \min(1.8, 2.2) = 1.8$. $C_{pk} = 1.8/1.5 = 1.2$.

**Problem 3.** A sensor reads $0.05$ at $0$ and $20.10$ at $20\ \text{A}$. Find the gain and offset.

??? success "Solution"
    Offset $b = 0.05$. Gain $a = 20/(20.10 - 0.05) = 0.998$.

## Checkpoint

Compute the RTY of a production line, the $C_{pk}$ of a critical parameter, and the gain and offset of a sensor from a two-point calibration.
