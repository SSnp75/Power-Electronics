# High-voltage and high-power converter engineering

High voltage and high power change the physics: electric fields concentrate, insulation fails by partial discharge, and a fault releases enough energy to damage the equipment. This page covers the design rules for medium-voltage and HVDC converters, series-connected devices, busbars, and protection.

## Electric-field stress

In a uniform field, $E = V/d$, where $d$ is the gap. At sharp edges and corners, the field concentrates, and the local field can exceed the average by a large factor.

**Worked example 395.** A $10\ \text{kV}$ voltage across a $1\ \text{mm}$ gap gives an average field of $10\ \text{kV/mm} = 10\ \text{MV/m}$. A sharp conductor edge in the same gap can raise the local field well above that average, which is why insulation design smooths edges and uses shields.

## High-voltage insulation and partial discharge

**Worked example 396.** A partial-discharge test at $10\ \text{kV}$ measures an apparent charge of $50\ \text{pC}$. If the applicable limit is $100\ \text{pC}$, the insulation passes with a factor of two in charge. The limit is set by the insulation standard for the equipment, not by this example.

Partial discharge (PD) is a localized electrical discharge in an insulation gap, such as a void in a solid or a gas bubble. PD erodes the insulation over time. PD inception happens when the local field exceeds the gas breakdown value, so the design must keep the field below that value at the working voltage, with margin.

PD is measured as an apparent charge in picocoulombs. Measurement systems use a coupling capacitor and a detector. Acceptance limits come from the insulation standard for the equipment.

## Corona effects

**Worked example 397.** For a coaxial geometry with inner radius $r = 1\ \text{mm}$ and outer radius $R = 10\ \text{mm}$, the peak field at the inner conductor is $E_{max} = V/(r\ln(R/r))$. At $V = 20\ \text{kV}$, $E_{max} = 20\,000/(0.001\cdot2.303) = 8.7\ \text{MV/m}$. Increasing $r$ lowers this peak, which is why corona is controlled by conductor radius.

Corona is a discharge at a high-field point in air that ionizes the gas without a full breakdown. It causes audible noise, radio interference, and ozone, and it erodes conductors and insulators over time. Design against it with larger radii at conductors and fittings.

## High-voltage switching transients

Long cables reflect fast edges. The round-trip delay of a cable of length $\ell$ is $T = 2\ell/v$, and a reflection at the far end doubles the voltage when the load is open. **Worked example 513.** A $20\ \text{m}$ cable with propagation velocity $2\times10^8\ \text{m/s}$ has a round trip of $2\cdot20/(2\times10^8) = 200\ \text{ns}$. An edge shorter than that reaches the far end as a separate wave and can overshoot, which is why short edges need short leads or termination.

Switching a high-voltage circuit changes the voltage across the insulation quickly. The transient voltage across a series inductance is $V = L\,di/dt$, as for the loop inductance in [PCB design](../level-6/pcb-design.md). A large bus or a long cable can add a reflection that doubles the voltage at the far end.

## Series-connected semiconductor devices

Devices in series share the voltage only if their off-state voltage and dynamic switching match. Static balance uses equalizing resistors, and dynamic balance uses snubbers and gate timing.

**Worked example 398.** Three $1200\ \text{V}$ devices in series for a $3000\ \text{V}$ string have a $1000\ \text{V}$ share each, which is $17\%$ below their $1200\ \text{V}$ rating. A $10\%$ imbalance, with one device carrying $1100\ \text{V}$ and another $900\ \text{V}$, still keeps each device under $1200\ \text{V}$. A larger imbalance, or a voltage overshoot, would exceed the rating.

## Dynamic voltage balancing

**Worked example 399.** Two series devices turn on $20\ \text{ns}$ apart, with the voltage across the string falling at $10\ \text{V/ns}$. The first device to switch sees $20\cdot10 = 200\ \text{V}$ of voltage that the second has not yet shared. A turn-on delay matched to within a few nanoseconds keeps this unshared voltage small.

Dynamic balance makes the devices switch at the same instant. Timing mismatch between gate drives puts the first device to switch at a higher voltage. A common fix is a turn-on delay that the devices share, and an RC or RCD snubber across each device.

## High-power semiconductor modules

**Worked example 400.** A $3.3\ \text{kV}$ module carrying $500\ \text{A}$ with a $1.8\ \text{V}$ on-state drop dissipates $500\cdot1.8 = 900\ \text{W}$ of conduction loss per device. That heat must leave through the base plate at the module's thermal resistance, which sets the current limit.

A high-power module carries hundreds of amperes in a single package, with a base plate and insulated substrate. Its datasheet gives maximum current, voltage, junction temperature, and thermal resistance. The module's power is limited by its thermal path, covered in [Packaging and power modules](packaging-and-power-modules.md).

## Voltage-source HVDC and modular multilevel HVDC converters

A voltage-source HVDC converter controls active and reactive power at a DC link. Its power is $P = V_{dc} I_{dc}$, and its DC voltage is set by a modular multilevel converter (MMC) stack, covered in [Advanced technologies](../level-8/advanced-technologies.md).

**Worked example 401.** An HVDC link at $\pm 320\ \text{kV}$ (a $640\ \text{kV}$ pole-to-pole voltage) carrying $1\ \text{kA}$ transfers $P = 320\ \text{kV}\cdot1\ \text{kA} = 320\ \text{MW}$ per pole. The numbers are illustrative of the scale, not a specific project.

## HVDC converter fundamentals

**Worked example 402.** An HVDC pole at $500\ \text{kV}$ carrying $2\ \text{kA}$ transfers $P = V_{dc} I_{dc} = 500\,000\cdot2\,000 = 1\ \text{GW}$. The current rating and the insulation level both scale with this power, which is why HVDC converters are built from many series modules.

HVDC links use line-commutated converters (thyristors) or voltage-source converters (IGBT or IGCT stacks). Line-commutated converters need a strong AC grid to commutate, and voltage-source converters do not. The choice follows the grid strength and the power-flow needs.

## High-power busbar engineering

**Worked example 564.** A $2000\ \text{A}$ busbar of $100\ \text{mm}\times10\ \text{mm}$ has a current density of $2000/1000 = 2\ \text{A/mm}^2$. A density of this size is common for copper with forced cooling, but the real check is the temperature rise at the operating current, which the density alone does not show.

A busbar carries current with a current density $J = I/A$. Keep $J$ low enough that the temperature rise is acceptable, and keep the loop inductance low.

**Worked example 403.** A busbar of $50\ \text{mm} \times 5\ \text{mm}$ carries $1000\ \text{A}$. Its area is $250\ \text{mm}^2$, so $J = 1000/250 = 4\ \text{A/mm}^2$. Check the temperature rise at this density against the busbar's rating and the cooling available.

## Medium-voltage solid-state transformers

**Worked example 404.** A $10\ \text{kV}$ input divided across $5$ cells in each arm gives $2\ \text{kV}$ per cell if the sharing is even. Each cell must be rated above that share, with margin for imbalance, so the cell count follows from the input voltage and the device rating.

A medium-voltage SST steps the voltage between distribution levels through a high-frequency isolation stage. Its design requires series-connected devices or a modular stack, as described above, and it needs protection at medium voltage, which is stricter than at low voltage.

## High-voltage DC protection

A DC fault current rises quickly because there is little impedance to limit it. The current rise rate is

$$
\frac{di}{dt} = \frac{V}{L}
$$

**Worked example 405.** A $1\ \text{kV}$ voltage across a $100\ \text{mH}$ line gives $di/dt = 1000/0.1 = 10\ \text{kA/s}$. In $1\ \text{ms}$ the current reaches $10\ \text{kA}$. Protection must interrupt the fault within a few milliseconds, which requires a DC breaker or a converter that blocks the fault current.

## High-energy fault management

A fault in a high-energy system releases the energy stored in its inductors and capacitors. The energy in an inductor is $\tfrac{1}{2}LI^2$. Fault management limits this energy with fast breakers, surge arresters, and controlled discharge paths.

**Worked example 406.** A $100\ \text{mH}$ inductor carrying $10\ \text{kA}$ stores $\tfrac{1}{2}\cdot0.1\cdot10^8 = 5\times10^{7}\ \text{J}$, or $50\ \text{MJ}$. That energy must go somewhere when the breaker opens, which is why surge arresters are sized to absorb it.

## Medium-voltage converter design

**Worked example 603.** Stacking $1.7\ \text{kV}$ devices to hold a $9.3\ \text{kV}$ peak needs $9.3/1.7 = 5.5$, so $6$ devices at the bare rating. With a $20\%$ derating, each device holds $1.36\ \text{kV}$, and the stack needs $9.3/1.36 = 6.9$, or $7$ devices. The derating sets the count, not the voltage rating alone.

Medium-voltage converters serve distribution voltages from a few kilovolts up to tens of kilovolts. Insulation and semiconductor selection use the peak voltage, not the RMS value.

**Worked example 473.** A $6.6\ \text{kV}$ line-to-line grid has a peak of $6.6\sqrt{2} = 9.3\ \text{kV}$. A design for that grid must withstand at least $9.3\ \text{kV}$ of peak, with margin for transients.

## Practice problems

**Problem 1.** A $5\ \text{kV}$ potential is applied across a $2\ \text{mm}$ gap. Find the average field.

??? success "Solution"
    $E = 5\ \text{kV}/2\ \text{mm} = 2.5\ \text{kV/mm} = 2.5\ \text{MV/m}$.

**Problem 2.** A busbar is $60\ \text{mm}\times6\ \text{mm}$ and carries $1200\ \text{A}$. Find the current density.

??? success "Solution"
    Area $= 360\ \text{mm}^2$. $J = 1200/360 = 3.3\ \text{A/mm}^2$.

**Problem 3.** A $200\ \text{mH}$ inductor carries $4\ \text{kA}$. Find the stored energy.

??? success "Solution"
    $E = \tfrac{1}{2}\cdot0.2\cdot(4000)^2 = 1.6\times10^{6}\ \text{J} = 1.6\ \text{MJ}$.

## Checkpoint

Compute the average and local field stress of an insulation gap, the voltage share of series devices under a stated imbalance, and the energy a fault releases from an inductor.
