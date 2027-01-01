# Magnetic materials, copper, and loss models

This page covers the core materials a designer chooses from, the copper and core loss models that set a magnetic component's temperature, and the loss terms that belong to the whole converter: circulating current, dead-time loss, auxiliary power, and efficiency over the load range. It extends the [magnetics and loss budgets](magnetics-and-losses.md) page.

## Core-material selection

| Material | Typical $B_{sat}$ | Frequency range | Character |
|---|---|---|---|
| MnZn ferrite | about $0.4$ to $0.5\ \text{T}$ | up to about 1 MHz | Low core loss at moderate frequency; the workhorse for SMPS transformers |
| NiZn ferrite | about $0.3\ \text{T}$ | above 1 MHz | High resistivity, good above the MnZn range |
| Powdered iron | about $0.8$ to $1.5\ \text{T}$ | tens of kHz to a few MHz | Distributed air gap, soft saturation, good for DC-biased chokes; higher core loss |
| Nanocrystalline | about $1.2\ \text{T}$ | kHz to hundreds of kHz | High permeability, low loss, good for CM chokes and high-efficiency transformers; costly |
| Amorphous (metal glass) | about $1.5\ \text{T}$ | kHz to tens of kHz | Very low loss at line frequency; brittle and sensitive to stress |

Values are typical. Take $B_{sat}$ and loss curves from the manufacturer's datasheet at the operating temperature, because both fall as temperature rises.

**How to choose.** Start from the frequency and the DC bias. A ferrite suits a transformer with little DC bias. A powdered-iron core suits a choke with large DC current, because its gap makes saturation gradual. Nanocrystalline or amorphous material fits a high-efficiency design where the cost is justified.

## Core-loss modeling with Steinmetz

The Steinmetz relation from [Magnetics and loss budgets](magnetics-and-losses.md) gives core loss as $P_v = k f^{\alpha} B^{\beta}$. The ratio between two operating points follows directly:

**Worked example 171.** A ferrite with $\alpha = 1.4$ and $\beta = 2.6$. Doubling frequency at constant $B$ raises loss by $2^{1.4} = 2.64$. Doubling $B$ at constant frequency raises loss by $2^{2.6} = 6.1$. Flux swing is the more sensitive knob, which is why a design that lowers $B_{pk}$ by adding turns or core area can cut core loss sharply.

## Copper-loss modeling

The DC loss is $I_{rms}^2 R_{dc}$. At high frequency the AC resistance rises with skin and proximity effects, as derived in [Magnetics and loss budgets](magnetics-and-losses.md).

A common practical rule is to make the strand or foil thickness no more than about twice the skin depth at the highest harmonic of interest. Litz wire uses many insulated strands, each smaller than the skin depth, so that current shares evenly across the bundle. Foil windings give a low-profile, low-resistance winding for planar transformers.

**Worked example 172.** At $f = 200\ \text{kHz}$, the skin depth of copper is $\delta = \sqrt{1.72\times10^{-8}/(\pi\cdot2\times10^{5}\cdot4\pi\times10^{-7})} = 0.15\ \text{mm}$. A strand diameter of about $0.3\ \text{mm}$ is acceptable, and a solid $1\ \text{mm}$ wire is not.

## Turns-ratio design

For a transformer, the volt-seconds per turn set the flux. With the primary winding $N_p$ driven at $V_{in}$ for $t_{on}$, the turns ratio follows from the required output:

$$
\frac{N_s}{N_p} = \frac{V_{out}}{V_{in}\,D}
$$

for a forward converter, as in [Isolated DC-DC converters](../level-3/isolated-dc-dc.md). The turns ratio sets the reflected voltage and the switch stress, so choose it with both constraints in mind.

## Saturation calculation

The peak flux density must stay below the saturation flux density at the maximum temperature, with margin:

$$
B_{pk} = \frac{V\,t_{on}}{2 N A_e} \le B_{sat}(T_{max}) - \text{margin}
$$

for symmetric excitation, where $V t_{on}$ is the volt-seconds per half cycle.

**Worked example 173.** A symmetric transformer has $V t_{on} = 60\ \mu\text{V·s}$ per half cycle, $N = 20$, and $A_e = 50\ \text{mm}^2$. Then $B_{pk} = 60\times10^{-6}/(2\cdot20\cdot5\times10^{-5}) = 0.03\ \text{T}$. For a ferrite with $B_{sat} = 0.4\ \text{T}$ at $100\ \text{°C}$, this leaves a margin of $0.37\ \text{T}$, which is generous. A transient that doubles the volt-seconds still stays below saturation.

## Circulating-current loss

Parallel converters or interleaved phases with mismatched outputs exchange current between themselves. A voltage mismatch $\Delta V$ between two paralleled outputs with total series impedance $Z_{sum}$ drives a circulating current of

$$
I_{circ} = \frac{\Delta V}{Z_{sum}}
$$

This current adds conduction loss without delivering power to the load.

**Worked example 174.** Two converters differ by $\Delta V = 0.1\ \text{V}$ with $Z_{sum} = 0.02\ \Omega$. The circulating current is $5\ \text{A}$, which can exceed the load current at light load. Matching output voltages and using a current-sharing controller reduces it.

## Dead-time loss

During dead time, the body diode or reverse channel conducts the load current. Each switching cycle has two dead-time intervals in a half bridge, so for a leg with forward drop $V_F$, dead time $t_{dead}$, current $I$, and frequency $f$:

$$
P_{dead} = 2\,V_F\,t_{dead}\,I\,f
$$

**Worked example 175.** $V_F = 3\ \text{V}$, $t_{dead} = 200\ \text{ns}$, $I = 10\ \text{A}$, and $f = 100\ \text{kHz}$ give $P = 2\cdot3\cdot200\times10^{-9}\cdot10\cdot10^5 = 1.2\ \text{W}$. Shortening dead time to $50\ \text{ns}$ cuts this to $0.3\ \text{W}$, but the dead time must still cover the device's turn-off delay.

## Auxiliary power loss

The controller, gate drivers, sensors, and fans draw power regardless of load. At light load this fixed term dominates. If the auxiliary power is $P_{aux}$ and the output is $P_{out}$, the efficiency is

$$
\eta = \frac{P_{out}}{P_{out} + P_{aux} + P_{loss}(P_{out})}
$$

**Worked example 176.** A $1\ \text{W}$ auxiliary load on a $100\ \text{W}$ output with $2\ \text{W}$ of variable loss gives $\eta = 100/103 = 97.1\%$. At $5\ \text{W}$ output, the same $1\ \text{W}$ auxiliary and $0.1\ \text{W}$ variable loss give $\eta = 5/6.1 = 82\%$. The fixed term costs most at light load.

## Light-load efficiency, peak efficiency, and weighted efficiency

**Worked example 549.** Half the time at $10\ \text{W}$ with $\eta = 85\%$ and half at $100\ \text{W}$ with $\eta = 94\%$ gives a weighted efficiency of $1/(0.5/0.85 + 0.5/0.94) = 89.3\%$. That is below the full-load figure, and the gap is the light-load penalty the weighting exposes.

- **Peak efficiency** is the maximum of $\eta(P_{out})$, usually near $50\%$ to $80\%$ load.
- **Light-load efficiency** is $\eta$ at $5\%$ to $20\%$ load, where fixed losses dominate.
- **Weighted efficiency** averages $\eta$ over the load profile, as defined in [Architecture trade-offs](../level-8/architecture-tradeoffs.md).

## Efficiency mapping

An efficiency map records $\eta$ on a grid of load and input voltage. **Worked example 502.** A $3\times3$ grid with loads of $25\%$, $50\%$, and $100\%$ and input voltages of $36$, $48$, and $60\ \text{V}$ gives nine measured points. Plotting them shows the load and voltage where the efficiency peak sits, and the corners of the grid show where a design change would help most.

An efficiency map plots $\eta$ against load and input voltage. Build it from measured or modeled losses at each point. Its purpose is to show where the converter spends its time and where a design change helps most.

## Power-density optimization

**Worked example 177.** Two designs deliver $500\ \text{W}$. Design A occupies $100\ \text{cm}^3$ (density $5\ \text{W/cm}^3$) and design B occupies $80\ \text{cm}^3$ (density $6.25\ \text{W/cm}^3$). B is $25\%$ denser. If B's losses rise by $2\ \text{W}$, its efficiency falls by $2/500 = 0.4$ percentage points, so the density gain must be weighed against that efficiency cost.

Power density is output power per volume, in W/cm³ or W/in³. It rises with frequency, with lower-loss magnetics, and with better thermal paths. Each gain must be checked against efficiency, because higher density usually raises loss and temperature.

## Thermal modeling of magnetics

A magnetic component's temperature rise follows from its core and copper loss and its thermal resistance:

$$
\Delta T = (P_{core} + P_{cu})\,R_{\theta}
$$

Winding loss concentrates near the hot spot, often the inner turns, so a lumped model underestimates the peak. Use a thermal simulation or a measured hot-spot temperature for the final check. The thermal chain is covered in [Thermal, EMI, and reliability](../level-6/thermal-emi-reliability.md).

## Practice problems

**Problem 1.** A core loss of $0.6\ \text{W}$ at $100\ \text{kHz}$ and $0.05\ \text{T}$ rises to what value at $200\ \text{kHz}$ with $\alpha = 1.5$ and $\beta = 2.5$, at the same $B$?

??? success "Solution"
    Ratio: $2^{1.5} = 2.83$. New loss: $0.6\cdot2.83 = 1.70\ \text{W}$.

**Problem 2.** Two converters share $40\ \text{A}$ with a mismatch of $0.2\ \text{V}$ and $Z_{sum} = 0.01\ \Omega$. Find the circulating current and whether it exceeds the load current at $5\ \text{A}$ total.

??? success "Solution"
    $I_{circ} = 0.2/0.01 = 20\ \text{A}$. At a $5\ \text{A}$ total load, $20\ \text{A}$ circulating current is four times the load, so light-load operation is badly hurt. Fix the voltage match before you accept the design.

**Problem 3.** A converter has $V_F = 2.5\ \text{V}$, dead time $100\ \text{ns}$, $I = 8\ \text{A}$, and $f = 250\ \text{kHz}$. Find the dead-time loss per leg.

??? success "Solution"
    $P = 2\cdot2.5\cdot100\times10^{-9}\cdot8\cdot2.5\times10^{5} = 1.0\ \text{W}$.

**Problem 4.** A $2\ \text{W}$ auxiliary load and $3\ \text{W}$ of variable loss at $50\ \text{W}$ output. Find the efficiency. Then find it at $5\ \text{W}$ output with $0.5\ \text{W}$ of variable loss.

??? success "Solution"
    At $50\ \text{W}$: $\eta = 50/55 = 90.9\%$.

    At $5\ \text{W}$: $\eta = 5/(5 + 2 + 0.5) = 5/7.5 = 66.7\%$.

    The fixed $2\ \text{W}$ drops efficiency from $91\%$ to $67\%$ between these two loads.

## Checkpoint

Choose a core material from its saturation flux density, frequency range, and DC bias. Estimate core loss ratios with Steinmetz, dead-time and circulating-current loss, and the efficiency at light load given a fixed auxiliary load.
