# Advanced power electronics technologies

This page covers the technologies at the frontier of power conversion. Each one changes a design trade-off: higher frequency, higher power density, or a new way to move energy. Read these as engineering options with known limits, not as solved problems.

## Ultra-wide-bandgap semiconductors

**Worked example 329.** The drift-layer thickness for a fixed voltage scales as $1/E_c$. SiC at about $3\ \text{MV/cm}$ is the reference. A hypothetical ultra-wide-bandgap material with $8\ \text{MV/cm}$ would need a drift layer $3/8 = 0.375$ as thick, or $37.5\%$ thinner, for the same voltage. The value is illustrative, not a measured property.

Silicon carbide (SiC) and gallium nitride (GaN) have wide bandgaps, which allow higher breakdown fields, lower on-resistance per unit area, and faster switching than silicon. Ultra-wide-bandgap materials, such as gallium oxide (Ga₂O₃) and diamond, promise still higher voltage capability. These materials are earlier in development, and they face wafer size, cost, and reliability limits. Treat them as research options for now.

## High-frequency and very-high-frequency converters

Raising the switching frequency shrinks the magnetics and filters. The cost is switching loss and EMI. The relation for switching loss is

$$
P_{sw} = E_{sw} f_{sw}
$$

so doubling frequency doubles loss per transition unless soft switching or lower $E_{sw}$ compensates.

**Worked example 330.** An inductor sized for ripple scales as $L \propto 1/f_{sw}$. Doubling $f_{sw}$ from 500 kHz to 1 MHz halves the required inductance, and the magnetic volume shrinks, but each transition's switching energy must stay low enough that loss does not double. GaN devices make 1 MHz practical at 48 V by combining low $Q_g$ and $Q_{oss}$.

## Power density

**Worked example 331.** A converter delivering $60\ \text{W}$ in a $20\ \text{cm}^3$ enclosure has a power density of $60/20 = 3\ \text{W/cm}^3$. At $92\%$ efficiency it loses $60(1/0.92 - 1) = 5.2\ \text{W}$ in that volume, which is $0.26\ \text{W/cm}^3$ of heat that the enclosure must remove.

Power density is output power per unit volume, in W/in³ or kW/L. Higher density comes from higher frequency, better magnetics, wide-bandgap switches, and better thermal paths. Density and efficiency trade against each other, covered in [Architecture trade-offs](architecture-tradeoffs.md).

## Integrated magnetics

**Worked example 332.** Two windings on one core with coupling $k = 0.98$ leak $1 - k^2 = 0.0396$ of their self-inductance. For $L_1 = 100\ \mu\text{H}$, the leakage is $3.96\ \mu\text{H}$, about $4\ \mu\text{H}$. That leakage sets the energy a clamp or snubber must absorb, so integration trades part count against that energy.

An integrated magnetic component combines two or more inductors or a transformer and inductor on one core. Coupled-inductor and integrated-transformer designs share flux and reduce the number of parts. The design must still handle saturation and the leakage flux paths.

## Planar magnetics

**Worked example 333.** A planar winding trace of $10\ \text{mm}$ width, $0.5\ \text{m}$ length, and $35\ \mu\text{m}$ copper thickness has $R = 1.72\times10^{-8}\cdot0.5/(0.010\cdot35\times10^{-6}) = 0.025\ \Omega$ per layer. Paralleling layers divides this resistance, but current must share evenly across them.

A planar transformer uses windings etched or stamped on PCB layers around a flat core. It has low profile and consistent winding geometry, and it is well suited to high-frequency, high-density designs. Its drawbacks are higher winding loss from the wide conductor geometry, and a limited current rating per layer.

## Integrated power electronics and power-on-chip

**Worked example 334.** An on-chip inductor of $1\ \text{nH}$ with $1\ \text{V}$ across it for $0.5\ \text{ns}$ carries a current change of $\Delta I = V\,t/L = 1\cdot0.5\times10^{-9}/10^{-9} = 0.5\ \text{A}$ per switching interval. Currents of this size suit milliamp-to-amp loads, which is the practical range for on-chip power today.

Integrated power electronics puts switches, drivers, and control in one package or module. Power-on-chip goes further, combining power switches and small inductors on a single die or interposer. Current demonstrations cover milliamp-to-amp loads and short-range power. Large output currents still need discrete magnetics and packaging.

## Advanced packaging

**Worked example 335.** Embedding a die in the board cuts the loop inductance from $10\ \text{nH}$ to $2\ \text{nH}$. At $di/dt = 5\ \text{A/ns}$ the overshoot falls from $10\times10^{-9}\cdot5\times10^{9} = 50\ \text{V}$ to $10\ \text{V}$. The packaging change gives the same benefit as a large layout change, and it is measured with the same loop-inductance method.

Packaging sets the parasitic inductance, thermal resistance, and isolation of the power stage. Advanced options include:

- **Double-sided cooling:** heat leaves through both faces of the die, which lowers thermal resistance.
- **Embedded die:** the switch sits inside the PCB, which cuts loop inductance.
- **Sintered silver attach:** a high-temperature die attach with higher thermal conductivity than solder.

Each one changes the thermal and electrical model, so verify the package data and the thermal simulation against measurement.

## Multilevel converters

Multilevel converters (see [Level 3](../level-3/dc-ac-inverters.md)) split the voltage across more levels. Each switch blocks a fraction of the bus voltage, so low-voltage, low-loss devices can handle a high-voltage bus. A modular multilevel converter (MMC) stacks many submodules per arm.

**Worked example 336.** An MMC arm stacks $N = 20$ submodules. At a 10 kV arm voltage, each submodule is nominally $10\,000/20 = 500\ \text{V}$. The capacitor in each submodule stores energy that must be balanced across the stack, and the balancing control is a central design problem.

## Modular multilevel converters

**Worked example 337.** An MMC arm with $20$ submodules at $500\ \text{V}$ each has an arm voltage of $10\ \text{kV}$ when all are inserted. Inserting one fewer submodule steps the arm voltage down by $500\ \text{V}$, so the output steps in $500\ \text{V}$ increments, which gives the fine voltage resolution that makes MMCs attractive.

An MMC arm is a series stack of half-bridge or full-bridge submodules, each with its own capacitor. The arm voltage follows the number of inserted submodules. MMCs dominate high-voltage DC transmission and large grid converters, and they scale to very high voltage without series-connected switches that must be balanced statically.

## Solid-state transformers

**Worked example 338.** An SST with three cascaded stages at $98\%$, $97\%$, and $97\%$ efficiency has an overall efficiency of $0.98\cdot0.97\cdot0.97 = 92.2\%$. Each added stage costs efficiency multiplicatively, so the design must justify every stage with a benefit it provides.

A solid-state transformer (see [AC-AC converters](../level-3/ac-ac-converters.md)) replaces a low-frequency transformer with a high-frequency converter chain. It can offer voltage regulation, fault isolation, and bidirectional power flow in a smaller package. Its open problems are cost at medium voltage, reliability over long service lives, and the protection of a converter chain that has no iron-core inertia.

## Wireless power transfer

Wireless power transfer uses a resonant coupling between a transmitter coil and a receiver coil. Two parameters set its efficiency: the coupling coefficient $k$ and the coil quality factor $Q$. The maximum achievable efficiency for two identical coils with quality factor $Q$ is

$$
\eta_{max} = \frac{x}{\left(1 + \sqrt{1 + x}\right)^2}, \qquad x = k^2 Q_1 Q_2
$$

**Worked example 339.** For $k = 0.3$ and $Q_1 = Q_2 = 100$, $x = 0.09\cdot10\,000 = 900$. Then

$$
\eta_{max} = \frac{900}{(1 + \sqrt{901})^2} = \frac{900}{961} \approx 0.94
$$

Coupling falls with distance and misalignment, so the efficiency falls quickly as the coils move apart. Resonant wireless chargers use matching networks and frequency tracking to keep the coils near resonance as the load changes.

## Resonant wireless charging

**Worked example 340.** A transmitter coil of $L = 10\ \mu\text{H}$ with $C = 10\ \text{nF}$ resonates at $f = 1/(2\pi\sqrt{10^{-5}\cdot10^{-8}}) \approx 503\ \text{kHz}$. The driver must switch near this frequency, and the receiver's resonance must match it for maximum power transfer.

A resonant charger drives the transmitter coil at its resonant frequency with a class E or similar inverter, and the receiver uses a rectifier and a DC-DC converter. Standards such as Qi define the interface, and the safety limits on field strength and foreign-object detection apply.

## Multiport converters

**Worked example 341.** A multiport converter takes $3\ \text{kW}$ from solar, $1\ \text{kW}$ from a battery, and $2\ \text{kW}$ from the grid, $6\ \text{kW}$ in total. It delivers $5.7\ \text{kW}$ to the load, so the conversion loss is $0.3\ \text{kW}$, or $5\%$. Power balance at the ports must hold at every instant, which the control enforces.

A multiport converter connects three or more sources and loads through one magnetic core or one converter stage. It lets batteries, solar panels, and the grid share one converter, with power flow controlled by phase shifts. Control is the hard part: each port's power depends on the others.

## Hybrid energy-storage converters

**Worked example 342.** A battery supplies $40\ \text{kW}$ on average. A $120\ \text{kW}$ peak lasting $5\ \text{s}$ requires the supercapacitor to provide the excess $80\ \text{kW}$ for $5\ \text{s}$, which is $80\,000\cdot5 = 400\ \text{kJ}$. The battery's current stays near its average during the peak.

A hybrid energy-storage system pairs a high-energy battery with a high-power supercapacitor. A bidirectional converter lets each store serve the load transients it suits. The supercapacitor handles fast transients, and the battery supplies steady power. The converter control divides the load between them by frequency or by state of charge.

## Advanced digital control

**Worked example 343.** Model predictive control over a horizon of $3$ steps with $2$ possible switch states per step evaluates $2^3 = 8$ candidate sequences at every sample. Each candidate must finish within the sample period, so the number of steps and states sets the computing load.

Digital controllers now run sophisticated control laws, including model predictive control (MPC). MPC predicts converter behavior over a short horizon and picks the switch state that minimizes a cost function. Its accuracy depends on the model, so a model that drifts with temperature or aging needs adaptive updates.

## Predictive maintenance

A converter reports its own state, such as capacitor ESR, device temperature, and switching losses. Trends in these signals predict failure before it happens. A rising capacitor ESR, for example, shows aging and gives time to replace the part.

**Worked example 344.** An electrolytic's ESR doubles from $20\ \text{m}\Omega$ to $40\ \text{m}\Omega$ over a service period. At a fixed ripple current of $2\ \text{A}$, the ESR loss rises from $0.08\ \text{W}$ to $0.16\ \text{W}$. The temperature rise rises with it, and the lifetime rule from [Passive components](../level-2/passive-components.md) shortens the remaining life. The trend, not a single reading, signals the need for replacement.

## Digital twins

**Worked example 345.** A digital twin predicts a heat-sink temperature. A residual of $2\ \text{K}$ between prediction and measurement, against a flag threshold of $3\ \text{K}$, is normal. A residual of $5\ \text{K}$ raises a flag for inspection, because the sink or its airflow may have changed.

A digital twin is a simulation model that runs in step with a physical converter, fed by its telemetry. It compares predicted and measured temperature, efficiency, and waveforms, and it flags any drift. It is a tool for diagnosis and for validating control changes.

## AI-assisted converter optimization

**Worked example 346.** A learned surrogate predicts efficiency with an RMS error of $0.3\%$. An optimizer that seeks a $0.5\%$ gain may be chasing the model's error, which is of the same size. Confirm any gain on hardware before accepting it, because a gain smaller than the model error is not evidence.

Optimization tools search design spaces for topology, magnetics, and control settings that meet a cost function. They are useful when many parameters interact, such as switching frequency, inductance, and device choice. Their results are only as good as the models and constraints behind them, so verify any optimized design with simulation and measurement. Treat a suggested design as a candidate, not a result.

## Summary of the advanced topic areas

**Worked example 347.** A target density of $3\ \text{W/cm}^3$ for a $60\ \text{W}$ converter sets the enclosure volume at $60/3 = 20\ \text{cm}^3$. Every area in this list trades density against loss, cost, or reliability, so state the target in the requirements before choosing a technology.

- **Advanced SiC and GaN converters:** converter designs that use the device properties in [Power device physics](../level-2/power-device-physics.md) to reach higher frequency and density.
- **High-power-density converters:** designs that raise output per volume, constrained by the thermal limits in [Thermal, EMI, and reliability](../level-6/thermal-emi-reliability.md).
- **Power supply on chip and advanced power packaging:** integration of the power stage into the die or package, covered in the packaging and on-chip sections above.
- **Multilevel power converters:** the multilevel topologies in [DC-AC inverters](../level-3/dc-ac-inverters.md), extended to high voltage.

## Practice problems

**Problem 1.** A converter at $1\ \text{MHz}$ has a switching energy of $50\ \text{nJ}$ per transition and two transitions per cycle. Find the switching loss. Then find the loss at $500\ \text{kHz}$.

??? success "Solution"
    At 1 MHz: $P = 2\cdot50\times10^{-9}\cdot10^{6} = 0.1\ \text{W}$.

    At 500 kHz: $P = 0.05\ \text{W}$.

**Problem 2.** Two identical wireless coils have $k = 0.2$ and $Q = 150$. Find the maximum efficiency.

??? success "Solution"
    $x = 0.04\cdot22\,500 = 900$.

    $\eta_{max} = 900/(1 + \sqrt{901})^2 = 900/961 = 0.94$.

    The same efficiency comes from a weaker coupling if $Q$ is raised, which is why high-$Q$ coils matter for distance.

**Problem 3.** An MMC arm has 40 submodules and a 20 kV arm voltage. Find the nominal submodule voltage and the total stored energy when each submodule holds a $2\ \text{mF}$ capacitor at that voltage.

??? success "Solution"
    Submodule voltage: $20\,000/40 = 500\ \text{V}$.

    Energy per submodule: $\tfrac{1}{2}\cdot2\times10^{-3}\cdot500^2 = 250\ \text{J}$. Total: $40\cdot250 = 10\ \text{kJ}$.

**Problem 4.** A hybrid store uses a battery at 40 kW average and a supercapacitor that must cover a 120 kW, 5 s peak. Find the energy the supercapacitor must deliver during the peak, above the battery's share.

??? success "Solution"
    Power above the battery's average: $120 - 40 = 80\ \text{kW}$ for 5 s.

    Energy: $80\,000\cdot5 = 400\ \text{kJ}$.

    A supercapacitor sized to deliver this energy at the required voltage drop has to be chosen with that voltage window in mind.

## Checkpoint

Compute the switching loss of a high-frequency converter and the efficiency of a resonant wireless link from its coupling and quality factor. Explain what a predictive-maintenance signal tells you that a single measurement does not.
