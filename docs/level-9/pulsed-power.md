# Pulsed-power electronics

Pulsed-power systems store energy slowly and release it in a short, intense pulse. They appear in radar, medical and industrial equipment, and research. This page covers the basic architectures, pulse-forming networks and lines, Marx generators, high-current pulse measurement, and the thermal limits of repetitive operation.

## Pulsed-power architectures

A pulsed-power system has three parts: an energy store (usually a capacitor bank), a switch that closes for the pulse, and a load. The store charges slowly from a low-power supply. The switch releases the energy into the load in a time much shorter than the charge time. The energy per pulse is

$$
E = \tfrac{1}{2}CV^2
$$

**Worked example 447.** A $1\ \mu\text{F}$ capacitor charged to $10\ \text{kV}$ stores $E = 0.5\cdot10^{-6}\cdot10^{8} = 50\ \text{J}$. Released in $1\ \mu\text{s}$, that is a $50\ \text{MW}$ peak power, which the load and switch must tolerate.

## Pulse-forming networks and lines

A pulse-forming network (PFN) is a ladder of inductors and capacitors that forms a flat-topped pulse of defined width. A pulse-forming line is a length of coaxial cable, charged to a voltage and discharged into a matched load. The pulse duration of a line is twice its one-way electrical delay:

$$
T = \frac{2\ell}{v}
$$

where $\ell$ is the line length and $v$ the propagation velocity.

**Worked example 448.** A $10\ \text{m}$ line with velocity $2\times10^8\ \text{m/s}$ gives $T = 2\cdot10/(2\times10^8) = 100\ \text{ns}$. The line's pulse is $100\ \text{ns}$ wide.

## Marx generator principles

A Marx generator charges $N$ capacitors in parallel and discharges them in series, so its output voltage is approximately $N$ times the single-stage voltage. Spark gaps or solid-state switches close in sequence to connect the stages.

**Worked example 449.** Ten stages at $5\ \text{kV}$ each give an ideal output of $50\ \text{kV}$, before losses in the stage resistances and the load.

## High-voltage pulse switching

**Worked example 450.** A $10\ \text{kV}$ pulse with $2\ \text{kV}$ devices derated to $80\%$ gives $1.6\ \text{kV}$ each. The stack needs $10/1.6 = 6.25$ devices, so $7$ are required. The extra device is the margin against imbalance.

Pulse switches must hold the full voltage off and then conduct a large current on demand. Options include spark gaps, thyratrons, and solid-state stacks (such as series-connected SiC devices, as covered in [High-voltage and high-power converter engineering](high-voltage-high-power.md)). Each has a trade-off in jitter, lifetime, and repetition rate.

## Pulsed capacitor discharge

**Worked example 512.** A $1\ \mu\text{F}$ capacitor charged to $1\ \text{kV}$ discharging through $10\ \Omega$ has a time constant $\tau = RC = 10\ \mu\text{s}$ and an initial current $V/R = 100\ \text{A}$. The current decays with that time constant, so the pulse is roughly $3\tau = 30\ \mu\text{s}$ long.

A capacitor discharging through a resistance $R$ has a time constant $\tau = RC$. For a short pulse, the discharge current starts at $V/R$ and decays exponentially.

## High-current pulse measurement

A pulsed current of tens of kiloamperes can be measured with a Rogowski coil or a current transformer, as in [Measurement and metrology](measurement-and-metrology.md). The measurement bandwidth must cover the pulse's rise time. A rise time $t_r$ needs a bandwidth of about $0.35/t_r$.

**Worked example 451.** A pulse with a $10\ \text{ns}$ rise time needs a bandwidth of about $0.35/10\ \text{ns} = 35\ \text{MHz}$.

## Pulsed semiconductor switches

**Worked example 452.** A stack of $7$ devices blocks $10\ \text{kV}$, so each device holds $10/7 = 1.43\ \text{kV}$ if the sharing is even. Dynamic balancing, as in the high-voltage section, keeps each device within its share during the pulse edges.

Solid-state pulsed switches use stacks of devices with balanced voltage and current, and they are limited by the device's dynamic ratings. Their advantage is long life and high repetition rate.

## Repetitive pulse operation

**Worked example 511.** A $2\ \text{J}$ pulse at $500\ \text{Hz}$ is $1\ \text{kW}$ of average power. A $100\ \mu\text{s}$ pulse at that rate has a duty cycle of $500\cdot100\times10^{-6} = 5\%$. The duty cycle sets how much of the time the load is energized, and the average power sets the heat the supply must remove.

Average power is the energy per pulse times the repetition rate:

$$
P_{avg} = E\cdot f_{rep}
$$

**Worked example 453.** A $50\ \text{J}$ pulse at $100\ \text{Hz}$ is $5\ \text{kW}$ average. The average power sets the heat that the charging supply and the switch must handle.

## Pulsed-power thermal management

**Worked example 454.** A switch that dissipates $10\ \text{J}$ per pulse at $10\ \text{Hz}$ has an average loss of $100\ \text{W}$. With a thermal resistance of $0.5\ \text{K/W}$ to the coolant, the average rise is $50\ \text{K}$, even though each pulse is short.

Between pulses, the heat from the switch and the load must leave the system. Check the duty cycle and the thermal time constant. A switch that is safe for a single pulse may overheat at a high repetition rate.

## Pulse waveform characterization

**Worked example 455.** A pulse with a $10\ \text{ns}$ rise and a $100\ \text{ns}$ flat top has its rise equal to $10\%$ of its width. Measurement and load tests must resolve the rise, because a load that sees only the flat top misses the fast edge that excites its reactances.

Characterize the pulse by its peak, its rise and fall times, its flat-top width, and its ringing. Each matters for the load: a fast rise time excites the load's parasitic reactances, and a ringing tail adds stress.

## Industrial pulsed-power applications

**Worked example 456.** A plasma process uses $5\ \text{kW}$ delivered as pulses at $50\ \text{kHz}$. The energy per pulse is $5000/50\,000 = 0.1\ \text{J}$. The process engineer sets the energy per pulse and the repetition rate to hit the process dose, and the supply must deliver both.

Industrial uses include pulsed plasma processing, water treatment, and surface treatment. Their requirements depend on the process, and each one needs its own load model.

## Practice problems

**Problem 1.** A $2\ \mu\text{F}$ capacitor is charged to $3\ \text{kV}$. Find the energy.

??? success "Solution"
    $E = 0.5\cdot2\times10^{-6}\cdot9\times10^{6} = 9\ \text{J}$.

**Problem 2.** A $20\ \text{m}$ pulse-forming line has a velocity of $2\times10^8\ \text{m/s}$. Find the pulse width.

??? success "Solution"
    $T = 2\cdot20/(2\times10^8) = 200\ \text{ns}$.

**Problem 3.** A 9 J pulse repeats at 500 Hz. Find the average power.

??? success "Solution"
    $P = 9\cdot500 = 4.5\ \text{kW}$.

## Checkpoint

Compute the energy of a capacitor store and the pulse width of a line, and size the measurement bandwidth for a given rise time.
