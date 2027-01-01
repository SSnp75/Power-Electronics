# Cross-disciplinary topics

A power product touches electrical, thermal, software, mechanical, and business concerns at once. The topics on this page sit across those areas. Each one affects whether a converter meets its requirements in the field.

## Power integrity

Power integrity keeps the voltage at every load within its tolerance during a transient. The impedance target from [System architecture and process](../level-8/system-architecture-process.md) sets the limit, and the decoupling capacitors, planes, and vias must keep the network below it over the frequency range of the load.

**Worked example 42.** A processor rail must hold $1\ \text{V}$ within $\pm50\ \text{mV}$ for a $5\ \text{A}$ load step. The target impedance is $0.05/5 = 10\ \text{m}\Omega$ across the load's frequency band.

Decoupling capacitors have an equivalent series inductance, so each one is effective only up to its self-resonant frequency, as in [Capacitors and energy storage](../level-9/capacitors-and-energy-storage.md). A mix of bulk, mid-range, and small ceramic capacitors covers the full band.

## High-current processor power delivery

**Worked example 43.** A load-line (adaptive voltage positioning) with $R_{LL} = 0.5\ \text{m}\Omega$ lowers the output from a $1.00\ \text{V}$ setpoint to $1.00 - 0.0005\cdot100 = 0.95\ \text{V}$ at $100\ \text{A}$. The deliberate $50\ \text{mV}$ drop reduces the voltage swing the processor sees during a load step, so the output capacitance can be smaller.

A high-current processor draws large, fast current steps. Multiphase regulators, short and wide paths, and many decoupling capacitors are the usual solution. The load-line (adaptive voltage positioning) intentionally lowers the output voltage with load, which reduces the peak power and the voltage excursion.

## Power electronics cybersecurity

**Worked example 44.** A device stores a rollback counter in one-time-programmable memory. Each release raises the counter. A device at counter $8$ refuses an image with counter $7$, so an attacker cannot reinstall an older, vulnerable firmware image even if its signature is valid.

A network-connected converter can be attacked through its communication, its firmware update, or its configuration. Protect it with:

- **Authenticated firmware updates:** each image is signed, and the device verifies the signature with a stored public key before it installs the image.
- **Rollback protection:** the device refuses to install an older, vulnerable image, using a monotonic counter.
- **Secure communication:** encrypted and authenticated links for remote control and telemetry.
- **Least privilege:** remote commands are limited to what operations need.
- **Threat modeling:** list the assets, the attackers, and the entry points, then test each one.

Cybersecurity failures can damage equipment as much as a hardware fault, so treat the security requirements as safety requirements where the converter can cause harm.

## Real-time communication

**Worked example 45.** On a $1\ \text{Mbit/s}$ bus, a $128$-bit frame takes $128\ \mu\text{s}$. Ten such frames per millisecond need $1.28\ \text{ms}$ of bus time, more than the millisecond available. The bus is overloaded, and the schedule must drop frames, lengthen the cycle, or use a faster bus.

Converters communicate over several buses, each with its own trade-offs:

- **CAN and CAN FD:** robust differential buses common in automotive and industrial systems. CAN FD carries larger payloads at higher data rates. The maximum bus length falls as the bit rate rises.
- **Modbus:** a simple master-slave protocol, over serial (RTU) or Ethernet (TCP).
- **EtherCAT and industrial Ethernet:** deterministic, high-speed protocols for motion and synchronized control.
- **PMBus:** a power-management protocol built on the SMBus physical layer, used for telemetry and configuration of point-of-load regulators. Its common clock is 100 kHz.

Check the bus specification for the limits that apply to your design. Bus length and bit rate depend on the cable and the transceiver.

## Requirements engineering

**Worked example 46.** A project has $100$ requirements, and a verification plan covers $85$ of them, so coverage is $85\%$. The $15$ uncovered requirements are open risks until each one has a verification method and a planned test.

A requirement is a testable statement of what the product must do. Each requirement needs an owner, a verification method, and a link to the design element that meets it. Change control records any change to a requirement and the effect on the others. Coverage is the share of requirements with a planned and executed verification.

## Environmental engineering

Environmental conditions change the converter's behavior:

- **Altitude:** air density falls with altitude, so fan cooling provides less heat removal. The standard atmosphere gives a density ratio of about $0.74$ at $3000\ \text{m}$, so a fan moves about $74\%$ of its sea-level mass flow at the same speed.
- **Humidity and condensation:** moisture can cause leakage and corrosion. Conformal coating and sealing help.
- **Contamination:** dust and salt change creepage performance and block airflow.
- **Vibration and shock:** connectors, solder joints, and heavy parts need mechanical support.
- **Corrosion and cooling-system degradation:** coolant and filters degrade over time, which raises the operating temperature.

**Worked example 47.** A cabinet designed for $300\ \text{W}$ at sea level with a fan that moves $74\%$ of its rated air at $3000\ \text{m}$ needs the airflow recalculated, because the temperature rise scales inversely with the mass flow. Without a larger fan or a lower heat load, the rise increases by about $1/0.74 = 1.35$.

## Sustainability and lifecycle assessment

Lifecycle assessment (LCA) accounts for the energy and materials used over a product's life: manufacturing, operation, and end of life. For a converter, operation often dominates. Its losses set the energy use:

**Worked example 48.** An average loss of $300\ \text{W}$ over a year is $300\cdot8760 = 2628\ \text{kWh}$. Halving the loss saves $1314\ \text{kWh}$ per year. Material selection and recyclability matter at end of life, and repairability extends the product's useful life.

## Design verification: worst-case, tolerance, corner, and fault injection

Design verification checks that the design meets its requirements under all conditions that it will see:

- **Worst-case circuit analysis:** combine tolerances at their limits that produce the worst output.
- **Tolerance analysis:** combine tolerances statistically, as in [Converter optimization](converter-optimization.md).
- **Corner testing:** test at the extremes of input voltage, temperature, and load.
- **Fault injection:** introduce a fault on purpose (an open sensor, a shorted gate, a lost communication frame) and check the response against the requirement.

**Worked example 49.** Three tolerances of $\pm5\%$, $\pm3\%$, and $\pm2\%$ stack to $10\%$ in the worst case and $6.2\%$ statistically. A worst-case requirement uses $10\%$.

## Power electronics economics

Lifecycle cost adds the purchase price to the discounted operating cost. For a constant annual energy cost $E_c$, the present value over $N$ years at discount rate $r$ is

$$
PV = E_c \cdot \frac{1 - (1+r)^{-N}}{r}
$$

**Worked example 50.** The $2628\ \text{kWh}$ per year from worked example 48 at $0.15$ per kWh costs $394$ per year. Over $10$ years at $5\%$, the annuity factor is $(1 - 1.05^{-10})/0.05 = 7.72$, so the present value is $394.2\cdot7.72 \approx 3044$. The energy cost can exceed the purchase price of a converter, which is why losses matter in the design.

Serviceability and technology trade studies also belong here. A converter that a technician can repair in the field may cost more to build but less over its life.

## PDN impedance

The allowed voltage ripple and the current step together set the target. **Worked example 520.** A rail allowed $\pm30\ \text{mV}$ with a $6\ \text{A}$ step needs $Z \le 0.03/6 = 5\ \text{m}\Omega$ across the load's band. The target applies over a frequency band, so a single low-frequency value does not prove the network works.

The power-distribution network must keep its impedance below the target $Z = \Delta V/\Delta I$ across the band of the load.

**Worked example 484.** A $50\ \text{mV}$ limit for a $5\ \text{A}$ step needs $Z \le 10\ \text{m}\Omega$ over that band.

## Transient load response

**Worked example 521.** A $2\ \text{A}$ step with a $2\ \mu\text{s}$ response and $200\ \mu\text{F}$ of capacitance droops by $2\cdot2\times10^{-6}/(2\times10^{-4}) = 0.02\ \text{V}$. Halving the response time or doubling the capacitance each halves the droop, and the two levers can be traded against cost and loop design.

A load step draws charge from the output capacitor until the converter responds, so the droop is approximately $\Delta V \approx \Delta I\,\Delta t/C$.

**Worked example 485.** A $5\ \text{A}$ step with $1\ \mu\text{s}$ of response time and $100\ \mu\text{F}$ of capacitance droops by $5\cdot10^{-6}/10^{-4} = 0.05\ \text{V}$.

## Verification matrix

**Worked example 522.** A product has $30$ requirements, and each requires one verification method. The matrix therefore has $30$ required cells. If $27$ of them name evidence, coverage is $27/30 = 90\%$. The three empty cells are the open items that the plan must close before release.

A verification matrix lists each requirement as a row and each verification method (test, analysis, inspection, demonstration) as a column. A cell is filled when it names the evidence for that requirement. Coverage is the share of filled cells among the requirements that need evidence.

## Qualification evidence

**Worked example 523.** A requirement of $85\%$ efficiency at $50\%$ load is evidenced by a test report that lists the unit serial number, the operating point, and the measured value of $86.2\%$. The margin is $1.2$ points. The report is accepted only because it traces to the requirement and the configuration under test.

Qualification evidence is the record that shows a requirement is met: a test report, an analysis with its inputs, or an inspection record. An evidence item is accepted only if it traces to a specific requirement and configuration.

## Advanced design verification

**Worked example 524.** A linear output depends on three parameters, each with a $\pm5\%$ tolerance. The worst case adds them to $15\%$, while the statistical (root-sum-square) estimate is $\sqrt{3\cdot5^2} = 8.7\%$. A worst-case requirement uses $15\%$, and a yield estimate uses $8.7\%$, so the verification plan states which one it applies.

Advanced verification combines worst-case circuit analysis, tolerance analysis, corner testing, and fault injection, as described above. Each method covers a different risk, so the plan names which risk each method closes.

## Practice problems

**Problem 1.** A rail must hold $\pm30\ \text{mV}$ for an $8\ \text{A}$ step. Find the target impedance.

??? success "Solution"
    $0.03/8 = 3.75\ \text{m}\Omega$.

**Problem 2.** An average loss of $150\ \text{W}$ runs for a year. Find the energy in kWh.

??? success "Solution"
    $150\cdot8760/1000 = 1314\ \text{kWh}$.

**Problem 3.** An annual energy cost of $1000$ over $5$ years at $4\%$. Find the present value.

??? success "Solution"
    Annuity factor: $(1 - 1.04^{-5})/0.04 = (1 - 0.8219)/0.04 = 4.452$. Present value: $4452$.

## Checkpoint

Compute a power-integrity target impedance, the annual energy of a loss, and the present value of an operating cost. Name the verification method that covers each requirement.
