# Reliability testing and lifetime modeling

Reliability is a property a design has to earn through analysis and testing, not a feature added at the end. This page covers the test methods used to find and prove reliability: HALT and HASS, accelerated life testing, power and thermal cycling, semiconductor stress tests, and the lifetime models used to turn test results into field predictions. It also covers failure analysis and design for manufacturability and testability.

## Environmental and stress testing

**Worked example 267.** A thermal-cycling profile from $-40\ \text{°C}$ to $85\ \text{°C}$ is a $125\ \text{K}$ swing per cycle. Over $100$ cycles the unit sees $125\cdot100 = 12\,500$ K-cycles of stress, the quantity used when comparing profiles.

Environmental tests expose a product to temperature, humidity, vibration, and shock in defined profiles. Standards such as the IEC 60068 series set the conditions. These tests prove compliance with a defined environment, but they find few new weaknesses.

## HALT and HASS

**Worked example 268.** A HALT run steps the temperature up by $10\ \text{K}$ per step from $25\ \text{°C}$. If the destruct limit is $135\ \text{°C}$, the run takes $(135 - 25)/10 = 11$ steps to reach it. The margin between the operating limit and the destruct limit sets the HASS screen level.

Highly accelerated life testing (HALT) is a discovery test. It steps the stress up in temperature, vibration, and combined conditions until the product fails. The failures show the operating and destruct limits, and each failure gets a root cause and a fix. HALT is a design tool.

Highly accelerated stress screening (HASS) is a production screen. It applies stress below the destruct limit, at a level set from HALT, to remove weak units before they ship. HASS is a manufacturing tool.

## Accelerated life testing

**Worked example 269.** Using the acceleration factor of about $26$ from [Thermal, EMI, and reliability](thermal-emi-reliability.md), a $1000$ hour test at $85\ \text{°C}$ represents about $26\,000$ hours at $40\ \text{°C}$. A $10$-year life at $40\ \text{°C}$ is $87\,600$ hours, so the test needs $87\,600/26 \approx 3370$ hours at $85\ \text{°C}$.

Accelerated life testing (ALT) raises one or more stresses to shorten the test and extrapolate to use conditions. The model used depends on the failure mechanism. For a thermally driven mechanism, the Arrhenius model in [Thermal, EMI, and reliability](thermal-emi-reliability.md) gives the acceleration factor.

## Thermal and power cycling

Cycling causes fatigue in solder joints, wire bonds, and die attach, because materials with different expansion coefficients move relative to one another. Two kinds of cycling are used:

- **Thermal cycling** changes the ambient or chamber temperature slowly, so the whole assembly heats and cools together.
- **Power cycling** switches the device on and off, so the junction heats and cools by itself. It produces a larger temperature swing in the die and the bond wires.

The life under cycling follows a Coffin-Manson type power law:

$$
N_f \propto (\Delta T)^{-n}
$$

with $n$ often between $2$ and $3$ for solder joints.

**Worked example 270.** A solder joint with $n = 2$ fails after $N_f$ cycles at $\Delta T = 60\ \text{K}$. If the swing doubles to $120\ \text{K}$, the life falls to $N_f/2^2 = N_f/4$. A design that doubles the temperature swing loses three quarters of its cycling life.

## Semiconductor degradation

**Worked example 271.** A gate threshold drops by $0.2\ \text{V}$ over $1000$ hours of stress. If the gate drive provides $0.5\ \text{V}$ of threshold margin at the start, $0.3\ \text{V}$ remains. Track the margin over time, because the device fails when it reaches zero.

Semiconductors degrade under bias and temperature. Standard qualification tests include:

- **High-temperature reverse bias (HTRB):** holds the device at high temperature and reverse voltage to expose leakage and oxide wear.
- **High-humidity reverse bias (H3TRB):** adds humidity to expose package and moisture failures.
- **Gate bias stress:** shows threshold voltage drift, which is especially important for SiC and GaN devices (see [Power device physics](../level-2/power-device-physics.md)).

## Capacitor lifetime

**Worked example 531.** A capacitor rated $2000\ \text{h}$ at $105\ \text{°C}$ that runs at $95\ \text{°C}$ ambient with $5\ \text{K}$ of self-heating sees $(105 - 100)/10 = 0.5$ halvings' worth of margin. Its life is $2000\cdot2^{0.5} = 2830\ \text{h}$ measured against its own maximum. Check the temperature the part actually reaches, not the ambient, since the life rule uses the internal temperature.

The electrolytic lifetime rule in [Passive components](../level-2/passive-components.md) applies in the field: about a doubling of life for each $10\ \text{°C}$ reduction in operating temperature. Film and ceramic capacitors have different aging mechanisms, so check the manufacturer's life data.

## Magnetic component aging

Insulation in transformers and inductors degrades with temperature. A common rule for winding insulation, called Montsinger's rule, is that insulation life halves for each $8$ to $10\ \text{°C}$ increase in the winding temperature. Check the insulation class and its rated temperature.

**Worked example 272.** A transformer with $10\ \text{°C}$ halving rule runs at $110\ \text{°C}$ where it is rated for $100\ \text{°C}$ at $20\ \text{years}$. At $110\ \text{°C}$ its life is about $10$ years, and at $100\ \text{°C}$ it is back to $20$ years. Lower the winding temperature by $10\ \text{°C}$ to recover the life.

## Lifetime modeling

Lifetime models combine a stress model with a distribution. The Weibull distribution is common for wear-out failures:

$$
R(t) = \exp\left[-\left(\frac{t}{\eta}\right)^{\beta}\right]
$$

where $\eta$ is the characteristic life and $\beta$ the shape. Values of $\beta > 1$ mean wear-out.

**Worked example 273.** With $\beta = 2$ and $\eta = 10\,000\ \text{h}$, the reliability at $5000\ \text{h}$ is $R = \exp[-(0.5)^2] = \exp(-0.25) = 0.78$. About $22\%$ of units fail by $5000\ \text{h}$.

## Field failure analysis and root-cause analysis

**Worked example 274.** Of $100$ field returns, $60$ share one failure mode. A Pareto chart puts that mode first. Removing its cause removes $60\%$ of the returns, so the corrective action is checked against the return rate after the fix, not only against the lab test.

When a field failure happens, collect the returned unit, its operating history, and its environment. Then follow a structured method:

- **Pareto analysis** ranks failure modes by count, so effort goes to the largest one first.
- **Fishbone (Ishikawa) diagrams** list candidate causes by category: design, process, materials, environment, and use.
- **Five whys** asks "why" repeatedly until a root cause that a change can remove.

Confirm each root cause with a test that reproduces the failure, then verify the fix with the same test.

## FMEA and fault-tree analysis

**Worked example 275.** An FMEA item with severity $8$, occurrence $3$, and detection $4$ has $RPN = 8\cdot3\cdot4 = 96$. A fault tree for the same hazard would list the events that must occur together. Use the tree to check that an AND of independent barriers actually gives the low probability the FMEA assumes.

The FMEA and fault-tree methods are covered in [Protection and functional safety](protection-and-safety.md). They are used in design to find failure modes before they reach the field.

## Design for manufacturability and testability

Design for manufacturability (DFM) reduces defects in assembly: component spacing for solder and inspection, footprints that match the assembly process, and a panel layout that handles the reflow profile. Design for testability (DFT) provides access for the test: test points on critical nets, boundary-scan access, and a test mode that exercises the protection functions.

**Worked example 276.** A board with $1000$ solder joints and a joint defect rate of $50$ ppm has an expected $0.05$ defects per board. Reducing the defect rate to $10$ ppm cuts the expected defects to $0.01$ per board, a fivefold gain, which a test and rework plan must handle.

## Component derating and reliability prediction

**Worked example 277.** A $100\ \text{V}$ capacitor used at $60\ \text{V}$ is derated to $60\%$ of its rating, inside a typical $80\%$ guideline. At $90\ \text{V}$ it would be $90\%$, outside that guideline, so the design would need a higher voltage rating.

Component derating is the practice of operating each part well below its rating. Its purpose is to push the failure mechanism far from its limit. Derating guidelines are covered in [High-reliability systems](../level-7/high-reliability-systems.md).

Reliability prediction estimates a system's failure rate from the failure rates of its parts. For parts in series, the system rate is the sum of the part rates, as in the series reliability section of [Thermal, EMI, and reliability](thermal-emi-reliability.md). Handbook models scale each part's rate with its stress and temperature. Those models are estimates, so confirm them with test data.

## Solder-joint fatigue and environmental testing

**Worked example 278.** With the Coffin-Manson exponent $n = 2$, a joint cycled over a $30\ \text{K}$ swing lasts $(60/30)^2 = 4$ times as long as one cycled over $60\ \text{K}$. Reducing the swing is the most effective way to extend solder life.

Solder joints fail from fatigue when thermal cycling repeatedly strains them, as in the cycling section above. Reduce the strain by matching expansion coefficients, by reducing the temperature swing, and by designing the joint for the cycle count the product must survive.

Environmental testing exposes the product to a defined profile of temperature, humidity, vibration, and shock. Its results confirm compliance, and the stress profile should come from the product's real environment.

## Practice problems

**Problem 1.** A solder joint design has $n = 2.5$. The temperature swing rises from $40\ \text{K}$ to $60\ \text{K}$. Find the ratio of the new cycle life to the old.

??? success "Solution"
    Ratio $= (40/60)^{2.5} = 0.667^{2.5} = 0.36$. The life falls to about $36\%$ of its original value.

**Problem 2.** A transformer winding insulation with the $10\ \text{°C}$ halving rule runs $20\ \text{°C}$ hotter than its rated temperature. Find the life factor relative to its rating.

??? success "Solution"
    Two halvings: $0.5^2 = 0.25$. Life is $25\%$ of the rated value.

**Problem 3.** A product has a Weibull shape of $\beta = 1.5$ and $\eta = 20\,000\ \text{h}$. Find the reliability at $10\,000\ \text{h}$.

??? success "Solution"
    $R = \exp[-(0.5)^{1.5}] = \exp(-0.354) = 0.70$. About $30\%$ of units fail by $10\,000\ \text{h}$.

**Problem 4.** A production line tests $2000$ boards with a $0.5\%$ failure rate in the final test. Find the expected number of failures, and the number of boards that pass if the HASS screen removes $80\%$ of the defective units.

??? success "Solution"
    Failures: $2000\cdot0.005 = 10$.

    The screen removes $80\%$ of them, so $8$ are caught, and $2$ defective units remain in the shipped population, along with the $1990$ good boards that pass.

## Checkpoint

Relate a solder joint's cycle life to its temperature swing, and a winding's insulation life to its temperature. Compute a Weibull reliability at a given time, and explain how HALT and HASS differ in purpose.
