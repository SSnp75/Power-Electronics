# Power device physics and selection

The devices in [Devices, losses, and gate drive](devices-and-gate-drive.md) behave as they do because of the physics on [Semiconductor physics](../level-1/semiconductor-physics.md). This page covers the device-level topics a designer needs to choose and use each type: the diode family, MOSFET and IGBT structure, body diodes, avalanche, parallel operation, and the wide-bandgap comparison.

## Diode types

- **PN rectifier diode:** a slow, high-voltage diode for line-frequency rectification. Its reverse recovery is slow, so it is unsuitable for high-frequency switching.
- **Fast-recovery diode:** a PN diode with a shorter carrier lifetime. It recovers faster, but it still stores minority charge.
- **Ultrafast diode:** a further reduction in recovery time, with a higher forward drop than a Schottky.
- **Schottky diode:** a metal-semiconductor junction with no minority charge. It recovers almost instantly, with a low forward drop, but its reverse leakage rises with temperature and its blocking voltage is limited, about 200 V for silicon.
- **SiC Schottky diode:** a Schottky on SiC. It blocks several hundred to over 1000 V with negligible reverse recovery, at the cost of a higher forward drop than a low-voltage silicon Schottky.

**Forward conduction loss.** For a diode with forward drop $V_F$ and a dynamic resistance $r_d$:

$$
P_{cond} = V_F I_{avg} + r_d I_{rms}^2
$$

**Diode thermal behavior.** The forward drop falls with temperature, so diodes share current well when paralleled at high current, but reverse leakage rises with temperature and can cause thermal runaway in a Schottky at high voltage.

## MOSFET device physics

A MOSFET's gate voltage creates an inversion channel under the oxide. The threshold voltage $V_{th}$ is the gate voltage at which the channel forms. Above $V_{th}$, the channel conducts, and the on-resistance is

$$
R_{DS(on)} = R_{channel} + R_{drift} + R_{substrate} + R_{contact}
$$

For high-voltage devices, the drift region dominates. Its resistance rises steeply with the rated voltage, approximately with $V_B^{2.5}$ for silicon unipolar devices. This is why a 900 V silicon MOSFET has much higher $R_{DS(on)}$ per unit area than a 60 V part.

### Enhancement mode and threshold

An enhancement-mode MOSFET is off at zero gate voltage, which makes it safe to use in a converter. The threshold voltage sets the minimum gate drive, and it drifts with temperature and with bias history in SiC and GaN devices. Datasheets give the threshold voltage range, not a single value, so design for the worst case.

### Gate charge and Miller capacitance

The gate charge $Q_g$ is the charge to drive the gate from zero to the operating voltage. It has three parts: $Q_{gs}$, the charge to reach the Miller plateau, and $Q_{gd}$, the Miller charge. The Miller capacitance $C_{gd}$ couples the drain's $dv/dt$ into the gate, which creates the plateau. Its effect is the reason for the Miller clamp in [Gate driver engineering](gate-driver-engineering.md).

### Output capacitance and body diode

The output capacitance $C_{oss}$ stores energy $\tfrac{1}{2}C_{oss}V^2$ each cycle, as derived in [Three-phase power and losses](../level-1/three-phase-and-losses.md).

A silicon MOSFET has an internal body diode between source and drain. When current flows in reverse through the body diode, the diode's stored charge causes reverse recovery, which is slow in high-voltage silicon MOSFETs. A SiC MOSFET's body diode can degrade under prolonged conduction, which is why its reverse conduction is often done through the channel with a gate bias.

### Reverse conduction

A MOSFET can conduct in reverse through its channel when the gate is on, at a drop $I R_{DS(on)}$ that can be far below the body diode's drop. Synchronous rectification uses this path. Its timing needs dead time, covered in [Gate driver engineering](gate-driver-engineering.md).

### Avalanche behavior

If the drain voltage exceeds the breakdown voltage, the device avalanches. A device rated for avalanche can absorb a stated energy without damage, defined by the unclamped inductive switching (UIS) energy:

$$
E_{AS} = \tfrac{1}{2}L I^2
$$

**Worked example 123.** A $1\ \text{mH}$ load switched off at $5\ \text{A}$ dumps $E = \tfrac{1}{2}\cdot10^{-3}\cdot25 = 12.5\ \text{mJ}$ into the device during avalanche. If the device's rating is $10\ \text{mJ}$, it fails. A clamp that limits the voltage and dissipates the energy elsewhere, or a lower current, is required.

### Safe operating area

The SOA, covered in [Semiconductor physics](../level-1/semiconductor-physics.md), sets the limits for pulsed operation. Check it for startup, short-circuit, and load-dump conditions, not only for steady operation.

## Parallel MOSFET operation

Paralleling MOSFETs shares current, but only when their on-resistances match. Current splits in inverse proportion to $R_{DS(on)}$ at the same gate drive.

**Worked example 124.** Two MOSFETs of $10\ \text{m}\Omega$ and $12\ \text{m}\Omega$ carry $10\ \text{A}$ together:

$$
I_1 = 10\cdot\frac{12}{22} = 5.45\ \text{A}, \qquad I_2 = 4.55\ \text{A}
$$

The lower-resistance device carries about 20% more current. Layout must keep each device's source and gate loops equal, and each gate should have its own resistor so that the devices switch together. Positive temperature coefficient of $R_{DS(on)}$ helps, because a hot device carries less current.

## IGBT device structure and operation

An IGBT has a MOS gate that controls a bipolar transistor. It combines a MOSFET's easy gate drive with a low on-state voltage in high-voltage devices, because minority carriers from the bipolar region lower its drift resistance.

- **Saturation voltage:** $V_{CE(sat)}$ is roughly $1.5$ to $2.5\ \text{V}$ in typical devices, and it is nearly constant with current, which makes the IGBT efficient at high current and high voltage.
- **Tail current:** at turn-off, stored minority carriers in the drift region must recombine, which produces a slow tail current after the gate is off. The tail causes turn-off loss and limits the frequency.
- **Short-circuit withstand:** an IGBT can survive a short circuit for a few microseconds, which gives time for desaturation protection to act, as covered in [Protection and functional safety](../level-6/protection-and-safety.md).

**MOSFET versus IGBT.** A MOSFET switches faster and has no tail current, so it suits higher frequency and lower voltage. An IGBT has lower conduction loss at high voltage and high current, but it switches slower. The crossover depends on frequency, voltage, and current, and it is the main choice in high-power drives.

## IGBT power modules

**Worked example 125.** A three-phase inverter module has six switches. If each carries $30\ \text{W}$ of conduction loss, the module dissipates $6\cdot30 = 180\ \text{W}$ from conduction alone, before switching loss. The base plate must remove all of it.

A module packages several IGBTs and diodes on one substrate with low internal inductance and a thermal base plate. Module datasheets give the thermal resistance, isolation voltage, and switching energies at stated test conditions. Follow the module's layout and busbar requirements from [PCB design](../level-6/pcb-design.md).

## Wide-bandgap devices

### Silicon carbide MOSFETs

A SiC MOSFET blocks high voltage with a thin drift layer, so its $R_{DS(on)}$ per unit area is much lower than silicon at the same rating. It switches at high speed, and its gate drive is more demanding: typical turn-on is at about $+15$ to $+20\ \text{V}$ with a negative turn-off level for noise margin.

### Gallium nitride HEMTs

A GaN HEMT uses a two-dimensional electron gas at a heterojunction, which gives very high mobility and very low gate charge. Enhancement-mode GaN has a low gate-voltage rating, around $6\ \text{V}$ absolute in many parts, so its drive must be regulated. It has no body diode with reverse recovery, but its reverse conduction drop is higher than a MOSFET's channel conduction at a given current.

### Cascode GaN

A cascode GaN device places a low-voltage silicon MOSFET in series with a depletion-mode GaN HEMT. The silicon device sets the gate drive and threshold, so the combination behaves like a standard enhancement-mode switch with silicon-compatible drive. Its trade-off is a slightly higher on-resistance and a silicon MOSFET in the package.

### SiC versus GaN versus silicon

| Property | Silicon | SiC | GaN |
|---|---|---|---|
| Bandgap | Narrow | Wide | Wide |
| Typical voltage class | Up to about 900 V (MOSFET) | 650 to 1700 V | 30 to 650 V |
| Gate drive | Standard | Positive and negative drive | Regulated, low max gate voltage |
| Body diode reverse recovery | Significant in high-voltage MOSFETs | Little | None (no body diode) |
| Switching speed | Moderate | Fast | Very fast |

Voltage classes are typical, and each product line varies. Check the datasheet of the part.

### High-frequency switching

At high frequency, the switching loss and the gate-drive loss dominate. SiC and GaN cut both, which makes 500 kHz to several MHz converters practical. The limit is the layout: loop inductance that was harmless at low speed causes large overshoot at high $di/dt$.

### High-temperature operation

Wide-bandgap devices keep working at higher junction temperature, with maximum ratings often in the range of 175 to 200 °C for SiC. The package, solder, and gate oxide usually limit the actual temperature, so the device rating is only one limit.

### Gate-drive challenges

WBG devices have low gate-voltage margins, fast edges, and threshold drift. They need a gate driver with a tight voltage window, a short loop, and a low-impedance off state.

### Parasitic inductance sensitivity

Parasitic inductance in the power loop $L_{loop}$ produces an overshoot $V = L_{loop}\,di/dt$. A fast WBG device switching at $di/dt = 5\ \text{A/ns}$ through $5\ \text{nH}$ gives $25\ \text{V}$ of overshoot, which is significant on a 650 V device with a 400 V bus. Shorter loops and Kelvin connections are essential.

**Worked example 126.** A $5\ \text{nH}$ loop at $di/dt = 5\ \text{A/ns} = 5\times10^9\ \text{A/s}$:

$$
V = 5\times10^{-9}\cdot5\times10^{9} = 25\ \text{V}
$$

### Device reliability and degradation

SiC and GaN devices show threshold voltage drift under bias and temperature, and their on-resistance can increase during dynamic switching. This is called dynamic $R_{DS(on)}$ shift. Qualify the device under its real switching conditions, not only its static datasheet values. Reliability testing is covered in [Reliability testing](../level-6/reliability-testing.md).

### Advanced packaging

Packaging sets the loop inductance, thermal resistance, and isolation of a device. See [Advanced technologies](../level-8/advanced-technologies.md) for options such as double-sided cooling and sintered silver attach.

## Practice problems

**Problem 1.** A 900 V MOSFET has $R_{DS(on)} = 0.3\ \Omega$ at $25\ \text{°C}$. A 60 V device has $0.01\ \Omega$. Which has the lower on-resistance per unit of rated voltage?

??? success "Solution"
    Per volt: $0.3/900 = 3.3\times10^{-4}\ \Omega/\text{V}$ for the high-voltage device, and $0.01/60 = 1.7\times10^{-4}\ \Omega/\text{V}$ for the low-voltage one.

    The 900 V device has about twice the on-resistance per volt. The high-voltage drift region costs more on-resistance, which is the trade-off behind the WBG devices.

**Problem 2.** A $2\ \text{mH}$ inductive load is switched off at $8\ \text{A}$. Find the avalanche energy. If the device is rated $50\ \text{mJ}$, is it adequate?

??? success "Solution"
    $E = \tfrac{1}{2}\cdot2\times10^{-3}\cdot64 = 0.064\ \text{J} = 64\ \text{mJ}$.

    The device is not adequate. Add a clamp, lower the current, or select a device with a higher avalanche rating.

**Problem 3.** Three MOSFETs of $8\ \text{m}\Omega$, $10\ \text{m}\Omega$, and $10\ \text{m}\Omega$ share $24\ \text{A}$ when paralleled at the same gate voltage. Find each device's current.

??? success "Solution"
    Conductances: $125$, $100$, $100$ (units of $1/\text{m}\Omega$), total $325$.

    Currents: $24\cdot125/325 = 9.2\ \text{A}$, and $24\cdot100/325 = 7.4\ \text{A}$ each.

    The $8\ \text{m}\Omega$ device carries the most current and the most loss, so check its temperature first.

**Problem 4.** A 650 V GaN device switches a $400\ \text{V}$ bus at $di/dt = 4\ \text{A/ns}$ through a $3\ \text{nH}$ loop. Find the overshoot. Is it a problem for a device with 650 V rating?

??? success "Solution"
    $V = 3\times10^{-9}\cdot4\times10^{9} = 12\ \text{V}$.

    Peak: $400 + 12 = 412\ \text{V}$, well within 650 V. The overshoot is small here, but it grows with any increase in loop inductance or current slope, so keep a margin.

## Checkpoint

Choose a diode, MOSFET, IGBT, or WBG device for a stated voltage, current, and frequency. Explain the physical origin of body-diode recovery, the IGBT tail current, and the MOSFET threshold drift, and compute avalanche energy and parallel current sharing.
