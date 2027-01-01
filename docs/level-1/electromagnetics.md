# Electromagnetic fundamentals

Every magnetic component in a converter obeys Maxwell's equations. This page covers the parts of electromagnetics that set the behavior of inductors, transformers, and parasitic elements: flux, permeability, reluctance, hysteresis, eddy currents, mutual and leakage inductance, and parasitic capacitance.

## Maxwell's equations

In integral form, the four equations are:

1. **Gauss's law:** the electric flux through a closed surface equals the enclosed charge.
2. **Gauss's law for magnetism:** the net magnetic flux through any closed surface is zero.
3. **Faraday's law:** $\oint \mathbf{E}\cdot d\mathbf{l} = -\dfrac{d\Phi}{dt}$. A changing flux induces a voltage around a loop.
4. **Ampère's law with Maxwell's correction:** $\oint \mathbf{H}\cdot d\mathbf{l} = I_{enc} + \dfrac{d\Phi_E}{dt}$. A current, or a changing electric field, produces a magnetic field around it.

For converter magnetics, Faraday's law gives the voltage across a winding, and Ampère's law gives the magnetizing force.

## Flux, flux density, and magnetic field intensity

Magnetic flux $\Phi$ is the integral of flux density $B$ over an area: $\Phi = BA$ for uniform $B$ perpendicular to area $A$.

The field intensity $H$ and flux density $B$ relate through the permeability $\mu$:

$$
B = \mu H, \qquad \mu = \mu_0\mu_r, \qquad \mu_0 = 4\pi\times10^{-7}\ \text{H/m}
$$

For a long solenoid or a toroidal core of mean length $l$ carrying current $I$ in $N$ turns, Ampère's law gives $H = NI/l$.

## Reluctance and inductance

Reluctance is the magnetic analog of resistance:

$$
\mathcal{R} = \frac{l}{\mu A}
$$

and the inductance of $N$ turns is

$$
L = \frac{N^2}{\mathcal{R}}
$$

**Worked example 12.** A toroid has mean length $l = 0.1\ \text{m}$, cross-section $A = 10^{-4}\ \text{m}^2$, and $\mu_r = 2000$ with $N = 100$ turns:

$$
\mathcal{R} = \frac{0.1}{4\pi\times10^{-7}\cdot2000\cdot10^{-4}} = 3.98\times10^{5}\ \text{A·turn/Wb}, \qquad L = \frac{100^2}{3.98\times10^{5}} = 25\ \text{mH}
$$

An air gap adds reluctance in series. A gap of $0.5\ \text{mm}$ in the same core adds $l_g/(\mu_0 A) = 5\times10^{-4}/(4\pi\times10^{-7}\cdot10^{-4}) = 3.98\times10^{6}$, which is ten times the core's reluctance. The inductance drops to about $2.3\ \text{mH}$, and the core stores more energy before it saturates. This is why gapped cores tolerate higher DC current.

## Magnetic hysteresis

A ferromagnetic core's $B$-$H$ curve is a loop when the field is cycled. The energy lost per cycle equals the area of the loop, and the power loss is

$$
P_h = f \cdot \text{(loop area)}
$$

Hysteresis loss rises with flux swing and frequency, and it is a large part of core loss, as covered in [Magnetic materials and loss models](../level-4/magnetic-materials-and-loss-models.md).

## Eddy currents

**Worked example 537.** Eddy loss scales as $f^2B^2t^2$. Going from $0.35\ \text{mm}$ to $0.1\ \text{mm}$ laminations at the same $f$ and $B$ gives $(0.1/0.35)^2 = 0.082$, or about $8\%$ of the original eddy loss. Thinner laminations are the standard fix for eddy loss in a laminated core.

A changing flux induces circulating currents in the core material. For a thin lamination of thickness $t$, the classical eddy-current loss scales as

$$
P_e \propto f^2 B^2 t^2
$$

Doubling the lamination thickness quadruples the eddy loss, so thin laminations and ferrites (which are insulating) reduce eddy current loss.

## Skin and proximity effects

**Worked example 13.** Skin depth scales as $1/\sqrt{f}$. From $0.209\ \text{mm}$ at $100\ \text{kHz}$, the depth at $50\ \text{kHz}$ is $0.209\cdot\sqrt{100/50} = 0.296\ \text{mm}$. Halving the frequency raises the depth by $\sqrt{2}$.

Skin effect concentrates current near the conductor surface at high frequency. Proximity effect does the same from nearby conductors' fields. Both raise the winding's AC resistance, and both are covered with the skin depth formula in [Magnetics and loss budgets](../level-4/magnetics-and-losses.md).

## Leakage and mutual inductance

Two coupled windings have a mutual inductance $M$ related to their self-inductances by the coupling coefficient $k$:

$$
M = k\sqrt{L_1 L_2}
$$

The leakage inductance is the part of the self-inductance that does not couple: $L_{lk} = (1 - k^2)L_1$.

**Worked example 14.** Windings of $L_1 = 100\ \mu\text{H}$ and $L_2 = 400\ \mu\text{H}$ with $k = 0.95$ have $M = 0.95\sqrt{4\times10^{-8}} = 190\ \mu\text{H}$. The leakage on winding 1 is $(1 - 0.9025)\cdot100\ \mu\text{H} = 9.75\ \mu\text{H}$.

## Parasitic capacitance

A parallel-plate capacitance is $C = \varepsilon_0\varepsilon_r A/d$. Two copper areas on a PCB create a capacitance, and so do the windings of a transformer.

**Worked example 15.** A $10\ \text{mm}^2$ pad faces a ground plane across $0.2\ \text{mm}$ of FR-4 with $\varepsilon_r = 4.5$:

$$
C = 8.85\times10^{-12}\cdot4.5\cdot\frac{10^{-5}}{2\times10^{-4}} = 2.0\ \text{pF}
$$

At 400 V and 100 kHz, 2 pF carries a displacement current of about $C\,dv/dt$ with $dv/dt = 400/\text{rise time}$. A 10 ns edge gives $2\times10^{-12}\cdot4\times10^{10} = 0.08\ \text{A}$, which is a real noise current.

## Electromagnetic energy storage

**Worked example 493.** An inductor of $2\ \text{mH}$ carrying $5\ \text{A}$ stores $\tfrac{1}{2}\cdot2\times10^{-3}\cdot25 = 25\ \text{mJ}$. In field terms the energy density is $B^2/(2\mu)$. The stored energy depends on the inductance and the peak current, not on the winding voltage.

Magnetic energy in an inductor is $E = \tfrac{1}{2}LI^2$. The energy density in a material is $B^2/(2\mu)$. Electric energy in a capacitor is $E = \tfrac{1}{2}CV^2$.

## High-frequency electromagnetic effects

**Worked example 16.** The free-space wavelength is $\lambda = c/f$, which is $30\ \text{m}$ at $10\ \text{MHz}$ and $0.3\ \text{m}$ at $1\ \text{GHz}$. A $3\ \text{cm}$ trace is $0.1\%$ of a wavelength at $10\ \text{MHz}$, so it acts as a lumped element, but it is $10\%$ of a wavelength at $1\ \text{GHz}$ and behaves as a transmission line.

At high frequency, the wavelength becomes comparable to the board and cable dimensions, so trace lengths act as transmission lines, and radiation from loops becomes significant. Loop area and dimensions that were negligible at 50 Hz set the EMI behavior at 10 MHz. This is the physical reason for the layout rules in [PCB design](../level-6/pcb-design.md).

## Magnetic circuit modeling and magnetic saturation

A magnetic circuit is modeled like an electric circuit. Flux is the current, reluctance is the resistance, and magnetomotive force $NI$ is the voltage. Series and parallel reluctances combine the same way as resistors, which makes a core with an air gap easy to analyze.

Magnetic saturation occurs when the flux density reaches $B_{sat}$. Above it, the permeability falls toward $\mu_0$, so the inductance drops sharply, and the current rises without limit in the inductor. The saturation check in [Magnetic materials and loss models](../level-4/magnetic-materials-and-loss-models.md) sets the peak flux with margin below $B_{sat}$.

## Electric and magnetic fields and electromagnetic coupling

**Worked example 17.** The energy density of an electric field in air is $\tfrac{1}{2}\varepsilon_0 E^2$. At $E = 1\ \text{MV/m}$ it is $\tfrac{1}{2}\cdot8.85\times10^{-12}\cdot10^{12} = 4.4\ \text{J/m}^3$. A gap of $1\ \text{cm}^3$ under that field holds about $4.4\ \mu\text{J}$, which is small, but it is the energy a discharge in that gap releases.

Electric fields store energy between conductors at different potentials, and magnetic fields store energy around conductors carrying current. Electromagnetic coupling transfers energy between circuits through shared flux (mutual inductance) or shared electric field (capacitive coupling). Transformers use the first, and the common-mode noise path in [EMI measurement and design](../level-6/emi-measurement-and-design.md) uses the second.

## Practice problems

**Problem 1.** A toroid has $\mu_r = 1000$, $A = 2\ \text{cm}^2$, and $l = 8\ \text{cm}$. Find its reluctance, and the inductance with $N = 50$ turns.

??? success "Solution"
    $A = 2\times10^{-4}\ \text{m}^2$, $l = 0.08\ \text{m}$. $\mathcal{R} = 0.08/(4\pi\times10^{-7}\cdot1000\cdot2\times10^{-4}) = 0.08/(2.513\times10^{-7}) = 3.18\times10^{5}$.

    $L = 50^2/3.18\times10^{5} = 7.9\ \text{mH}$.

**Problem 2.** Two windings have $L_1 = 50\ \mu\text{H}$, $L_2 = 200\ \mu\text{H}$, and $k = 0.98$. Find the mutual inductance and the leakage on winding 1.

??? success "Solution"
    $M = 0.98\sqrt{50\times10^{-6}\cdot200\times10^{-6}} = 0.98\cdot100\ \mu\text{H} = 98\ \mu\text{H}$.

    Leakage on winding 1: $(1 - 0.9604)\cdot50\ \mu\text{H} = 1.98\ \mu\text{H}$.

**Problem 3.** Laminations of $0.35\ \text{mm}$ produce a given eddy loss. Find the loss ratio for $0.1\ \text{mm}$ laminations at the same $f$ and $B$.

??? success "Solution"
    Ratio: $(0.1/0.35)^2 = 0.082$. The thin laminations have about $8\%$ of the eddy loss.

**Problem 4.** A $5\ \text{mm}^2$ copper pad faces a plane across $0.1\ \text{mm}$ of material with $\varepsilon_r = 4$. Find the capacitance.

??? success "Solution"
    $C = 8.85\times10^{-12}\cdot4\cdot(5\times10^{-6})/(10^{-4}) = 8.85\times10^{-12}\cdot4\cdot0.05 = 1.77\ \text{pF}$.

## Checkpoint

Derive the inductance of a gapped core from its reluctance, relate mutual and leakage inductance through the coupling coefficient, and explain why eddy loss depends on lamination thickness.
