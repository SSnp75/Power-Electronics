# High-reliability and specialized power systems

Some systems cannot fail: a satellite power bus, a data center, a telecom site, or a flight instrument. This page covers the architectures used to keep them running, the radiation effects that matter in space, and the standard power-distribution building blocks.

## Redundancy

Redundancy adds spare capacity so that one failure does not interrupt power. The common form is N+1: N modules carry the load and one extra module stands by.

**Worked example 298.** A 2 kW load uses three 1.5 kW modules, so $N = 2$ modules would carry the load alone. Each module of the three carries $2000/3 = 667\ \text{W}$ while all run. If one fails, the two remaining modules provide $2\cdot1500 = 3000\ \text{W}$ of capacity, which covers the 2 kW load with margin. The system is N+1.

Size the modules so the survivors carry the full load. Two 1 kW modules for a 2 kW load would have no spare, and one failure would leave the load unsupported.

**Availability of parallel units.** If each unit has availability $a$ and $n$ identical units run in parallel with any one sufficient to carry the load, the system availability is

$$
A = 1 - (1-a)^n
$$

With $a = 0.99$ and two units, $A = 1 - 0.01^2 = 0.9999$. Redundancy raises availability much faster than adding cost per unit, but it does not protect against common-cause failures such as a shared bus fault.

## Derating

Derating runs each component below its rated stress. Common guidelines set voltage derating to 50% to 80% of the rating and temperature derating to 20 to 30 °C below the maximum. Check the guideline the customer or standard requires.

**Worked example 299.** A capacitor rated 100 V at a 105 °C maximum is used at 70 V and 85 °C. Its voltage derating is $70/100 = 70\%$, and its temperature margin is $20\ \text{°C}$. Both fall within a typical derating guideline.

## Radiation effects

**Worked example 300.** A mission with a total ionizing dose of $30\ \text{krad(Si)}$ that uses a part rated for $50\ \text{krad(Si)}$ has a dose margin of $50/30 = 1.67$. The dose depends on shielding and orbit, so the margin must be computed for the actual environment.

Space electronics see radiation that terrestrial electronics do not. Two categories matter most:

- **Total ionizing dose (TID):** cumulative damage, measured in krad(Si). It shifts threshold voltages and increases leakage over the mission.
- **Single-event effects (SEE):** a single high-energy particle causes a sudden event. Single-event upset (SEU) flips a bit or a stored state. Single-event latch-up (SEL) creates a high-current state that can destroy a part if power is not removed.

Power devices face single-event burnout (SEB) and single-event gate rupture (SEGR). Their tolerance depends on the device technology, voltage rating, and the linear energy transfer (LET) of the particle, so choose devices with radiation data for the mission's orbit and shielding.

## Power distribution

### 48 V distribution

A 48 V distribution bus carries the same power at half the current of a 24 V bus, so its conductors are thinner and its losses are lower. Telecom and data center racks commonly distribute 48 V and convert it locally.

**Worked example 301.** A 1 kW rack draws $1000/48 = 20.8\ \text{A}$ at 48 V, compared with $41.7\ \text{A}$ at 24 V. The conductor loss scales with the square of current, so the 48 V bus has one quarter of the loss at the same conductor resistance.

### Intermediate bus architecture

An intermediate bus architecture (IBA) converts the distribution voltage to an intermediate bus, often 12 V, and then uses point-of-load (POL) converters to make the final rails. Its main benefit is that one high-efficiency converter can serve many POLs, and each POL can be tuned to its load.

### Point-of-load regulators

A POL regulator is a buck or similar converter placed next to the load. Its design follows the non-isolated topologies in [Level 3](../level-3/buck-boost-families.md). Its placement minimizes the distance the high current travels on the board.

### High-current regulators and hot-swap

A high-current regulator, often multiphase, shares load current across phases. A hot-swap controller lets a module connect to a live bus. It limits inrush current with a MOSFET in its current-limit mode, so the bus capacitor charges at a safe rate.

### Power sequencing

Power sequencing brings up rails in a defined order and with defined timing, so that a processor does not see a core voltage before its I/O voltage. A sequencer enables each rail after the previous one reaches its power-good threshold.

## Mission-critical validation

**Worked example 302.** A failover test removes one of three $1\ \text{kW}$ modules under a $2\ \text{kW}$ load. The two survivors supply $2\ \text{kW}$, exactly the load, with no margin. The test passes only if the survivors stay below their derated temperature limit while carrying the full load.

Validation for a high-reliability system tests the whole power path, not only the converters. Typical tests include:

- Full-load and light-load efficiency at the worst-case ambient.
- Redundancy failover tests, removing one module and checking that the load stays within its limits.
- Thermal cycling and power cycling to find solder and bond-wire fatigue.
- Transient response to load steps and bus disturbances.
- Fault injection for every protection function, with measured response times.

Keep the evidence for each requirement. A reliability claim without test data or an analysis behind it is not a validated claim.

## Aerospace and avionics power

**Worked example 575.** A $28\ \text{V}$ bus with a $\pm10\%$ window runs from $25.2$ to $30.8\ \text{V}$. Equipment must operate across that whole range, and the derating applies to the upper limit, where the voltage stresses the components most.

Aircraft power often uses a $28\ \text{V}$ DC bus, with AC and high-voltage buses in larger aircraft. Avionics must meet environmental standards such as RTCA DO-160, which cover temperature, altitude, vibration, and electromagnetic interference. Derating is usually stricter than in commercial equipment.

## Satellite power systems

**Worked example 587.** A $400\ \text{W}$ load through a $35$-minute eclipse needs $400\cdot35/60 = 233\ \text{Wh}$ from the battery. At $85\%$ discharge efficiency the battery must store $233/0.85 = 274\ \text{Wh}$. The arrays must recharge that energy in the sunlit part of the orbit.

A satellite's power comes from solar arrays during sunlight and from batteries during eclipse. The battery must carry the load through the eclipse, with its discharge efficiency.

**Worked example 303.** A $500\ \text{W}$ load during a $36$ minute eclipse needs $500\cdot0.6 = 300\ \text{Wh}$ from the battery. At $90\%$ discharge efficiency, the battery must store $300/0.9 = 333\ \text{Wh}$.

## Uninterruptible power supplies

A double-conversion UPS runs the load continuously through an AC-DC-AC path, so the output is isolated from the mains. **Worked example 602.** A $20\ \text{kWh}$ battery at $90\%$ usable efficiency supplying a $4\ \text{kW}$ load gives a runtime of $20\cdot0.9/4 = 4.5\ \text{h}$. Its runtime is the battery energy divided by the load, reduced by the inverter efficiency.

**Worked example 304.** A $10\ \text{kWh}$ battery supplies a $5\ \text{kW}$ load through an inverter at $90\%$ efficiency. The runtime is $10\cdot0.9/5 = 1.8\ \text{h}$.

## Data-center power

Data-center efficiency is often stated as the power usage effectiveness:

$$
\text{PUE} = \frac{P_{total}}{P_{IT}}
$$

A PUE of $1.0$ would mean every watt reaches the IT load, which is not reachable in practice.

**Worked example 305.** A facility draws $1.5\ \text{MW}$ in total, and its IT load is $1.0\ \text{MW}$. Its PUE is $1.5$, so $0.5\ \text{MW}$ goes to cooling and power conversion losses.

## Telecom power systems

**Worked example 568.** A $48\ \text{V}$ battery string of $24$ cells held at about $2.27\ \text{V}$ per cell in float holds $24\cdot2.27 = 54.5\ \text{V}$. The rectifiers regulate to that float voltage, not to the $48\ \text{V}$ nominal, so the float value is part of the rectifier specification.

Telecom sites often run on a $-48\ \text{V}$ DC plant with batteries on float charge. The rectifiers supply the load and keep the battery charged, and the distribution feeds the equipment racks through fused breakers. Its reliability comes from rectifier redundancy and battery backup.

## Aerospace power conversion, spacecraft power distribution, and redundant architectures

Aerospace power conversion follows the avionics section above, with stricter derating and environmental qualification. Spacecraft power distribution routes power from the solar arrays and batteries through a power conditioning and distribution unit to each subsystem, with fault isolation on every branch. Redundant power architectures use N+1 or dual-bus designs, as in worked example 298, and they must keep the redundant paths independent so that one fault cannot take both down.

## Uninterruptible power supplies and high-current voltage regulators

An uninterruptible power supply (UPS) bridges a power interruption from a battery. The double-conversion UPS in worked example 304 is the common topology for data centers.

A high-current voltage regulator delivers tens to hundreds of amperes at a low voltage, typically to a processor. It is usually multiphase, with phases that share current as described in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md), and its load-step response sets the output capacitance, as in the droop calculation there.

## Practice problems

**Problem 1.** A $3\ \text{kW}$ load uses four modules, each rated $1\ \text{kW}$. Does the design meet N+1?

??? success "Solution"
    The load needs $N = 3$ modules, so N+1 means four. The design has four.

    With one failure, the remaining three modules provide $3\ \text{kW}$, which equals the load with no margin. The design meets N+1 at the limit. Add a fifth module if the load may grow or a module may run derated.

**Problem 2.** Two redundant units each have availability $0.995$. Find the system availability. Compare it with a single unit.

??? success "Solution"
    $A = 1 - (1 - 0.995)^2 = 1 - 0.000025 = 0.999975$.

    A single unit has $0.995$, so the pair cuts unavailability from $0.5\%$ to about $0.0025\%$.

**Problem 3.** A $2.4\ \text{kW}$ rack draws from a 48 V bus through a conductor of $5\ \text{m}\Omega$ total resistance. Find the bus current and the conductor loss. Compare with a 24 V bus carrying the same power.

??? success "Solution"
    48 V: $I = 2400/48 = 50\ \text{A}$, loss $= 50^2\cdot0.005 = 12.5\ \text{W}$.

    24 V: $I = 100\ \text{A}$, loss $= 100^2\cdot0.005 = 50\ \text{W}$.

    The 48 V bus loses one quarter as much at the same resistance.

**Problem 4.** A 12 V point-of-load rail runs at 35 A with an efficiency of 90%. Find the input current from the 12 V intermediate bus.

??? success "Solution"
    Output power: $12\cdot35 = 420\ \text{W}$. Input power: $420/0.9 = 467\ \text{W}$.

    Input current: $467/12 = 38.9\ \text{A}$.

## Checkpoint

Size an N+1 system so that the remaining modules carry the full load. Compare a 48 V and a 24 V distribution bus for the same power and conductor. Describe the radiation effects that matter for a space power design.
