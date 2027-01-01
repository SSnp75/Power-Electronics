# Gate driver engineering

The gate driver sets when a power device turns on and off, how fast its edges are, and how it behaves in a fault. A poor gate driver causes most of the false turn-ons, ringing, and device failures in real converters. This page covers the driver functions in the order a designer meets them.

## Gate-drive voltage

The off-state gate voltage must stay below the threshold by a margin that covers the spikes the loop produces. **Worked example 528.** A device with $V_{th} = 3\ \text{V}$ driven off at $0\ \text{V}$ has a $3\ \text{V}$ margin. A spike of $2\ \text{V}$ from the Miller current stays inside that margin, while a $4\ \text{V}$ spike would turn the device on.

The drive voltage must exceed the threshold voltage with margin, and it must stay within the gate's absolute rating. For a MOSFET, the on state needs the gate driven to the level where $R_{DS(on)}$ is low. Its datasheet gives $R_{DS(on)}$ at a stated $V_{GS}$, so the drive voltage must reach that value.

## Gate charge and gate-drive power

**Worked example 543.** A device with $Q_g = 50\ \text{nC}$ at $12\ \text{V}$, switched at $250\ \text{kHz}$, needs $P_g = Q_g V_{drv} f_{sw} = 50\times10^{-9}\cdot12\cdot250\times10^{3} = 0.15\ \text{W}$ from the driver. The driver's output stage must also deliver the peak current for the edge, which is set by the gate resistor.

Gate-drive power is $P_g = Q_g V_{drv} f_{sw}$, as covered in [Devices and gate drive](devices-and-gate-drive.md). The driver must also deliver the peak current to charge the gate quickly:

$$
I_{peak} \approx \frac{V_{drv}}{R_{g,total}}
$$

where $R_{g,total}$ includes the driver output resistance, the external gate resistor, and the internal gate resistance.

## Gate resistor and switching speed

The gate resistor sets the charge current. A larger gate resistor slows the edges, which cuts $dv/dt$, ringing, and EMI, and increases switching loss. A smaller one does the opposite.

The current that charges the gate-drain capacitance sets $dv/dt$:

$$
\frac{dv}{dt} = \frac{I_{drive}}{C_{gd}}
$$

**Worked example 107.** A driver supplies $1\ \text{A}$ of charging current into a $C_{gd}$ of $50\ \text{pF}$. The drain edge reaches:

$$
\frac{dv}{dt} = \frac{1}{50\times10^{-12}} = 2\times10^{10}\ \text{V/s} = 20\ \text{V/ns}
$$

This is a fast edge that will couple noise into the gate loop. Halving the drive current halves $dv/dt$ and doubles the transition time.

## Isolated gate drivers

**Worked example 108.** In a half bridge, two isolated drivers with a propagation-delay mismatch of $\pm5\ \text{ns}$ can turn the two switches on $10\ \text{ns}$ apart in the worst case. The dead time must cover that mismatch on top of the turn-off delay, so a $10\ \text{ns}$ mismatch adds $10\ \text{ns}$ to the dead-time requirement.

An isolated gate driver provides galvanic isolation between the controller and the power stage. Isolation barriers use magnetic, capacitive, or optical coupling. The key specification is the working isolation voltage and the isolation test rating, set by the standard for your product.

A high-side driver in a half bridge must float above the switch node, which moves between the rails many times each cycle. Isolation or a bootstrap supply makes this possible.

## Bootstrap drivers

A bootstrap driver powers the high-side gate from a capacitor charged through a diode when the low-side switch is on. Its capacitor must hold enough charge to drive the gate through one on period without the voltage dropping below the driver's UVLO.

$$
C_{boot} \ge \frac{Q_g}{\Delta V_{boot}}
$$

where $\Delta V_{boot}$ is the allowed voltage droop, plus leakage. In practice, use a margin of several times the calculated value.

**Worked example 109.** A high-side MOSFET has $Q_g = 60\ \text{nC}$ and the bootstrap droop must stay under $0.5\ \text{V}$:

$$
C_{boot} \ge \frac{60\times10^{-9}}{0.5} = 120\ \text{nF}
$$

A $1\ \mu\text{F}$ capacitor gives comfortable margin and also covers the driver's quiescent current.

## High-side and low-side drivers

**Worked example 110.** A high-side driver floats on the switch node. With a $12\ \text{V}$ floating supply and the switch node at $400\ \text{V}$, the gate sits at $412\ \text{V}$ above ground when the device is on. Its source pin is the switch node, so the gate-source voltage is still $12\ \text{V}$.

A low-side driver references the source to ground and is simpler. A high-side driver must handle the floating reference and the voltage slew at the switch node. The two sides also need matched propagation delays, because a mismatch in a half bridge shortens the dead time.

## Dead-time generation

Dead time prevents shoot-through in a half bridge. The controller or the driver inserts it between the turn-off of one switch and the turn-on of the other. Choose it from the device's turn-off delay and the driver's tolerance:

$$
t_{dead} \ge t_{off,max} - t_{on,min} + t_{margin}
$$

Too little dead time causes shoot-through. Too much adds body-diode conduction and reduces the effective duty cycle.

## Miller clamp

The Miller effect couples the drain's rising $dv/dt$ into the gate through $C_{gd}$. If the gate is not held low, the induced current raises the gate voltage and can turn the device back on. A Miller clamp provides a low-impedance path from the gate to the negative or low rail during the off state, so the induced current flows away from the gate. Many integrated drivers include this feature.

## Negative gate bias

A negative off voltage, such as $-5\ \text{V}$, gives extra margin against false turn-on. Its cost is a larger gate swing and more gate-drive power:

$$
\Delta V_{gate} = V_{drv,on} - V_{off}
$$

**Worked example 111.** A driver swings from $-5\ \text{V}$ to $+15\ \text{V}$, so $\Delta V_{gate} = 20\ \text{V}$. A $0\ \text{V}$ off state would give $15\ \text{V}$ of swing, which is $25\%$ less gate-drive energy. The negative bias costs energy in exchange for noise margin.

## Desaturation detection

A desaturation detector senses the device's on-state voltage and turns the device off when it rises past a threshold, as covered in [Protection and safety](../level-6/protection-and-safety.md). The detector needs a blanking time to ignore the normal turn-on transient.

The blanking capacitor $C_{blank}$ is charged by a constant current $I_{charge}$ that starts when the device turns on. Blanking ends when the capacitor reaches the comparator threshold $\Delta V$:

$$
t_{blank} = \frac{C_{blank}\,\Delta V}{I_{charge}}
$$

**Worked example 112.** With $C_{blank} = 100\ \text{pF}$, $\Delta V = 7\ \text{V}$, and $I_{charge} = 250\ \mu\text{A}$, the blanking time is $t_{blank} = 100\times10^{-12}\cdot7/(250\times10^{-6}) = 2.8\ \mu\text{s}$. Any fault detected after this time trips the device. Choose a blanking time longer than the slowest normal turn-on voltage fall, and shorter than the device's short-circuit withstand time.

## Soft turn-off

A fast turn-off produces a large $di/dt$ and a voltage overshoot at the device, $V = L\,di/dt$. Soft turn-off slows the final part of the turn-off, either by a second, higher gate resistor or by a controlled gate voltage, so the overshoot stays within the device rating. It costs turn-off loss, and it is the trade-off to weigh in each design.

## Active gate control

**Worked example 544.** A controller targets $di/dt = 2\ \text{A/ns}$ with a nominal gate current of $1\ \text{A}$. If the measured slope is $3\ \text{A/ns}$, the controller scales the gate current to $1\cdot2/3 = 0.67\ \text{A}$ to bring the slope back to target. The loop must act within a few switching edges to be useful.

Active gate control uses feedback to adjust the gate drive during switching. The driver senses $di/dt$ or $dv/dt$ and changes the gate current to hold a target. It gives a controlled edge across temperature and load, at the cost of a more complex driver and a need for a reliable sense signal.

## Gate ringing

**Worked example 113.** A gate loop with $L_g = 5\ \text{nH}$ and input capacitance $C_{iss} = 1\ \text{nF}$ rings at $f = 1/(2\pi\sqrt{5\times10^{-9}\cdot10^{-9}}) \approx 71\ \text{MHz}$. Adding a gate resistor of a few ohms damps the ring, as a series resistance $R$ gives the damping ratio $\zeta = (R/2)\sqrt{C/L}$.

Check the damping for this loop: $\sqrt{C/L} = \sqrt{10^{-9}/5\times10^{-9}} = 0.447$, so a $2\ \Omega$ gate resistor gives $\zeta = 1\cdot0.447 = 0.45$, which is underdamped but much less ringy than an undamped loop.

The gate loop's inductance and the gate capacitance form a resonant circuit. A series gate resistor and a short return path damp the ringing. Ringing that exceeds the gate's absolute rating can damage the gate oxide, so check the peak gate voltage, not only the average.

## dv/dt immunity

A fast drain edge drives a Miller current through $C_{gd}$ into the gate, $I_{M} = C_{gd}\,dv/dt$. That current flows through the off-state gate impedance and raises the gate voltage. **Worked example 527.** With $C_{gd} = 50\ \text{pF}$ and $dv/dt = 20\ \text{V/ns}$, $I_M = 1\ \text{A}$. Through a $2\ \Omega$ off-state impedance it raises the gate by $2\ \text{V}$. If the threshold margin is smaller than that, the device turns on falsely, so a lower off-state impedance or a negative bias is required.

A device's immunity to dv/dt is set by its gate threshold and the impedance at the gate. A high $dv/dt$ with a high gate impedance can turn the device on falsely. Keep the off-state gate impedance low, and use negative bias or a Miller clamp where the $dv/dt$ is high.

## Common-mode transient immunity

In an isolated driver, common-mode transient immunity (CMTI) is the rate of change of the voltage between the two sides of the isolation barrier that the driver tolerates without corrupting its signal. A half bridge's switch node can slew at tens of volts per nanosecond, so choose a driver whose CMTI exceeds the worst-case slew in your system.

**Worked example 114.** A switch node slews $800\ \text{V}$ in $10\ \text{ns}$, which is $80\ \text{V/ns} = 80\ \text{kV}/\mu\text{s}$. The driver's CMTI must exceed $80\ \text{kV}/\mu\text{s}$, with margin. A driver rated $100\ \text{kV}/\mu\text{s}$ covers this case.

## Gate-driver PCB layout

**Worked example 115.** A gate loop with a $10\ \text{mm}$ run, $1\ \text{mm}$ spacing between the gate and return traces, and $5\ \text{mm}$ trace width has inductance $L \approx \mu_0\, l\, d/w = 1.2566\times10^{-6}\cdot0.01\cdot0.2 = 2.5\ \text{nH}$. With $C_{iss} = 1\ \text{nF}$ it rings at about $1/(2\pi\sqrt{2.5\times10^{-9}\cdot10^{-9}}) \approx 100\ \text{MHz}$. Keeping the gate trace and its return together and short is the main way to lower this inductance.

Keep the driver close to the switch, with a short, tight loop from the driver output through the gate resistor to the gate and back to the source. Route the gate loop away from the power loop. Decouple the driver supply with a local capacitor placed right at the driver's supply pins. Use a Kelvin source connection where the package has one, as on the [PCB design](../level-6/pcb-design.md) page.

## Practice problems

**Problem 1.** A driver supplies $2\ \text{A}$ into a $C_{gd}$ of $40\ \text{pF}$. Find $dv/dt$.

??? success "Solution"
    $dv/dt = 2/(40\times10^{-12}) = 5\times10^{10}\ \text{V/s} = 50\ \text{V/ns}$.

**Problem 2.** A bootstrap supply for a $Q_g = 90\ \text{nC}$ device must hold the droop to $0.3\ \text{V}$. Find the minimum bootstrap capacitance.

??? success "Solution"
    $C_{boot} \ge 90\times10^{-9}/0.3 = 300\ \text{nF}$. Choose a larger value, such as $1\ \mu\text{F}$, for margin and leakage.

**Problem 3.** A driver is rated $+15\ \text{V}$ / $-5\ \text{V}$. Find the gate swing, and the gate-drive energy per cycle for $Q_g = 60\ \text{nC}$ (taking the swing as $Q_g$ times the voltage, for comparison).

??? success "Solution"
    Swing: $15 - (-5) = 20\ \text{V}$. Gate energy per cycle with $Q_g V$: $60\times10^{-9}\cdot20 = 1.2\ \mu\text{J}$.

    A $0$ to $15\ \text{V}$ drive gives $60\times10^{-9}\cdot15 = 0.9\ \mu\text{J}$, so the negative bias costs $0.3\ \mu\text{J}$ per cycle. At $200\ \text{kHz}$ that is $0.06\ \text{W}$.

**Problem 4.** A switch node slews $400\ \text{V}$ in $5\ \text{ns}$. Find the slew rate in $\text{kV}/\mu\text{s}$, and decide whether a driver rated $50\ \text{kV}/\mu\text{s}$ is adequate.

??? success "Solution"
    $400\ \text{V}/5\ \text{ns} = 80\ \text{V/ns} = 80\ \text{kV}/\mu\text{s}$.

    A $50\ \text{kV}/\mu\text{s}$ driver is not adequate. Choose a driver with CMTI above $80\ \text{kV}/\mu\text{s}$, with margin.

## Checkpoint

Set a gate resistor for a target $dv/dt$ and size a bootstrap capacitor for a given gate charge. Explain how a Miller clamp and negative bias prevent false turn-on, and check CMTI against the switch-node slew rate.
