# Renewable energy power electronics

Renewable sources and storage connect to the grid or to a local bus through power converters. This page covers the converter types for solar, wind, and batteries, the grid interface rules that govern them, microgrid control, and energy management. It extends the [solar, grid, and motor drives](solar-grid-motor.md) page.

## Solar PV converters

A PV module produces a DC voltage and current that depend on irradiance and temperature. Its output has one maximum power point, which a converter must track (see [Maximum power point tracking](solar-grid-motor.md)).

Three architectures are common:

- **String inverter:** several modules in series form a string at $600$ to $1000\ \text{V}$ DC, feeding one central inverter. It is cost-effective, but partial shading on one module reduces the whole string.
- **Microinverter:** one small inverter per module, which gives each module its own MPPT and an AC output. It isolates shading and mismatch, at a higher cost per watt.
- **Hybrid inverter:** combines a PV input with a battery port, so the same converter charges the battery, supplies the load, and exports to the grid.

**Worked example 317.** A string of $12$ modules at $40\ \text{V}$ maximum power point voltage each gives $480\ \text{V}$ at the string terminals. If one module is fully shaded, its bypass diode conducts and removes that module from the series path. The string voltage drops by about $40\ \text{V}$, and the string current stays near its unshaded value, so the loss is roughly one module's share of the power. Without a bypass diode, the shaded module would limit the current of the whole string, so the loss would far exceed one module's share.

## Battery energy storage converters

A battery converter is a bidirectional DC-DC or DC-AC stage. Its power is $P = VI$, and its rating is often stated as a C-rate, as in [EV power electronics](ev-power-electronics.md). A grid-connected battery converter needs two things beyond its power stage: a state-of-charge limit, so the battery does not over-discharge or over-charge, and a grid interface that meets the interconnection standard.

**Worked example 318.** A $10\ \text{kWh}$ battery discharged at $2\ \text{kW}$ for $3$ hours delivers $6\ \text{kWh}$. If it starts at $90\%$ state of charge, it ends at $90 - 60 = 30\%$.

## Wind power converters

A wind turbine's power is

$$
P = \tfrac{1}{2}\rho A v^3 C_p
$$

where $\rho$ is air density, $A$ the swept area, $v$ the wind speed, and $C_p$ the power coefficient, which is at most about $0.59$ (the Betz limit).

**Worked example 319.** A turbine with $40\ \text{m}$ radius ($A = 5027\ \text{m}^2$) at $v = 10\ \text{m/s}$ and $C_p = 0.45$ with $\rho = 1.225\ \text{kg/m}^3$:

$$
P = 0.5\cdot1.225\cdot5027\cdot1000\cdot0.45 \approx 1.39\ \text{MW}
$$

Two converter types are common:

- **Full-power converter:** the generator's whole output passes through a converter. It gives full control and grid support, with a converter rated for the full power.
- **Doubly-fed induction generator (DFIG):** the rotor winding connects through a partial-power converter, rated for roughly the slip power. A slip of $30\%$ needs a converter rated near $0.3$ of the turbine power.

## DC microgrids

**Worked example 320.** A $400\ \text{V}$ bus with a converter droop resistance of $0.1\ \Omega$ carrying $20\ \text{A}$ settles at $V = 400 - 0.1\cdot20 = 398\ \text{V}$. Converters with matched droop resistances share the load without communication, but each one's bus voltage moves with its current.

A DC microgrid has a common DC bus with sources, storage, and loads on converters. Bus voltage is the control signal. Converters regulate the bus, and each converter's droop sets how its share of the load changes with bus voltage.

## Microgrids and droop control

An islanded microgrid has no grid to set its frequency and voltage, so its inverters share the load with droop control:

$$
f = f_0 - m_P P, \qquad V = V_0 - m_Q Q
$$

where $m_P$ and $m_Q$ are the droop coefficients. Each inverter reduces its frequency as its real power rises, and its voltage as its reactive power rises. Inverters with matched droop coefficients share the load in proportion to their ratings.

**Worked example 321.** A droop of $m_P = 1\times10^{-4}\ \text{Hz/W}$ lowers the frequency by $0.5\ \text{Hz}$ at $5\ \text{kW}$ (since $1\times10^{-4}\cdot5000 = 0.5$). A $50\ \text{Hz}$ system then operates at $49.5\ \text{Hz}$ at full load.

## Grid synchronization

**Worked example 322.** A frequency error of $0.2\ \text{Hz}$ makes the phase reference drift at $360\cdot0.2 = 72^\circ$ per second. A PLL must have enough bandwidth to track this drift with only a small residual phase error.

A grid-following inverter needs the grid's phase and frequency. A phase-locked loop (PLL) tracks them. A synchronous-reference-frame PLL (SRF-PLL) transforms the grid voltage into the rotating frame and drives the angle so that the quadrature component is zero. It must stay stable during grid faults and distorted voltage, which is why its bandwidth is set with care.

## Grid support functions

**Worked example 323.** A volt-VAR curve that injects $2\ \text{pu}$ of reactive power per $1\ \text{pu}$ of voltage deviation gives $Q = 2\cdot0.05 = 0.1\ \text{pu}$ for a $5\%$ voltage dip. The inverter's reactive capability must cover the largest expected deviation at full real power.

Grid codes require converters to support the grid:

- **Reactive power control:** the inverter adjusts reactive power to hold its terminal voltage within a band, using a volt-VAR or fixed power-factor setting.
- **Low-voltage ride-through (LVRT):** the inverter stays connected during a short voltage dip and supplies reactive current to support the voltage.
- **Frequency response:** the inverter reduces or increases power as the frequency moves outside a band.

The required behavior depends on the grid code in your market, so confirm the specific requirements before you design.

## Anti-islanding

**Worked example 324.** A passive check watches voltage and frequency against fixed windows. If the local load is matched to the inverter's output within $\pm1\%$ in real power and reactive power, the voltage and frequency barely move after the grid opens, and the passive check does not trip. That gap is the non-detection zone, and an active method must cover it.

Islanding happens when an inverter keeps supplying a local load after the grid is lost. The interconnection standard, such as IEEE 1547 in the United States, requires the inverter to detect islanding and stop exporting within a stated time. Detection can be passive (monitoring voltage and frequency) or active (injecting a small disturbance and watching for the response). Active methods detect islanding reliably when the local load is close to the inverter's output.

## Energy management

**Worked example 325.** A $10\ \text{kWh}$ battery with a $20\%$ reserve has $8\ \text{kWh}$ of usable energy. A $2\ \text{kW}$ load for $3\ \text{h}$ uses $6\ \text{kWh}$, which leaves $2\ \text{kWh}$ above the reserve. The energy management system would shed or reschedule loads before the reserve is reached.

An energy management system (EMS) schedules the sources, storage, and loads to meet a goal: self-consumption, cost reduction, or backup. The EMS sets each converter's power reference from forecasts and the state of charge. Its limits come from the battery's power and energy ratings and from the grid-export limit.

## Solar photovoltaic converters, hybrid solar inverters, and bidirectional battery converters

**Worked example 326.** A hybrid inverter receives $5\ \text{kW}$ from PV while the load draws $4\ \text{kW}$. The $1\ \text{kW}$ surplus charges the battery if its state of charge is below the charge limit. If the battery is full, the surplus exports to the grid within the export limit, or it is curtailed.

A solar photovoltaic converter is any power stage that takes the PV output and delivers it to a load or grid. The architectures above (string, micro, and hybrid) are the common choices.

A hybrid solar inverter adds a battery port to a PV inverter. Its control decides, each moment, whether PV power charges the battery, supplies the load, or exports to the grid, using the energy management rules above.

A bidirectional battery converter charges the battery from the bus and discharges it back. It uses the same topology in both directions, as described for bidirectional DC-DC converters in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md), with control that switches modes smoothly.

## Practice problems

**Problem 1.** A string of $14$ modules at $36\ \text{V}$ maximum power point voltage each. Find the string voltage.

??? success "Solution"
    $14\cdot36 = 504\ \text{V}$.

**Problem 2.** A $20\ \text{kWh}$ battery at $80\%$ state of charge supplies $4\ \text{kW}$ for $2.5$ hours. Find the energy delivered and the final state of charge.

??? success "Solution"
    Energy: $4\cdot2.5 = 10\ \text{kWh}$. Change in state of charge: $10/20 = 50\%$. Final: $80 - 50 = 30\%$.

**Problem 3.** A turbine with $30\ \text{m}$ radius runs at $8\ \text{m/s}$ with $C_p = 0.4$ and $\rho = 1.225\ \text{kg/m}^3$. Find the power.

??? success "Solution"
    $A = \pi\cdot30^2 = 2827\ \text{m}^2$. $P = 0.5\cdot1.225\cdot2827\cdot512\cdot0.4 = 355\ \text{kW}$.

    Check: $0.5\cdot1.225 = 0.6125$; $0.6125\cdot2827 = 1731$; $1731\cdot512 = 886\,200$; $\times0.4 = 354\,500\ \text{W}$.

**Problem 4.** A $50\ \text{Hz}$ microgrid has two inverters with $m_P = 2\times10^{-4}\ \text{Hz/W}$ and $4\times10^{-4}\ \text{Hz/W}$. Both operate at a common frequency of $49.7\ \text{Hz}$. Find the power each inverter delivers and the total.

??? success "Solution"
    Frequency drop: $0.3\ \text{Hz}$.

    Inverter 1: $P_1 = 0.3/(2\times10^{-4}) = 1500\ \text{W}$. Inverter 2: $P_2 = 0.3/(4\times10^{-4}) = 750\ \text{W}$. Total: $2250\ \text{W}$.

    The inverter with the larger droop coefficient delivers less power at the same frequency, so the two share the load in inverse proportion to their droop settings.

## Checkpoint

Explain why a string inverter and a microinverter respond differently to shading. Compute wind power from the swept area and $C_p$, and the frequency shift of a droop-controlled microgrid at a given load.
