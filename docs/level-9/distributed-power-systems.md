# Multi-converter and distributed power systems

A modern system often has many converters sharing a bus: several power supplies in parallel, a chain of stages, or a distributed network of sources and loads. This page covers how these converters share current, how a master and slaves are coordinated, how a shared DC bus stays stable, and how faults and power routing propagate through the system.

## Cascaded and parallel converter architectures

**Worked example 381.** Two cascaded stages at $95\%$ and $93\%$ efficiency give an overall efficiency of $0.95\cdot0.93 = 88.4\%$. A cascade is only as efficient as the product of its stages, which is why the number of stages is a design decision.

In a cascade, one converter's output feeds the next. In a parallel architecture, several converters share one load. Parallel converters improve reliability and let a system grow with load, but they need current sharing to avoid overloading one unit.

## Current-sharing techniques

Three methods are common:

- **Active current sharing:** converters exchange current information over a bus and adjust their references to match.
- **Droop-based current sharing:** each converter lowers its output voltage as its current rises, with no communication. Matched droop coefficients share the load in proportion to ratings. Its accuracy is limited by the droop and the cable resistance.
- **Master-slave control:** one converter sets the current reference and the others follow.

**Worked example 382.** Three converters rated $100\ \text{A}$, $100\ \text{A}$, and $50\ \text{A}$ share $250\ \text{A}$ in proportion to their ratings. Each takes its rating divided by the total rating, $250\ \text{A}$, so the shares are $100\ \text{A}$, $100\ \text{A}$, and $50\ \text{A}$, which is full load for every unit.

## Master-slave control

**Worked example 383.** A master sets a $100\ \text{A}$ reference, and four slaves follow it. Each slave delivers $100/4 = 25\ \text{A}$. If the master fails, the slaves have no reference and the fallback must switch them to droop sharing at the same total.

In master-slave control, the master converter sets the current reference for the slaves. Its failure is a single point of failure, so a system with high availability needs a backup master or a fallback to droop sharing.

## Distributed control

**Worked example 384.** Two controllers each estimate the total load: one gets $40\ \text{A}$ and the other $60\ \text{A}$. Exchanging the estimates and averaging gives $50\ \text{A}$ at both, and each controller sets its share from that common value.

In distributed control, every converter runs its own controller and shares information with its neighbors. It avoids a single controller but needs a communication network and a protocol for conflicts.

## DC bus stability

**Worked example 385.** A $48\ \text{V}$ bus feeds two constant-power loads of $100\ \text{W}$ each. Each has $Z_{in} = -48^2/100 = -23\ \Omega$. In parallel they give $-11.5\ \Omega$, which the source's output impedance must stay below in magnitude.

A shared DC bus is stable when the source impedance is small compared with the load impedance, as explained in [Nonlinear dynamics and converter stability](nonlinear-dynamics-stability.md). Each converter on the bus must pass the impedance criterion with respect to the others.

## DC microgrid protection

**Worked example 386.** A $400\ \text{V}$ step across a $50\ \mu\text{H}$ branch gives a fault current rise of $di/dt = V/L = 400/(5\times10^{-5}) = 8\ \text{A/}\mu\text{s}$. In $10\ \mu\text{s}$ the fault current reaches $80\ \text{A}$ from the branch alone, which sets the breaker's required speed.

A DC microgrid's fault current rises quickly, because its inductance is small. Protection uses fast DC breakers or current-limiting converter control, and it must discriminate between the faulted branch and healthy branches. The DC fault energy calculation in [High-voltage and high-power converter engineering](high-voltage-high-power.md) shows the scale.

## Multiport converter architectures

**Worked example 387.** A multiport converter draws $2\ \text{kW}$ from port A and $1\ \text{kW}$ from port B, with $95\%$ conversion efficiency. The output port receives $3\cdot0.95 = 2.85\ \text{kW}$. Each port's power reference must sum to the output plus losses, or the internal energy storage absorbs the difference.

A multiport converter, covered in [Advanced technologies](../level-8/advanced-technologies.md), connects several sources and loads through one stage. Its control must coordinate the power flow between all ports so that one port's change does not upset the others.

## Power routing

**Worked example 388.** A $3\ \text{kW}$ load can be served by $2\ \text{kW}$ from a battery and $1\ \text{kW}$ from the grid. The routing algorithm chooses that split when the battery's state of charge allows $2\ \text{kW}$ for the duration, and the grid covers the rest within its import limit.

Power routing decides which source serves which load. A routing algorithm considers the available sources, their costs, and the state of charge of the storage, and it sets the power references for each converter.

## Distributed energy management

**Worked example 389.** A forecast of $5\ \text{kW}$ from PV against a $4\ \text{kW}$ load leaves a $1\ \text{kW}$ surplus. The energy management system sends that surplus to the battery if its charge limit allows, and exports it otherwise, within the export limit.

An energy management system coordinates many sources and storages across a site. As in [Renewable energy converters](../level-7/renewable-energy-converters.md), it sets each converter's reference from forecasts and limits, and it must do so with communication that tolerates delays and losses.

## Converter interoperability

**Worked example 390.** Two converters rated $100\ \text{A}$ share a $100\ \text{A}$ load. A $2\%$ rating mismatch in their reference gains gives a $2\ \text{A}$ difference in their outputs. That difference must stay within each unit's rating, so the sharing tolerance is part of the specification.

Converters from different vendors on one bus must agree on a common protocol for current sharing, fault signaling, and telemetry. The communication standards in [Cross-disciplinary topics](../level-10/cross-disciplinary.md) cover the usual choices.

## Power-system impedance interactions

**Worked example 391.** A source with $0.5\ \Omega$ output impedance feeds a load with $2\ \Omega$ input impedance. The ratio $|Z_{in}|/|Z_o| = 4$ exceeds one, so the interaction passes the impedance criterion with margin. A model of the cable between them is needed if the cable adds impedance at the frequencies of concern.

Each converter's impedance interacts with the others' and with the cables. A system model that includes the cables, the converters, and the loads shows the interactions that a single-converter model misses.

## Fault propagation

**Worked example 392.** Four $25\ \text{A}$ converters share a $100\ \text{A}$ load. If one fails, the three survivors carry $100/3 = 33.3\ \text{A}$ each, which is $33\%$ above their rating. Their protection must either limit the current or shed load, or the failure propagates into the other converters.

A fault in one converter can propagate to the others through the shared bus. Limit the propagation with current-limiting control, fault isolation switches, and zone-based protection, as covered in [System architecture and process](../level-8/system-architecture-process.md).

## Distributed power monitoring

**Worked example 393.** Sixteen nodes each report four channels of $16$-bit values at $10\ \text{Hz}$. The data rate is $16\cdot4\cdot16\cdot10 = 10\,240\ \text{bit/s}$, about $10\ \text{kbit/s}$. That fits a $100\ \text{kbit/s}$ monitoring bus with room for diagnostic messages.

Monitoring reports each converter's voltage, current, and temperature to a central point. Sample rates and data volume must fit the bus, as in the telemetry example in the architecture page.

## Modular power-system architecture

A modular architecture uses identical converter modules that can be added or removed. Its benefits are scalability, spares, and redundancy, and its cost is the extra sharing and control complexity.

**Worked example 394.** A system of $N = 4$ modules, each $25\ \text{kW}$, supplies $80\ \text{kW}$ with $N+1$ redundancy, so one module can fail and the remaining three supply $75\ \text{kW}$. That is below $80\ \text{kW}$, so the design needs a fifth module. With $N+1$ of five modules, the four survivors supply $100\ \text{kW}$.

## Cascaded converter architecture

**Worked example 576.** Three stages at $98\%$ each give an overall efficiency of $0.98^3 = 94.1\%$. The third stage adds loss at the same rate as the first, so the cascade's total loss grows faster than its stage count suggests.

In a cascade, one converter's output feeds the next. The overall efficiency is the product of the stage efficiencies, $\eta = \eta_1\eta_2\cdots\eta_n$, so each added stage must earn its loss.

## Parallel converter operation

**Worked example 589.** Two $100\ \text{A}$ converters sharing $150\ \text{A}$ that carry $80\ \text{A}$ and $70\ \text{A}$ run at $80\%$ and $70\%$ of rating. The unbalance of $10\ \text{A}$ is the sharing error, and the unit at $80\%$ must be checked against its derating.

Parallel converters share one load. Each must carry its share within its rating.

**Worked example 476.** Three $50\ \text{A}$ converters sharing $120\ \text{A}$ each carry $40\ \text{A}$, which is $80\%$ of their rating. The remaining headroom is the margin against one unit failing.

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
