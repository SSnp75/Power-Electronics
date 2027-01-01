# System architecture and engineering process

A power architecture is decided by a process as much as by circuits. This page covers the system-level steps that sit around the converter designs: decomposing requirements, power distribution, isolation and fault containment, the split between hardware and firmware, telemetry, protection coordination, verification and test planning, manufacturing test, lifecycle gates, design reviews, risk management, and technology selection.

## Requirements decomposition

Start from system-level requirements, such as input range, output rails, efficiency, holdup time, and environmental limits. Break each one into subsystem requirements, and trace each subsystem requirement to the system requirement it supports.

A traceability matrix records the link, so that a change in one requirement shows its effect on every dependent requirement. Each requirement needs a measurable pass criterion. "Efficient" is not a requirement. "$\ge 92\%$ at $50\%$ load and $230\ \text{V}$ input" is.

## Power budgeting and distribution

The power budget is covered in [Architecture trade-offs](architecture-tradeoffs.md). The distribution network has its own requirement: the voltage at every load must stay within tolerance during a transient. Its impedance target is

$$
Z_{target} = \frac{\Delta V_{max}}{\Delta I_{step}}
$$

**Worked example 349.** A rail must hold $\pm 50\ \text{mV}$ during a $2\ \text{A}$ load step. The target impedance is $0.05/2 = 25\ \text{m}\Omega$. Every capacitor, trace, and plane between the converter and the load must keep the network below this impedance across the frequency band of the load step.

## Topology trade studies

A trade study compares candidate topologies against weighted criteria. Each criterion gets a weight that sums to $1$, and each candidate gets a score. The weighted total is the basis for the decision.

**Worked example 350.** Two topologies are scored $1$ to $5$ on efficiency (weight $0.4$), cost (weight $0.3$), size (weight $0.2$), and complexity (weight $0.1$).

| Criterion | Weight | Topology A | Topology B |
|---|---|---|---|
| Efficiency | 0.4 | 4 | 5 |
| Cost | 0.3 | 5 | 3 |
| Size | 0.2 | 3 | 4 |
| Complexity | 0.1 | 5 | 2 |
| Weighted total | | 4.2 | 3.9 |

Topology A wins by $0.3$. Check the result against the weights: if cost rose to a weight of $0.5$ and efficiency fell to $0.2$, the winner would change. A close margin like this one means the decision depends on the weights, so confirm the weights with the customer before you choose.

## Efficiency versus power density, cost versus performance, and reliability versus complexity

**Worked example 351.** Raising the switching frequency from $300$ to $600\ \text{kHz}$ halves the required inductance, since $L \propto 1/f$. If the device's energy per transition stays the same, the switching loss doubles. The density gain is real, and the efficiency cost must be checked against the loss budget before the frequency is chosen.

These are the main trade-offs in every architecture. Each one has a direction and a limit:

- **Efficiency versus power density:** higher frequency raises density and switching loss, so the best point depends on the load profile.
- **Cost versus performance:** better devices and magnetics cost more. Spend where the performance limit sits, not evenly across the design.
- **Reliability versus complexity:** redundancy and extra protection raise reliability and also add parts that can fail. Count the added failure modes before you add them.

## Thermal architecture

The thermal architecture sets the cooling method and airflow for the whole system. The air temperature rise follows from the heat load and the airflow:

$$
\Delta T = \frac{P}{\rho\, c_p\, Q}
$$

with $\rho c_p \approx 1200\ \text{J/(m}^3\text{·K)}$ for air and $Q$ in m³/s.

**Worked example 352.** A $500\ \text{W}$ system with $Q = 0.01\ \text{m}^3/\text{s}$ of airflow sees $\Delta T = 500/(1200\cdot0.01) = 42\ \text{K}$. That rise may be too large, so the airflow, the heat load, or the layout must change.

## EMI architecture

**Worked example 353.** A system requires $20\ \text{dB}$ of conducted attenuation. The architecture allocates $12\ \text{dB}$ to the input filter and $8\ \text{dB}$ to layout and grounding. Allocating the budget early shows which block must improve if the measured total falls short.

The EMI architecture places the noisy and the quiet parts of a system apart. It decides where the input filter sits, how the switching planes are laid out, and how the chassis is bonded. Its purpose is to keep each filter's job small, which is how EMI design stays manageable across a system.

## Isolation architecture

**Worked example 354.** A barrier with a $5\ \text{kV}$ rating and a $2\ \text{kV}$ working voltage has a margin factor of $5/2 = 2.5$. The margin must cover the transients and the aging of the insulation over the product life, and the standard sets the minimum values for each case.

Isolation separates circuits that must not share a potential, such as mains and user-accessible parts. The isolation barrier must meet a required insulation rating, which the applicable safety standard sets, along with creepage and clearance distances (see [PCB design](../level-6/pcb-design.md)). The architecture decides how many barriers there are, where they sit, and which signals must cross them, for example by a digital isolator, an optocoupler, or a transformer.

## Fault containment

**Worked example 355.** A common rule sizes a branch fuse at about $125\%$ of its continuous load. An $8\ \text{A}$ load therefore uses a $10\ \text{A}$ fuse, so a short in that branch opens the fuse rather than disturbing the bus. Confirm the rule against the wiring and the applicable code.

A fault should stay in the smallest part of the system that can contain it. Fault zones use fuses, isolation switches, and current-limited buses, so that a short in one load does not take down the whole supply. The containment plan is verified by fault injection, as in [Protection and functional safety](../level-6/protection-and-safety.md).

## Redundancy strategies

**Worked example 356.** Two independent units with availability $0.99$ in parallel, where either can carry the load, have availability $1 - 0.01^2 = 0.9999$. Their combined downtime is $1/100$ of one unit's, which matches the high-reliability example above.

Redundancy strategies are covered in [High-reliability systems](../level-7/high-reliability-systems.md). At the architecture level, pick the strategy that matches the availability target, and make sure the redundant paths do not share a common-cause failure, such as a common bus or a common controller.

## Hardware-firmware partitioning

**Worked example 357.** A device survives $3\ \mu\text{s}$ of short circuit. A hardware trip at $1\ \mu\text{s}$ protects it with $2\ \mu\text{s}$ to spare. A firmware trip at about $5\ \text{ms}$ is more than $1000$ times the withstand time, so the protection belongs in hardware.

Safety-critical functions, such as overcurrent trips and gate shutdowns, belong in hardware. A comparator that trips in nanoseconds does not depend on a firmware loop. Firmware handles the functions that can tolerate milliseconds: soft limits, derating, telemetry, and supervision.

The partitioning rule is simple: a function that must act within the time a device survives goes in hardware. Firmware that fails can be recovered, but a hardware trip does not need the firmware to be healthy.

## Digital telemetry architecture

**Worked example 358.** Four channels sampled at $100\ \text{Hz}$ with $16$-bit values generate $4\cdot16\cdot100 = 6400\ \text{bit/s}$, or $800\ \text{B/s}$. That fits comfortably on a $100\ \text{kbit/s}$ PMBus or CAN link, leaving room for status and fault messages.

Telemetry architecture defines what the system measures, how often, and over which bus. Power telemetry often uses PMBus, a standard for power-supply monitoring over I²C-based links, or CAN in automotive systems. Define the sample rates, the data fields, and the logging policy. Telemetry that is not used for a decision is cost without benefit.

## System protection coordination

Protection works in layers, and the layers must act in the right order. The design gives each layer a response time, and the slowest layer should never be the one that protects a device from a fast fault:

- **Layer 1, hardware:** microseconds, device protection.
- **Layer 2, firmware:** milliseconds, converter protection.
- **Layer 3, system:** seconds, load and bus protection.

**Worked example 359.** A SiC device survives $3\ \mu\text{s}$ of short circuit. If the hardware layer responds in $1\ \mu\text{s}$ and the firmware layer in $5\ \text{ms}$, only the hardware layer protects the device. The firmware layer handles the overload that follows.

## Design verification planning

**Worked example 360.** A verification plan covers $110$ of $120$ requirements with a planned test. Coverage is $110/120 = 92\%$. The $10$ untested requirements go on the risk register with an owner and a date, so each one has a known status.

A verification plan lists each requirement, the test that checks it, the conditions, the pass criterion, and the evidence produced. Test coverage is the fraction of requirements with a planned test. A requirement without a test has an unknown status, so treat it as a risk.

## Manufacturing test architecture

Manufacturing test checks that each unit matches the design. Common stages are:

- **In-circuit test (ICT):** checks for shorts, opens, and component values.
- **Functional test:** powers the unit and checks its outputs, efficiency, and protection.
- **Burn-in and HASS screen:** stresses the unit to remove early failures (see [Reliability testing](../level-6/reliability-testing.md)).

A defect model gives the yield. For random defects with density $D_0$ per unit area and a die or board area $A$, the Poisson yield is

$$
Y = e^{-D_0 A}
$$

**Worked example 361.** A board of $2\ \text{cm}^2$ with a defect density of $0.5$ per cm² yields $Y = e^{-1} = 37\%$. Halving the area to $1\ \text{cm}^2$ raises the yield to $e^{-0.5} = 61\%$. Area is a direct lever on yield, which is why board partitioning matters in manufacturing.

## Product lifecycle engineering

**Worked example 362.** A program with five stage gates, each taking two months of review, adds $5\cdot2 = 10$ months of gating on top of the engineering work. Gates that can run in parallel with design work shorten the schedule without removing the review.

Lifecycle engineering follows a product from concept to end of life through defined gates. Each gate has entry and exit criteria, such as a completed requirements review before design starts, and a completed verification before release. The gates stop a product from moving forward with an open risk that the gate should have closed.

## Design reviews

**Worked example 363.** A design review produces $12$ actions, and $9$ are closed by the next gate. The closure rate is $9/12 = 75\%$. The $3$ open actions carry into the next review with their owners and dates, so the review's output is tracked, not lost.

Design reviews check the work at planned points:

- **System requirements review (SRR):** requirements are complete and traceable.
- **Preliminary design review (PDR):** the architecture and trade studies are sound.
- **Critical design review (CDR):** the detailed design is ready to build, with analysis and test plans.
- **Production readiness review:** manufacturing and test are ready for volume.

A review should end with a named list of actions, owners, and dates. A review without actions is not a review.

## Technical risk management

A risk register lists each risk with its likelihood, impact, owner, and mitigation. A simple score multiplies likelihood and impact on a fixed scale.

**Worked example 364.** A risk with likelihood $3$ out of $5$ and impact $4$ out of $5$ scores $12$. A mitigation that cuts the likelihood to $1$ reduces the score to $4$. The register is reviewed at each gate, and the highest scores get the most attention.

## Cross-domain optimization

**Worked example 365.** A layout change cuts the loop inductance from $5\ \text{nH}$ to $4\ \text{nH}$, a $20\%$ reduction. At the same $di/dt$, the overshoot falls by $20\%$ too. The same change may also shift the EMI peak and the thermal path, so the change is accepted only after all three are checked.

A power architecture affects thermal, EMI, mechanical, firmware, and manufacturing. Optimize across these domains together. A layout that cuts loop inductance may need a different enclosure, and a firmware change may move a thermal limit. Record these couplings in the requirements, so that a change in one domain is checked in the others.

## Platform-level technology selection

**Worked example 366.** A $500\,000$ platform development cost spread across $10$ products adds $50\,000$ per product. A single product that carried the full $500\,000$ alone would pay the whole cost. Reuse pays off once the number of products is large enough to cover the platform's extra design effort.

A platform is a reusable power stage, controller, and software base that serves several products. Selecting a platform means choosing device families, magnetics, control hardware, and firmware that many products share. A platform pays off when its reuse saves more in development and qualification than its tailoring costs each product.

## System-level power architecture and the power-distribution network

System-level power architecture is the arrangement of sources, converters, distribution, and loads that meets the requirements together. Its key decisions are the bus voltages, the number of conversion stages, the redundancy, and the fault zones. The trade studies above choose among the options.

The power-distribution network (PDN) is the copper, planes, and capacitors that carry power from the converter to each load. Its impedance target, the worked example above, is the measure that decides whether the loads see a stable voltage during a transient.

## Practice problems

**Problem 1.** A rail must hold $\pm 100\ \text{mV}$ through a $4\ \text{A}$ step. Find the target impedance.

??? success "Solution"
    $Z_{target} = 0.1/4 = 25\ \text{m}\Omega$.

**Problem 2.** A $300\ \text{W}$ system has $Q = 0.02\ \text{m}^3/\text{s}$ of airflow. Find the air temperature rise.

??? success "Solution"
    $\Delta T = 300/(1200\cdot0.02) = 12.5\ \text{K}$.

**Problem 3.** Two topologies score $4$ and $3$ on efficiency (weight $0.5$) and $2$ and $5$ on cost (weight $0.5$). Find the weighted totals and the winner.

??? success "Solution"
    A: $0.5\cdot4 + 0.5\cdot2 = 3.0$. B: $0.5\cdot3 + 0.5\cdot5 = 4.0$. Topology B wins.

**Problem 4.** A board has $1.5\ \text{cm}^2$ area and a defect density of $0.8$ per cm². Find the yield. Then find the area that gives $90\%$ yield.

??? success "Solution"
    $Y = e^{-0.8\cdot1.5} = e^{-1.2} = 30\%$.

    For $90\%$: $A = -\ln(0.9)/0.8 = 0.105/0.8 = 0.13\ \text{cm}^2$. The board would need to shrink to a tenth of its area, which is usually impractical, so the defect density is the real lever.

## Checkpoint

Write a traceable set of requirements for a power stage, and compute its distribution impedance target. Run a weighted trade study, estimate the air temperature rise from the heat load, and explain how protection layers coordinate.
