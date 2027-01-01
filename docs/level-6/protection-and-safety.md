# Protection and functional safety

A converter must fail safely. Protection circuits detect faults and limit the damage, and functional safety methods show that the protection works. This page covers the protection functions most converters need and the basics of functional safety analysis.

## Overcurrent protection

Overcurrent protection limits the current a device or load can draw. The standard approach has three parts:

1. **Sense:** a shunt resistor, current transformer, or the device's own sense pin.
2. **Detect:** a comparator or ADC compares the sensed value with a threshold.
3. **Act:** the controller turns off the switches, usually within a few microseconds for a hard fault, and then decides whether to retry.

A two-level scheme uses a fast analog comparator for hard shorts and a slower digital limit for overload. The fast path must be fast enough to protect the device before its short-circuit withstand time expires.

**Worked example 252.** A SiC MOSFET has a short-circuit withstand time of $3\ \mu\text{s}$. Its comparator and gate-drive turn-off take $1\ \mu\text{s}$. The protection margin is $3 - 1 = 2\ \mu\text{s}$, which covers the detection filter and the driver's propagation delay.

## Desaturation detection

An IGBT in a short circuit has a large collector-emitter voltage, so a desaturation circuit senses $V_{CE}$ during the on state. If $V_{CE}$ stays above a threshold for longer than a blanking time, the driver shuts the IGBT off.

The blanking time must be longer than the normal turn-on voltage fall. Too short a blanking time causes false trips, and too long a time lets the device survive longer in a fault.

## Overvoltage and undervoltage

**Worked example 253.** On a $400\ \text{V}$ nominal bus, an overvoltage trip at $110\%$ sits at $440\ \text{V}$. Set the threshold above the maximum regulated bus voltage plus tolerance, and below the lowest device rating minus transient margin.

- **Overvoltage** on the DC bus or an output triggers shutdown or clamping. A bus clamp or a transient voltage suppressor (TVS) limits surge energy.
- **Undervoltage lockout (UVLO)** on the gate-driver supply keeps switches off while the supply is too low to drive them fully. Without UVLO, a low gate voltage can leave a MOSFET in its linear region, where it dissipates large power.

## Overtemperature protection

A temperature sensor on the heatsink or inside the module reports to the controller.

**Worked example 254.** A controller uses warning, shutdown, and restart thresholds of $100\ \text{°C}$, $115\ \text{°C}$, and $95\ \text{°C}$. At $100\ \text{°C}$ it derates the power limit. At $115\ \text{°C}$ it shuts the converter down. It restarts only after the sensor falls back to $95\ \text{°C}$. The $20\ \text{°C}$ gap between shutdown and restart prevents the unit from cycling on and off around a single threshold. The controller reduces power at a warning threshold and shuts down at a fault threshold, with hysteresis so the unit does not oscillate. Use the sensor location that tracks the hottest device, not the nearest convenient point.

## Inrush and precharge

A discharged bus capacitor draws a large charging current when connected. Three methods limit it:

- **NTC thermistor:** starts cold with high resistance, then heats and drops resistance. It dissipates power continuously.
- **Precharge resistor with bypass relay:** a resistor limits the charge current until the bus reaches a set voltage, then a relay shorts it out. This is common in high-voltage systems.
- **Soft start:** the controller ramps the output voltage or duty cycle slowly.

**Worked example 255.** A $2\ \text{mF}$ bus capacitor charges to $400\ \text{V}$ through a $20\ \Omega$ precharge resistor. The time constant is $\tau = RC = 20\cdot2\times10^{-3} = 40\ \text{ms}$. The bus reaches 95% of its voltage after $3\tau = 120\ \text{ms}$, and the peak charge current is $400/20 = 20\ \text{A}$.

## Shoot-through prevention

**Worked example 256.** If the longest turn-off delay is $120\ \text{ns}$ and the timing tolerance is $50\ \text{ns}$, the dead time must be at least $170\ \text{ns}$. A $200\ \text{ns}$ setting adds margin, at the cost of body-diode loss that the dead-time formula in [Magnetic materials and loss models](../level-4/magnetic-materials-and-loss-models.md) gives.

In a half bridge, both switches conducting at once short the DC bus. Prevention uses dead time: a short interval when both switches are off. Dead time must be longer than the longest turn-off delay of the device, and it must account for the worst-case variation in the driver.

## Ground-fault and isolation monitoring

**Worked example 257.** A $500\ \text{V}$ bus with a required insulation of $100\ \Omega$ per volt must keep its insulation resistance above $500\cdot100 = 50\ \text{k}\Omega$. The $100\ \Omega/\text{V}$ figure is an example value; confirm the required value in the applicable standard before use.

Ungrounded high-voltage systems, such as EV traction batteries, measure the insulation resistance between the high-voltage bus and chassis. A fault drops the insulation resistance, and the system isolates the bus. Regulations set the minimum insulation resistance per volt of bus voltage, so check the applicable standard.

## Safe shutdown

**Worked example 258.** A $1\ \text{mF}$ bus capacitor discharges through a $10\ \text{k}\Omega$ bleed resistor. Its time constant is $10\ \text{s}$, and it falls from $400\ \text{V}$ to $50\ \text{V}$ in $t = 10\ln(400/50) = 20.8\ \text{s}$. If the standard requires a safe voltage sooner, add an active discharge circuit.

A safe shutdown turns off the power path in a defined state, typically with all switches off and the output discharged. A passive discharge resistor, an active discharge circuit, or both bring the bus to a safe voltage within a stated time after shutdown.

## Arc-fault considerations

**Worked example 259.** Assume an arc drops $30\ \text{V}$ and carries $10\ \text{A}$ for $100\ \text{ms}$ before it is interrupted. The energy delivered to the arc is $30\cdot10\cdot0.1 = 30\ \text{J}$. That energy at the fault point explains why an arc can start a fire even at a modest current, and why detection must act in well under a second.

An arc can form at a loose connection or a separation point under load. It produces heat and pressure, and it can persist if the current is not interrupted. Arc detection uses current or light sensing, and the system interrupts power when it detects an arc. Good mechanical design, with secure connections and no loose busbar joints, prevents most arcs.

## Functional safety

**Worked example 260.** A safety function built from a sensor ($40$ FIT), a controller ($30$ FIT), and a driver ($30$ FIT) has a dangerous-failure rate that adds to $100$ FIT, since independent failure rates add in series. If the allocated budget is $150$ FIT, the function meets it with $50$ FIT to spare. The integrity level to claim depends on the standard's own tables, not on this sum alone.

Functional safety shows that a system reduces the risk from its own failures to an acceptable level. The main standards are:

- **IEC 61508:** the general framework for electrical and electronic safety systems, with safety integrity levels (SIL) from 1 to 4.
- **ISO 26262:** the automotive version, with automotive safety integrity levels (ASIL) A to D.
- **IEC 62368-1:** product safety for audio, video, and IT equipment, based on hazards and energy levels.

These standards require an analysis of how the system can fail, how each failure is detected, and how the system responds.

## Failure modes and effects analysis

A failure modes and effects analysis (FMEA) lists each component, its failure modes, the effect of each failure, and the mitigation. A common scoring system ranks each failure by:

- **Severity (S):** how bad the effect is, from 1 to 10.
- **Occurrence (O):** how often the failure happens, from 1 to 10.
- **Detection (D):** how likely the design is to detect the failure before harm, from 1 to 10.

The risk priority number is $RPN = S \cdot O \cdot D$.

**Worked example 261.** A gate-driver supply fault has severity 8, occurrence 3, and detection 4. The RPN is $8 \cdot 3 \cdot 4 = 96$. A detection improvement from 4 to 2, such as an added UVLO comparator, gives $8 \cdot 3 \cdot 2 = 48$. The RPN is one of several tools for ranking risks, and it does not replace a safety case.

## Fault-tree analysis

A fault tree works from a top-level hazard down to component failures, using AND and OR gates. For independent events:

- An **AND** gate needs all inputs to fail: $P = P_1 \cdot P_2$.
- An **OR** gate fails if any input fails: $P \approx P_1 + P_2$ when the probabilities are small.

**Worked example 262.** A hazard needs both a sensor failure and a controller failure, each with probability $10^{-3}$. The AND gives $P = 10^{-6}$. If the same hazard occurs on either failure alone, the OR gives $P \approx 2\times10^{-3}$. The AND structure is much safer, so a design should use redundancy or independent detection to turn OR paths into AND paths.

## Reverse-polarity protection

A series diode blocks reverse input, but it costs a forward drop in normal operation. A MOSFET used as an ideal diode has a much lower drop.

**Worked example 263.** At $10\ \text{A}$, a series diode with $0.5\ \text{V}$ drop dissipates $5\ \text{W}$. A MOSFET with $10\ \text{m}\Omega$ dissipates $10^2\cdot0.010 = 1\ \text{W}$. The MOSFET option needs a control circuit to turn on only when the input is correct.

## Ground-fault detection

**Worked example 553.** A residual-current device rated for $30\ \text{mA}$ trips on a $30\ \text{mA}$ imbalance and does not trip on $20\ \text{mA}$. The threshold and the trip time come from the protection standard for the installation, and the device is tested against both after installation.

A ground-fault detector senses the imbalance between the outgoing and returning current. In many installations, a residual-current device trips at $30\ \text{mA}$ for personal protection. The exact threshold and its response time come from the applicable installation or product standard.

## Isolation monitoring

**Worked example 264.** A $400\ \text{V}$ bus with an insulation resistance reading of $50\ \text{k}\Omega$ to earth leaks $400/50\,000 = 8\ \text{mA}$. A leakage of that size is a warning sign, so the monitor trips on the reading, not on a current that has already become dangerous.

An ungrounded DC system, such as an EV traction bus, measures the insulation resistance between its live conductors and the chassis. A fall below the required value isolates the bus. Check the required minimum insulation resistance per volt of working voltage in the standard for your product.

## Short-circuit, overvoltage, and undervoltage protection

Short-circuit protection trips on a current that far exceeds the normal load, and it must act within the device's withstand time, as in worked example 252. Overvoltage protection clamps or shuts down when the bus or output exceeds its limit. Undervoltage protection, usually UVLO on the gate-driver supply, keeps switches off when the supply is too low to drive them fully.

## Inrush-current limiting and fault-tolerant design

**Worked example 265.** A $2\ \text{mF}$ bus capacitor charging to $400\ \text{V}$ through a $10\ \Omega$ limit draws $400/10 = 40\ \text{A}$ at the first instant. A $20\ \Omega$ resistor halves that to $20\ \text{A}$. The limit must stay within the surge rating of the source, the rectifier, and the resistor.

Inrush-current limiting uses the precharge and soft-start methods above to keep the charging current within a device's surge rating. Fault-tolerant design lets a system keep operating, possibly in a degraded mode, after a single fault. It needs redundancy and fault detection, and it must not share a common failure path between the redundant parts.

## Safety-standard applicability, failure-mode analysis, and protection validation

**Worked example 266.** A validation test injects an overcurrent fault and measures a $3\ \mu\text{s}$ response against a $2\ \mu\text{s}$ requirement. The test fails. The result goes back to the design as a defect with its measured value, and the protection is changed and retested.

The applicable safety standard depends on the product and market. The functional safety standards in the section above set the process, and product safety standards such as IEC 62368-1 set the hazard limits. Failure-mode analysis is the FMEA described above, applied to each protection function. Protection validation tests each function with an injected fault and records the measured response time and the final state, so the result can be compared with the requirement.

## Practice problems

**Problem 1.** A protection path takes $0.8\ \mu\text{s}$ to detect and $0.6\ \mu\text{s}$ to turn off. The device survives $2.5\ \mu\text{s}$ of short circuit. Is the protection fast enough?

??? success "Solution"
    Total response: $0.8 + 0.6 = 1.4\ \mu\text{s}$. Margin: $2.5 - 1.4 = 1.1\ \mu\text{s}$. The protection is fast enough with margin, but a design should budget for worst-case delays from the datasheet.

**Problem 2.** A $4\ \text{mF}$ bus capacitor charges to $600\ \text{V}$ through a $50\ \Omega$ precharge resistor. Find the time to reach 63% of the bus voltage, and the initial charge current.

??? success "Solution"
    $\tau = 50\cdot4\times10^{-3} = 0.2\ \text{s}$. The 63% point is one time constant, so $t = 0.2\ \text{s}$.

    Initial current: $600/50 = 12\ \text{A}$.

**Problem 3.** A FMEA item has severity 9, occurrence 2, and detection 5. Find the RPN, and the effect of cutting detection to 2.

??? success "Solution"
    $RPN = 9\cdot2\cdot5 = 90$. With detection 2, $RPN = 9\cdot2\cdot2 = 36$.

    The detection change cut the RPN by more than half with one design change. The RPN ranks risks against each other, so use it to set priorities, not to prove the design is safe.

**Problem 4.** A hazard occurs when a fault in either of two independent sensors goes undetected. Each sensor's undetected failure probability is $10^{-4}$. Find the hazard probability. Then explain how a voter (2-out-of-3 logic) changes the structure.

??? success "Solution"
    With an OR structure, the hazard is either sensor failing: $P \approx 2\times10^{-4}$.

    A 2-out-of-3 voter needs two sensors to fail in a way that defeats it, so its failure probability is roughly three times the probability of any two of the three failing, which is much smaller than $10^{-4}$ for small failure rates. The structure turns the OR into a redundancy that requires multiple simultaneous failures.

## Checkpoint

Design a protection chain with sensing, detection, and action times. Build an FMEA table and a fault tree for one hazard, and explain how redundancy changes the structure.
