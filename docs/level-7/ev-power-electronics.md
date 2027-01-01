# Electric vehicle power electronics

An electric vehicle (EV) has a high-voltage battery, a traction inverter that drives the motor, an onboard charger, and a DC-DC converter that supplies the 12 V or 48 V system. Each one is a power converter with its own efficiency, thermal, and safety demands. This page covers the main blocks and the calculations that size them.

## Traction inverter

The traction inverter converts the battery's DC voltage into three-phase AC for the motor. Modern traction inverters use SiC MOSFETs on 400 V or 800 V buses. Its key design points are:

- **Switching loss** at high frequency and high current, which drives the choice of SiC.
- **Thermal cycling** from the drive cycle, which sets the solder and bond-wire lifetime.
- **Motor control** by field-oriented control (FOC), covered in [Level 7](solar-grid-motor.md).

**Worked example 288.** A 100 kW traction inverter on a 400 V bus draws $100\,000/400 = 250\ \text{A}$ from the battery at full power, ignoring inverter losses. At 98% efficiency the input is $100/0.98 = 102\ \text{kW}$, and the loss is $2\ \text{kW}$, which must leave through the cold plate.

## Battery C-rate

**Worked example 555.** A $120\ \text{kW}$ discharge from a $60\ \text{kWh}$ pack is $120/60 = 2\ \text{C}$. A sustained 2 C discharge heats the cells, so the system checks the rate against the cell rating and the thermal limit before it allows the power.

The C-rate expresses power relative to battery energy. A battery with $E = 60\ \text{kWh}$ discharged at 100 kW runs at

$$
C\text{-rate} = \frac{P}{E} = \frac{100}{60} = 1.67\ \text{C}
$$

Higher C-rates heat the cells and reduce their usable life. The inverter and battery management system must limit current to the cells' rating.

## Range and energy use

**Worked example 554.** A $60\ \text{kWh}$ pack with a $10\%$ reserve has $54\ \text{kWh}$ usable. At $0.18\ \text{kWh/km}$ the range is $54/0.18 = 300\ \text{km}$, before temperature and auxiliary loads reduce it.

A rough range estimate divides battery energy by consumption per kilometer:

$$
\text{range} = \frac{E_{usable}}{c}
$$

For a vehicle with 60 kWh usable energy and 0.18 kWh/km, the ideal range is $60/0.18 = 333\ \text{km}$, before temperature, speed, and auxiliary loads. Efficiency changes in the inverter and motor matter directly to this number.

## Onboard charger

The onboard charger (OBC) converts AC from the grid into DC for the battery. It is a two-stage design: an AC-DC PFC stage (see [AC-DC converters](../level-3/ac-dc-rectifiers-pfc.md)) followed by an isolated DC-DC stage, often an LLC or DAB, which also charges the battery at the right voltage and current.

**Worked example 289.** A single-phase 230 V, 32 A charger delivers at most $230 \cdot 32 = 7.36\ \text{kW}$ at unity power factor. At 95% efficiency, the grid input is $7.36/0.95 = 7.75\ \text{kW}$.

## DC fast charging

A DC fast charger converts grid AC to DC outside the vehicle and delivers DC directly to the battery. Its power is set by the charger's rated voltage and current:

$$
P = V_{bat} \cdot I_{charge}
$$

**Worked example 290.** A 400 V battery charging at 250 A receives $400\cdot250 = 100\ \text{kW}$. The charger's power stage uses a high-power PFC and an isolated DC-DC stage. Its communication follows a standard such as ISO 15118 for vehicle-to-charger negotiation.

## Bidirectional charging and vehicle-to-grid

**Worked example 291.** Exporting $5\ \text{kW}$ for $2\ \text{h}$ from a $60\ \text{kWh}$ battery moves $10\ \text{kWh}$, which is $10/60 = 17\%$ of its capacity. Repeated deep cycling ages the battery, so the export schedule should respect the battery's warranty limits and state-of-charge window.

A bidirectional onboard or off-board charger can send battery energy back to the grid or to a home. Its converter must operate in both directions and meet grid-code limits on power quality and anti-islanding when it exports power.

## Automotive DC-DC converter

**Worked example 292.** A $2\ \text{kW}$ DC-DC converter from a $400\ \text{V}$ battery to a $12\ \text{V}$ rail at $90\%$ efficiency draws about $2000/(0.9\cdot400) = 5.6\ \text{A}$ from the battery. Its $12\ \text{V}$ output carries $2000/12 = 167\ \text{A}$, so the low-voltage busbars and connectors must be rated for that current.

The DC-DC converter steps the traction battery down to the 12 V or 48 V low-voltage system. It is an isolated converter, usually a phase-shifted full bridge or an LLC, and it must keep the low-voltage rail stable during large load steps and battery voltage changes.

## High-voltage interlocks

**Worked example 293.** A low-current interlock loop is driven at $5\ \text{V}$ through $500\ \Omega$, so it carries $10\ \text{mA}$. One open connector drops the current to zero, and the monitor opens the high-voltage contactors within its response time. The current is kept small so that the loop itself is not a hazard.

A high-voltage interlock loop (HVIL) is a low-current signal loop that passes through every high-voltage connector. If a connector opens, the HVIL breaks and the system disconnects the high-voltage bus. The HVIL is a safety signal, separate from the power path, and its loss must cut the high-voltage contactors.

## Automotive EMC and functional safety

**Worked example 294.** A unit tested at an immunity level of $100\ \text{V/m}$ shows a function failure only at $120\ \text{V/m}$. Its immunity margin is $120/100 = 1.2$, or $20\log_{10}1.2 = 1.6\ \text{dB}$. A margin that small leaves little room for production spread, so the design needs more shielding or filtering.

EV converters must meet automotive EMC standards, such as CISPR 25 for conducted and radiated emissions from vehicle components, and ISO 11452 for immunity. The functional safety standard for electric drive systems is ISO 26262, with a target integrity level set by a hazard analysis, as covered in [Protection and safety](../level-6/protection-and-safety.md).

## Motor-drive inverter, regenerative braking, auxiliary power supplies, and power distribution units

**Worked example 601.** A $150\ \text{kW}$ drive at $95\%$ efficiency draws $158\ \text{kW}$ from a $400\ \text{V}$ bus, which is a bus current of $158\,000/400 = 395\ \text{A}$. The bus conductors, fuses, and contactors are sized for that current, not for the $150\ \text{kW}$ shaft output.

**Worked example 295.** A $150\ \text{kW}$ motor at $95\%$ inverter efficiency draws $150/0.95 = 158\ \text{kW}$ from the bus when motoring. When regenerating $80\ \text{kW}$ of mechanical power, the bus receives $80\cdot0.95 = 76\ \text{kW}$. Regenerative energy is therefore smaller than the energy drawn for the same motion.

The traction inverter is a motor-drive inverter, the same class of converter covered in [Motor drives](motor-drives.md).

## Regenerative braking, auxiliary power supplies, and power distribution units

**Worked example 296.** An auxiliary DC-DC supplying $12\ \text{V}$ at $30\ \text{A}$ delivers $360\ \text{W}$. At $90\%$ efficiency it draws $400\ \text{W}$ from the $400\ \text{V}$ traction battery. Over a $2\ \text{h}$ drive that is $0.8\ \text{kWh}$, which reduces the usable range.

When the vehicle slows, the motor runs as a generator, and the traction inverter returns the energy to the battery through its regenerative path. The braking torque is limited by the battery's charge rate and by the motor's speed, so the brake blend uses friction brakes above the limit.

An auxiliary power supply feeds the 12 V or 48 V low-voltage loads from the DC-DC converter. A power distribution unit (PDU) holds the fuses, contactors, and precharge circuit that connect the high-voltage bus to each load, and it is the place where the protection in [Protection and functional safety](../level-6/protection-and-safety.md) meets the vehicle.

## Automotive functional safety

**Worked example 297.** A safety monitor compares the torque command with the measured torque and trips when they differ by more than $10\%$. A $15\%$ error exceeds the window and trips the monitor. A $5\%$ error does not, so the window sets the smallest fault the monitor can catch.

Automotive functional safety follows ISO 26262, with integrity levels from ASIL A to ASIL D, set by a hazard analysis of the vehicle function. A hazard that can cause injury at high speed, such as unintended torque, sets a high level and requires redundant, independent safety monitoring.

## Practice problems

**Problem 1.** A 60 kWh battery is used at 30 kW. Find the C-rate.

??? success "Solution"
    $C\text{-rate} = 30/60 = 0.5\ \text{C}$.

**Problem 2.** A traction inverter runs at 97% efficiency and delivers 80 kW to the motor. Find the battery power and the inverter loss.

??? success "Solution"
    Battery power: $80/0.97 = 82.5\ \text{kW}$ (the motor is the output, the battery the input when driving).

    Loss: $82.5 - 80 = 2.5\ \text{kW}$. Check the cooling plan against this loss, not the output power.

**Problem 3.** An onboard charger draws 16 A from a 230 V single-phase supply. Find the output power at 94% efficiency.

??? success "Solution"
    Input power: $230\cdot16 = 3.68\ \text{kW}$.

    Output power: $3.68\cdot0.94 = 3.46\ \text{kW}$.

**Problem 4.** A DC fast charger delivers 350 A into a 800 V battery. Find its power. If the charger is 96% efficient, find the grid input power.

??? success "Solution"
    Output power: $800\cdot350 = 280\ \text{kW}$.

    Grid input: $280/0.96 = 291.7\ \text{kW}$.

## Checkpoint

Size a traction inverter's input current and loss from its power and efficiency. Explain how a two-stage onboard charger and a DC fast charger differ in where the conversion happens.
