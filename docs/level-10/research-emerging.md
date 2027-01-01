# Advanced research and emerging technologies

This page covers the frontier of power electronics research: ultra-wide-bandgap devices, cryogenic and superconducting conversion, high-temperature electronics, monolithic and 3D integration, AI-assisted and physics-informed control, self-optimizing converters, and the future grid architectures that depend on them. The values given are approximate and for orientation. Check current literature for the state of the art.

## Ultra-wide-bandgap power devices

**Worked example 581.** A drift layer for $1700\ \text{V}$ in a material with a critical field of $8\ \text{MV/cm}$ needs $W \approx 2V_B/E_c = 3400/(8\times10^{6}) = 4.25\times10^{-4}\ \text{cm} = 4.25\ \mu\text{m}$. The number is illustrative of the scaling, not a measured device.

An ultra-wide-bandgap (UWBG) material has a bandgap larger than GaN and SiC. Approximate bandgaps are $4.8\ \text{eV}$ for gallium oxide and about $5.5\ \text{eV}$ for diamond, against $3.3$ to $3.4\ \text{eV}$ for SiC and GaN. A wider bandgap raises the critical field, so a drift layer for a given voltage can be thinner, as shown in [Semiconductor physics](../level-1/semiconductor-physics.md).

## Diamond and gallium oxide devices

**Worked example 77.** Gallium oxide has an approximate bandgap of $4.8\ \text{eV}$, against about $3.3\ \text{eV}$ for SiC. Its higher critical field makes a drift layer for a given voltage thinner, but its thermal conductivity is low. The thinner layer must therefore be paired with a heat path that removes the loss from a small volume.

Diamond has very high thermal conductivity and critical field, but doping and large single-crystal wafers remain difficult. Gallium oxide has a high critical field and is available as melt-grown substrates, but its thermal conductivity is low, so thermal design is the main challenge.

## Advanced vertical GaN devices

**Worked example 78.** A vertical device conducts through its bulk, so its on-resistance falls roughly in inverse proportion to the conducting area. Doubling the die area at the same voltage rating roughly halves the on-resistance, at the cost of a larger and more expensive die.

Lateral GaN devices conduct on the surface, which limits their voltage. Vertical GaN devices conduct through the bulk, which raises the voltage rating and the current density. The technology is at an early stage, and its reliability data are limited.

## Cryogenic power electronics

**Worked example 79.** The Carnot coefficient of performance for removing heat at $4\ \text{K}$ into a $300\ \text{K}$ environment is $4/(300 - 4) = 0.0135$. The ideal refrigerator therefore needs $1/0.0135 = 74\ \text{W}$ of input for each watt removed at $4\ \text{K}$. Real refrigerators do worse, so cooling power dominates the system budget.

At cryogenic temperatures, carrier mobility changes and dopants can freeze out. Some devices improve, while others need a different design. Cryogenic converters serve quantum computing and space systems, where the cooling power budget sets the design.

## Superconducting power conversion

**Worked example 80.** A superconducting cable carries $5\ \text{kA}$ with no DC resistive loss. Its cost is the cooling: using the $74\ \text{W/W}$ ideal factor at $4\ \text{K}$ from the cryogenic example, a heat leak of $1\ \text{W}$ into the cold section costs about $74\ \text{W}$ of input at Carnot efficiency.

A superconductor carries current with no DC resistance below its critical temperature and critical current. Superconducting cables and magnets reduce conduction loss, but their cooling cost is the trade-off. Superconducting fault-current limiters use the transition to resistive state to limit a fault current.

## High-temperature power electronics

At high temperature, leakage current and threshold drift grow, so a device rated for $175\ \text{°C}$ is outside its rating at $250\ \text{°C}$ unless it is designed for that temperature. The whole stack must share the rating: the die, the die attach, the substrate, the dielectrics, and the seals. The weakest of these sets the real temperature limit, and qualification must test the assembly, not only the die.

Devices at $250\ \text{°C}$ and above need packaging, attach, and dielectrics rated for that temperature. Wide-bandgap semiconductors enable these designs, and the packaging becomes the limit, as in [Packaging and power modules](../level-9/packaging-and-power-modules.md).

## Monolithic power integration and advanced 3D packaging

**Worked example 81.** Stacking two dies with a $10\ \mu\text{m}$ vertical interconnect instead of a $5\ \text{mm}$ board trace shortens the connection by $5\,000\ \mu\text{m}/10\ \mu\text{m} = 500$ times. The shorter path reduces the parasitic inductance that drives overshoot, which is the main reason for 3D integration.

Monolithic integration places power devices, drivers, and control on one chip. 3D packaging stacks dies vertically, which shortens the loop inductance and raises the density. Both face thermal limits, because the heat is generated in a small volume.

## AI-assisted converter control

**Worked example 82.** A learned controller proposes a duty cycle and a current reference. A safety layer accepts them only inside an envelope of duty at most $0.9$ and current at most $10\ \text{A}$. A proposal of $0.95$ duty is clamped to $0.9$ before it reaches the gate driver, so the learned part cannot push the converter outside its verified limits.

AI methods learn control policies or models from data. They can handle nonlinear behavior that a linear model misses. Their risks are the lack of guaranteed stability and the need for a safe fallback controller, so an AI controller is usually wrapped by a verified safety layer.

## Physics-informed machine learning

**Worked example 526.** A loss model is trained on data with a data term of $0.04$ and a physics residual of $0.02$. With a weight $\lambda = 5$, the training loss is $0.04 + 5\cdot0.02 = 0.14$. A weight that is too small lets the model fit the data while breaking the physics, and one that is too large makes it ignore the data, so $\lambda$ is tuned on held-out measurements.

Physics-informed models add the governing equations to the training loss. A model that must satisfy $\dot x = f(x)$ is penalized when its predictions violate it:

$$
\mathcal{L} = \mathcal{L}_{data} + \lambda\,\mathcal{L}_{physics}
$$

This reduces the data needed and keeps the model within physical bounds.

## Self-optimizing power converters

**Worked example 83.** An online search steps the dead time in $5\ \text{ns}$ increments across a $50\ \text{ns}$ range, giving $11$ candidate values. Each trial needs $20\ \text{ms}$ to settle, so a full search takes $11\cdot20 = 220\ \text{ms}$. The search runs only when the load changes, and it stops outside its safe limits.

A self-optimizing converter adjusts its operating point online to minimize loss, for example by tracking the optimum switching frequency or dead time as the load changes. The controller uses measured efficiency or a loss model, and it must stay within its safe operating limits.

## Advanced solid-state transformers and hybrid AC/DC microgrids

**Worked example 84.** If $60\%$ of a $100\ \text{kW}$ load is DC, serving it from the DC bus avoids an AC-DC stage at $95\%$ efficiency. The loss saved is $60\cdot(1/0.95 - 1) = 3.2\ \text{kW}$. That saving is the benefit the hybrid architecture must justify against its added complexity.

The advanced solid-state transformer (covered in [Advanced technologies](../level-8/advanced-technologies.md)) is a research topic for medium-voltage distribution. Hybrid AC/DC microgrids combine AC and DC buses through converters, so each load connects to the bus type that suits it.

## Energy-internet architectures

**Worked example 85.** Ten microgrids each offer $20\ \text{kW}$ of export, or $200\ \text{kW}$ in total. A feeder limit of $150\ \text{kW}$ means the coordinator must accept only $150\ \text{kW}$ of that offer, and it allocates the accepted amount across the microgrids by an agreed rule.

An energy-internet architecture connects distributed sources, storage, and loads through a network of converters and communication. Its challenges are interoperability, protection, and market coordination, covered in [Distributed power systems](../level-9/distributed-power-systems.md).

## Next-generation high-density power conversion

**Worked example 86.** Raising power density from $2\ \text{kW/L}$ to $5\ \text{kW/L}$ is a factor of $2.5$. At the same efficiency, the loss must fall by the same factor of $2.5$ in the smaller volume, or the temperature rise rises. Density gains are only real when the loss and the heat path scale with them.

Density goals drive the integration of devices, magnetics, and packaging. Each gain in frequency must be balanced against loss and thermal limits, as shown in [Power density](../level-8/advanced-technologies.md).

## 3D power packaging

**Worked example 582.** If inductance scales with interconnect length, a $0.5\ \text{mm}$ vertical connection has about one tenth the inductance of a $5\ \text{mm}$ lateral one with the same cross-section. That ratio is a first-order estimate, and the extracted inductance of the real structure replaces it.

Stacking dies shortens the vertical interconnect, and its inductance scales roughly with its length, $L \propto \ell$. Shorter interconnects reduce overshoot and loss, which is the main motivation for 3D integration.

## Energy internet

**Worked example 583.** Ten participants offer $20\ \text{kW}$ each, but a feeder limit of $150\ \text{kW}$ allows only $150\ \text{kW}$ of that. Sharing the accepted power equally gives $150/10 = 15\ \text{kW}$ each. The allocation rule is agreed in advance, because an equal split is only one of several fair options.

An energy internet connects many sources, stores, and loads through converters and communication. Each export must satisfy the limit of its feeder, $P_{export} \le P_{limit}$, and the coordinator allocates the accepted power among the participants.

## Practice problems

**Problem 1.** A material has a bandgap of $4.8\ \text{eV}$ and a critical field $3$ times that of SiC. For the same voltage, how does the drift thickness compare with SiC, if the critical field scales linearly?

??? success "Solution"
    The thickness scales as $1/E_c$, so it is $1/3$ of the SiC value, assuming the same voltage and doping model.

**Problem 2.** A physics-informed loss has a data term of $0.04$ and a physics residual of $0.02$, with $\lambda = 5$. Find the total loss.

??? success "Solution"
    $0.04 + 5\cdot0.02 = 0.14$.

**Problem 3.** A converter delivers $1\ \text{kW}$ at $97\%$ efficiency. A self-optimizing change raises its efficiency to $97.6\%$. Find the saving in loss.

??? success "Solution"
    Loss at $97\%$: $1000(1/0.97 - 1) = 30.9\ \text{W}$. At $97.6\%$: $1000(1/0.976 - 1) = 24.6\ \text{W}$. Saving: $6.3\ \text{W}$.

## Checkpoint

Explain how the critical field of a material sets the drift thickness, and weigh an AI control method against the safety it needs.
