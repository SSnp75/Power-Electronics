# Advanced research and emerging technologies

This page covers the frontier of power electronics research: ultra-wide-bandgap devices, cryogenic and superconducting conversion, high-temperature electronics, monolithic and 3D integration, AI-assisted and physics-informed control, self-optimizing converters, and the future grid architectures that depend on them. The values given are approximate and for orientation. Check current literature for the state of the art.

## Ultra-wide-bandgap power devices

An ultra-wide-bandgap (UWBG) material has a bandgap larger than GaN and SiC. Approximate bandgaps are $4.8\ \text{eV}$ for gallium oxide and about $5.5\ \text{eV}$ for diamond, against $3.3$ to $3.4\ \text{eV}$ for SiC and GaN. A wider bandgap raises the critical field, so a drift layer for a given voltage can be thinner, as shown in [Semiconductor physics](../level-1/semiconductor-physics.md).

## Diamond and gallium oxide devices

Diamond has very high thermal conductivity and critical field, but doping and large single-crystal wafers remain difficult. Gallium oxide has a high critical field and is available as melt-grown substrates, but its thermal conductivity is low, so thermal design is the main challenge.

## Advanced vertical GaN devices

Lateral GaN devices conduct on the surface, which limits their voltage. Vertical GaN devices conduct through the bulk, which raises the voltage rating and the current density. The technology is at an early stage, and its reliability data are limited.

## Cryogenic power electronics

At cryogenic temperatures, carrier mobility changes and dopants can freeze out. Some devices improve, while others need a different design. Cryogenic converters serve quantum computing and space systems, where the cooling power budget sets the design.

## Superconducting power conversion

A superconductor carries current with no DC resistance below its critical temperature and critical current. Superconducting cables and magnets reduce conduction loss, but their cooling cost is the trade-off. Superconducting fault-current limiters use the transition to resistive state to limit a fault current.

## High-temperature power electronics

Devices at $250\ \text{°C}$ and above need packaging, attach, and dielectrics rated for that temperature. Wide-bandgap semiconductors enable these designs, and the packaging becomes the limit, as in [Packaging and power modules](../level-9/packaging-and-power-modules.md).

## Monolithic power integration and advanced 3D packaging

Monolithic integration places power devices, drivers, and control on one chip. 3D packaging stacks dies vertically, which shortens the loop inductance and raises the density. Both face thermal limits, because the heat is generated in a small volume.

## AI-assisted converter control

AI methods learn control policies or models from data. They can handle nonlinear behavior that a linear model misses. Their risks are the lack of guaranteed stability and the need for a safe fallback controller, so an AI controller is usually wrapped by a verified safety layer.

## Physics-informed machine learning

Physics-informed models add the governing equations to the training loss. A model that must satisfy $\dot x = f(x)$ is penalized when its predictions violate it:

$$
\mathcal{L} = \mathcal{L}_{data} + \lambda\,\mathcal{L}_{physics}
$$

This reduces the data needed and keeps the model within physical bounds.

## Self-optimizing power converters

A self-optimizing converter adjusts its operating point online to minimize loss, for example by tracking the optimum switching frequency or dead time as the load changes. The controller uses measured efficiency or a loss model, and it must stay within its safe operating limits.

## Advanced solid-state transformers and hybrid AC/DC microgrids

The advanced solid-state transformer (covered in [Advanced technologies](../level-8/advanced-technologies.md)) is a research topic for medium-voltage distribution. Hybrid AC/DC microgrids combine AC and DC buses through converters, so each load connects to the bus type that suits it.

## Energy-internet architectures

An energy-internet architecture connects distributed sources, storage, and loads through a network of converters and communication. Its challenges are interoperability, protection, and market coordination, covered in [Distributed power systems](../level-9/distributed-power-systems.md).

## Next-generation high-density power conversion

Density goals drive the integration of devices, magnetics, and packaging. Each gain in frequency must be balanced against loss and thermal limits, as shown in [Power density](../level-8/advanced-technologies.md).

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
