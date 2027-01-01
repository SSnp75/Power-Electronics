# Capacitors and energy storage engineering

Capacitors and batteries store the energy that buffers a converter, and their aging sets much of a system's lifetime. This page covers capacitor physics and impedance, the heating and aging of capacitor banks, and the battery and supercapacitor models used to estimate state of charge and state of health.

## Capacitor dielectric physics and dielectric absorption

**Worked example 367.** Suppose a $100\ \text{V}$ capacitor with $1\%$ dielectric absorption has been held at full voltage for a long time and is then discharged. It recovers about $0.01\cdot100 = 1\ \text{V}$ after the short is removed. The figure is illustrative; the manufacturer gives the real value, and it decides whether a discharge resistor is needed for safety.

A capacitor's dielectric is polarized by the applied field. Some dielectrics do not depolarize instantly when discharged, so a capacitor that has been charged for a long time recovers a small voltage after being shorted and left open. This is dielectric absorption. Its magnitude depends on the dielectric, and it matters for sample-and-hold and precision circuits and for the residual voltage a capacitor presents after discharge. Check the manufacturer's dielectric absorption figure when residual voltage is a safety or accuracy concern.

## DC-bias capacitance reduction

**Worked example 368.** A $10\ \mu\text{F}$ class II ceramic rated $25\ \text{V}$ that retains $60\%$ of its capacitance at $12\ \text{V}$ is effectively a $6\ \mu\text{F}$ part at that voltage. Ripple and hold-up calculations must use $6\ \mu\text{F}$.

A class II ceramic loses capacitance as its DC bias rises, as in [Passive components](../level-2/passive-components.md). The effective capacitance at the working voltage, not the nominal value, sets the ripple and the filtering.

## Capacitor impedance spectroscopy

A capacitor's impedance versus frequency shows its ESR, ESL, and capacitance. At low frequency it is capacitive, at its self-resonant frequency the reactances cancel and the impedance equals the ESR, and above it the inductance dominates.

The self-resonant frequency is

$$
f_{SRF} = \frac{1}{2\pi\sqrt{ESL \cdot C}}
$$

**Worked example 369.** A $10\ \mu\text{F}$ ceramic with $ESL = 1\ \text{nH}$ resonates at $f_{SRF} = 1/(2\pi\sqrt{10^{-9}\cdot10^{-5}}) = 1.6\ \text{MHz}$. Above $1.6\ \text{MHz}$ this capacitor behaves as an inductor, so it is no longer a decoupling element there. Use a smaller, lower-inductance capacitor in parallel for higher frequencies.

## Ripple-current heating

A capacitor's ESR turns ripple current into heat, and the temperature rise follows:

$$
\Delta T = P\cdot R_{th}, \qquad P = I_{rms}^2\, ESR
$$

**Worked example 370.** A capacitor carrying $2\ \text{A}$ RMS with $30\ \text{m}\Omega$ ESR dissipates $P = 4\cdot0.030 = 0.12\ \text{W}$. With a thermal resistance of $50\ \text{K/W}$, the temperature rise is $6\ \text{K}$. For an electrolytic, the life rule in [Passive components](../level-2/passive-components.md) gives a life factor of $2^{-6/10} = 0.66$ for a $6\ \text{K}$ rise.

## Film capacitor self-healing

**Worked example 371.** If $200$ clearing events each remove $0.01\%$ of the capacitance, the total loss is $200\cdot0.01 = 2\%$. A film capacitor that loses $2\%$ over its life is normal, while a sudden larger drop signals a different fault.

A metallized film capacitor clears a local short by vaporizing the thin metal around it, which isolates the defect. Each clearing event lowers the capacitance slightly. Film capacitors therefore age by gradual capacitance loss, and their failure mode is usually open or drifting, not short.

## Electrolytic capacitor aging

**Worked example 372.** An electrolytic rated $2000\ \text{h}$ at $105\ \text{°C}$ that runs at $95\ \text{°C}$ has a life of $2000\cdot2^{(105-95)/10} = 4000\ \text{h}$ under the life rule. Track its ESR and capacitance during service, because the rule estimates the trend and does not replace a measurement.

Electrolytic capacitors lose electrolyte and gain ESR over time. Use the life rule from [Reliability testing](../level-6/reliability-testing.md) and track ESR as an indicator of remaining life.

## DC-link capacitor optimization

**Worked example 373.** A DC link carries $20\ \text{A}$ RMS of ripple. Splitting it evenly across four capacitors gives $5\ \text{A}$ RMS each, which a single part of the same total capacitance would not share. Check each part's ripple rating against its share, not the total.

A DC-link capacitor is sized for its RMS ripple current and its voltage rating, and for the energy needed to ride through a brief loss of input. Optimize by distributing the capacitance across several parts, each with a ripple share that fits its rating, and by placing them close to the switches as in [PCB design](../level-6/pcb-design.md).

## Capacitor bank balancing

Capacitors in series share voltage only if their leakage currents match. Balancing resistors set the voltage share. In a supercapacitor or a series film bank, resistors of equal value across each cell give a predictable division.

**Worked example 374.** Two capacitors in series with leakage resistances of $1\ \text{M}\Omega$ and $2\ \text{M}\Omega$ across $100\ \text{V}$ carry a leakage current of $100/3\ \text{M}\Omega = 33\ \mu\text{A}$. Their voltages are $33\ \text{V}$ and $67\ \text{V}$, which is a large imbalance. Adding equal $1\ \text{M}\Omega$ balancing resistors across each capacitor forces the split toward $50/50$.

For the leakage divider, the voltage across each capacitor is proportional to its leakage resistance, so the $2\ \text{M}\Omega$ capacitor holds $200/3 = 67\ \text{V}$ and the $1\ \text{M}\Omega$ holds $33\ \text{V}$. Balancing resistors of equal value override the leakage and set the split.

## Supercapacitor equivalent-circuit models

A supercapacitor's simplest model is a capacitance in series with a resistance. A more accurate model adds parallel branches (a ladder) to capture the slow and fast charge-redistribution time constants.

The RC time constant of the simple model is $\tau = RC$.

**Worked example 375.** A $100\ \text{F}$ supercapacitor with $10\ \text{m}\Omega$ ESR has $\tau = 0.01\cdot100 = 1\ \text{s}$. Its terminal voltage responds to a current step with this time constant, plus a slower term that the ladder model captures.

## Battery impedance modeling

**Worked example 596.** A cell with $30\ \text{m}\Omega$ of internal resistance drawing $10\ \text{A}$ drops $0.3\ \text{V}$. Its open-circuit voltage of $3.6\ \text{V}$ therefore reads $3.3\ \text{V}$ under that load. A model that ignores this drop overstates the usable energy at high current.

A battery's internal resistance gives a voltage drop under load, $R_{int} = \Delta V/\Delta I$.

**Worked example 376.** A battery's voltage drops $50\ \text{mV}$ when its current steps by $5\ \text{A}$, so $R_{int} = 0.05/5 = 10\ \text{m}\Omega$. The internal resistance rises with aging and falls with temperature, so measure it at the operating temperature.

## Battery state-of-charge estimation

Coulomb counting tracks the charge that flows in and out:

$$
SOC(t) = SOC_0 - \frac{1}{Q}\int_0^t i\,dt
$$

where $Q$ is the capacity. Its drift comes from current-sensor offset and from the uncertain capacity, so it is corrected by an open-circuit-voltage measurement at rest.

**Worked example 377.** A $50\ \text{Ah}$ battery at $80\%$ that delivers $10\ \text{A}$ for one hour drops by $10/50 = 20\%$, to $60\%$.

## Battery state-of-health estimation

**Worked example 597.** A pack whose capacity falls from $50\ \text{Ah}$ to $42\ \text{Ah}$ has $SOH = 42/50 = 84\%$ by capacity. Its internal resistance rising from $30$ to $45\ \text{m}\Omega$, a factor of $1.5$, signals power fade even when the capacity figure looks acceptable, so both measures are reported.

State of health (SOH) compares the present capacity, or the present internal resistance, with the new value:

$$
SOH = \frac{C_{aged}}{C_{new}}
$$

**Worked example 378.** A battery that now holds $40\ \text{Ah}$ of its original $50\ \text{Ah}$ has $SOH = 80\%$.

## Hybrid battery-supercapacitor systems

**Worked example 379.** A $120\ \text{A}$ transient that the battery alone would supply is split: the supercapacitor provides $80\ \text{A}$ and the battery $40\ \text{A}$. The battery's peak current falls by two thirds, which reduces its heating and its aging.

A hybrid store gives a battery the steady energy and a supercapacitor the fast transients. The converter splits the load by frequency, so the battery sees the low-frequency part and the supercapacitor the peaks. This reduces the battery's current stress and extends its life.

## Pulsed-power energy storage

A pulsed-power bank stores $E = \tfrac{1}{2}CV^2$ and releases it in a short pulse, so the design starts from the energy per pulse. **Worked example 486.** For a $10\ \text{kJ}$ bank charged to $10\ \text{kV}$, $C = 2E/V^2 = 2\cdot10^4/10^8 = 200\ \mu\text{F}$. The peak current and the pulse width then set the capacitor type, and low-inductance film or ceramic parts are chosen for fast discharges.

A pulsed-power store holds energy for short, high-power discharges. Its energy is $\tfrac{1}{2}CV^2$, covered in [Pulsed-power electronics](pulsed-power.md).

## Energy-storage converter coordination

**Worked example 380.** The battery limits its current to $50\ \text{A}$, and the converter limits its current to $100\ \text{A}$. The system limit is the smallest of the component limits, so the store delivers at most $50\ \text{A}$. The coordinator must enforce that value, not each component's own limit.

The energy-storage converter, the battery management system, and the supercapacitor controller must share the limits of the store: current, voltage, temperature, and SOC. A clear limit hierarchy, with hardware limits below the software limits, keeps the store safe.

## Practice problems

**Problem 1.** A $4.7\ \mu\text{F}$ ceramic with $ESL = 2\ \text{nH}$. Find its self-resonant frequency.

??? success "Solution"
    $f = 1/(2\pi\sqrt{2\times10^{-9}\cdot4.7\times10^{-6}}) = 1/(2\pi\cdot9.7\times10^{-8}) = 1.64\ \text{MHz}$.

**Problem 2.** A $200\ \text{F}$ supercapacitor with $8\ \text{m}\Omega$ ESR. Find its RC time constant.

??? success "Solution"
    $\tau = 0.008\cdot200 = 1.6\ \text{s}$.

**Problem 3.** A battery of $75\ \text{Ah}$ is at $90\%$. It delivers $15\ \text{A}$ for $2\ \text{h}$. Find the final SOC.

??? success "Solution"
    Charge removed: $15\cdot2 = 30\ \text{Ah}$, which is $30/75 = 40\%$ of capacity. Final SOC: $90 - 40 = 50\%$.

## Checkpoint

Compute the self-resonant frequency of a capacitor, the temperature rise from its ripple current, and the SOC and SOH of a battery from its charge and capacity.
