# Multi-converter and distributed power systems

A modern system often has many converters sharing a bus: several power supplies in parallel, a chain of stages, or a distributed network of sources and loads. This page covers how these converters share current, how a master and slaves are coordinated, how a shared DC bus stays stable, and how faults and power routing propagate through the system.

## Cascaded and parallel converter architectures

In a cascade, one converter's output feeds the next. In a parallel architecture, several converters share one load. Parallel converters improve reliability and let a system grow with load, but they need current sharing to avoid overloading one unit.

## Current-sharing techniques

Three methods are common:

- **Active current sharing:** converters exchange current information over a bus and adjust their references to match.
- **Droop-based current sharing:** each converter lowers its output voltage as its current rises, with no communication. Matched droop coefficients share the load in proportion to ratings. Its accuracy is limited by the droop and the cable resistance.
- **Master-slave control:** one converter sets the current reference and the others follow.

**Worked example 39.** Three converters rated $100\ \text{A}$, $100\ \text{A}$, and $50\ \text{A}$ share $250\ \text{A}$ in proportion to their ratings. Each takes its rating divided by the total rating, $250\ \text{A}$, so the shares are $100\ \text{A}$, $100\ \text{A}$, and $50\ \text{A}$, which is full load for every unit.

## Master-slave control

In master-slave control, the master converter sets the current reference for the slaves. Its failure is a single point of failure, so a system with high availability needs a backup master or a fallback to droop sharing.

## Distributed control

In distributed control, every converter runs its own controller and shares information with its neighbors. It avoids a single controller but needs a communication network and a protocol for conflicts.

## DC bus stability

A shared DC bus is stable when the source impedance is small compared with the load impedance, as explained in [Nonlinear dynamics and converter stability](nonlinear-dynamics-stability.md). Each converter on the bus must pass the impedance criterion with respect to the others.

## DC microgrid protection

A DC microgrid's fault current rises quickly, because its inductance is small. Protection uses fast DC breakers or current-limiting converter control, and it must discriminate between the faulted branch and healthy branches. The DC fault energy calculation in [High-voltage and high-power converter engineering](high-voltage-high-power.md) shows the scale.

## Multiport converter architectures

A multiport converter, covered in [Advanced technologies](../level-8/advanced-technologies.md), connects several sources and loads through one stage. Its control must coordinate the power flow between all ports so that one port's change does not upset the others.

## Power routing

Power routing decides which source serves which load. A routing algorithm considers the available sources, their costs, and the state of charge of the storage, and it sets the power references for each converter.

## Distributed energy management

An energy management system coordinates many sources and storages across a site. As in [Renewable energy converters](../level-7/renewable-energy-converters.md), it sets each converter's reference from forecasts and limits, and it must do so with communication that tolerates delays and losses.

## Converter interoperability

Converters from different vendors on one bus must agree on a common protocol for current sharing, fault signaling, and telemetry. The communication standards in [Cross-disciplinary topics](../level-10/cross-disciplinary.md) cover the usual choices.

## Power-system impedance interactions

Each converter's impedance interacts with the others' and with the cables. A system model that includes the cables, the converters, and the loads shows the interactions that a single-converter model misses.

## Fault propagation

A fault in one converter can propagate to the others through the shared bus. Limit the propagation with current-limiting control, fault isolation switches, and zone-based protection, as covered in [System architecture and process](../level-8/system-architecture-process.md).

## Distributed power monitoring

Monitoring reports each converter's voltage, current, and temperature to a central point. Sample rates and data volume must fit the bus, as in the telemetry example in the architecture page.

## Modular power-system architecture

A modular architecture uses identical converter modules that can be added or removed. Its benefits are scalability, spares, and redundancy, and its cost is the extra sharing and control complexity.

**Worked example 40.** A system of $N = 4$ modules, each $25\ \text{kW}$, supplies $80\ \text{kW}$ with $N+1$ redundancy, so one module can fail and the remaining three supply $75\ \text{kW}$. That is below $80\ \text{kW}$, so the design needs a fifth module. With $N+1$ of five modules, the four survivors supply $100\ \text{kW}$.

## Practice problems

**Problem 1.** Two converters rated $60\ \text{A}$ and $40\ \text{A}$ share $80\ \text{A}$ in proportion to their ratings. Find each share.

??? success "Solution"
    Total rating $100\ \text{A}$. Shares: $80\cdot60/100 = 48\ \text{A}$ and $80\cdot40/100 = 32\ \text{A}$.

**Problem 2.** A six-module system of $20\ \text{kW}$ each supplies $100\ \text{kW}$. Can it survive one module failure?

??? success "Solution"
    With one failed, five modules supply $5\cdot20 = 100\ \text{kW}$, exactly the load. It survives with no margin.

**Problem 3.** Two converters have droop coefficients $0.02$ and $0.04\ \Omega$ and share $60\ \text{A}$ equally by voltage. Find the split.

??? success "Solution"
    Equal output voltage means equal droop drop: $0.02 I_1 = 0.04 I_2$, so $I_1 = 2I_2$. With $I_1 + I_2 = 60$, $I_2 = 20\ \text{A}$ and $I_1 = 40\ \text{A}$. The converter with the smaller droop coefficient takes the larger share.

## Checkpoint

Compute the current share of parallel converters by rating and by droop, and check the redundancy margin of a modular system under one failure.
