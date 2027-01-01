# Semiconductor physics

A power device is a reverse-biased PN junction that must block voltage, plus a conducting region that must carry current with low loss. This page explains the physics that sets those two properties, which the device choices in [Devices, losses, and gate drive](../level-2/devices-and-gate-drive.md) depend on.

## Energy bands

In a crystal, electron energies form bands. The valence band is full at low temperature, and the conduction band is empty. The energy between them is the bandgap $E_g$:

| Material | $E_g$ (eV) | Critical field (approximate) |
|---|---|---|
| Silicon (Si) | 1.12 | about $3\times10^5\ \text{V/cm}$ |
| Silicon carbide (4H-SiC) | 3.26 | about $2.5$ to $3\times10^6\ \text{V/cm}$ |
| Gallium nitride (GaN) | 3.4 | about $3\times10^6\ \text{V/cm}$ |

A wider bandgap means fewer thermally generated carriers at a given temperature, which allows operation at higher temperature. The critical field, the field at which avalanche breakdown occurs, is roughly ten times higher in SiC and GaN than in Si. That is the basis of the voltage advantage of wide-bandgap devices.

## Intrinsic and extrinsic semiconductors

An intrinsic semiconductor has equal electron and hole densities. At 300 K, silicon has an intrinsic carrier density of about $n_i = 10^{10}\ \text{cm}^{-3}$.

Doping adds carriers. In an n-type region with donor density $N_D$, the electron density is approximately $n = N_D$, and the hole density follows from the mass-action law:

$$
p = \frac{n_i^2}{n}
$$

**Worked example 26.** For $N_D = 10^{16}\ \text{cm}^{-3}$ in silicon: $n = 10^{16}$, and $p = 10^{20}/10^{16} = 10^4\ \text{cm}^{-3}$. The minority holes are $10^{12}$ times fewer than the majority electrons.

## PN junction

A PN junction has a built-in potential from the difference in carrier concentration across it:

$$
V_{bi} = \frac{kT}{q}\ln\frac{N_A N_D}{n_i^2}
$$

**Worked example 27.** For $N_A = N_D = 10^{16}\ \text{cm}^{-3}$ in silicon at 300 K, with $kT/q = 0.0259\ \text{V}$:

$$
V_{bi} = 0.0259\cdot\ln\frac{10^{32}}{10^{20}} = 0.0259\cdot27.6 = 0.715\ \text{V}
$$

Forward bias lowers the barrier, and reverse bias widens the depletion region. The depletion region must hold the full reverse voltage, so a high-voltage device needs a thick, lightly doped drift layer.

## Carrier transport: drift and diffusion

Carriers move in two ways.

- **Drift:** in an electric field $E$, carriers move with velocity $v = \mu E$. The drift current density is $J = qn\mu_n E$.
- **Diffusion:** where the carrier density varies, carriers spread from high to low density. The diffusion current density is $J = qD\,dn/dx$.

The two are linked by the Einstein relation $D = \mu kT/q$.

A wide drift region with low doping carries current by drift when it is on, and it blocks voltage by depletion when it is off.

## Breakdown mechanisms

Reverse breakdown in a power device happens by avalanche multiplication: a carrier gains enough energy in the field to create new electron-hole pairs, which multiply into a large current. Zener breakdown, by tunneling, occurs in heavily doped junctions at low voltage.

**Why the drift layer sets voltage.** For a drift region that must hold a voltage $V_B$ at a critical field $E_c$, the required thickness is roughly $W \approx 2V_B/E_c$. Because SiC's critical field is about ten times Si's, a SiC drift layer for the same voltage is roughly ten times thinner, with about one hundredth of the resistance per unit area for a unipolar device.

**Worked example 28.** A $1200\ \text{V}$ drift layer needs $W \approx 2\cdot1200/(3\times10^{5}\ \text{V/cm}) = 0.0080\ \text{cm} = 80\ \mu\text{m}$ in silicon, and about $8\ \mu\text{m}$ in SiC at $3\times10^6\ \text{V/cm}$. The approximation ignores doping details, but the ratio is the useful result.

## Conduction losses

**Worked example 497.** At $10\ \text{A}$, a MOSFET with $R_{DS(on)} = 20\ \text{m}\Omega$ dissipates $10^2\cdot0.020 = 2\ \text{W}$. A diode with a $0.7\ \text{V}$ forward drop at the same current dissipates $0.7\cdot10 = 7\ \text{W}$. The resistive device loses less at this current, and the comparison reverses at low current, where the diode's fixed drop is smaller than $I^2R$.

A conducting device has a resistance set by its doping, thickness, and mobility. Conduction loss is $I^2 R_{on}$ for a MOSFET, or $V_F I$ for a diode with a forward drop. Low-voltage devices are dominated by the channel resistance. High-voltage unipolar devices are dominated by the drift region.

## Switching transitions and charge storage

**Worked example 539.** A current of $0.5\ \text{A}$ flowing for $60\ \text{ns}$ moves $Q = It = 30\ \text{nC}$ of charge. Charge storage sets how long a transition takes, because the device must move this charge before its state changes, and the energy scale of the transition is $QV$.

Switching a bipolar device (a PN diode, or an IGBT's minority-carrier region) requires removing stored minority charge $Q_{rr}$ or the tail charge. Unipolar devices such as Schottky diodes and MOSFETs have little stored charge, which is why they switch faster. Charge storage is the physical origin of the reverse-recovery loss in [Level 1](three-phase-and-losses.md).

## Reverse recovery

**Worked example 29.** A diode with $Q_{rr} = 200\ \text{nC}$ switching $400\ \text{V}$ loses $\tfrac{1}{2}Q_{rr}V = 40\ \mu\text{J}$ per event. At $100\ \text{kHz}$ that is $40\times10^{-6}\cdot10^5 = 4\ \text{W}$.

When a PN diode switches from forward to reverse, its stored charge must be swept out before it can block. The reverse current peaks and then collapses, and that collapse causes the voltage overshoot and loss described in [Three-phase power and losses](three-phase-and-losses.md).

## Thermal effects

**Worked example 540.** A common rule of thumb doubles the leakage current about every $10\ \text{°C}$. Leakage of $1\ \mu\text{A}$ at $25\ \text{°C}$ becomes $2^{(125-25)/10} = 2^{10} = 1024\ \mu\text{A}$, about $1\ \text{mA}$, at $125\ \text{°C}$. The rule is approximate, so use the datasheet curve for the real device.

Heat changes several parameters.

- Intrinsic carrier density rises with temperature, so leakage current increases exponentially.
- Carrier mobility falls with temperature, so on-resistance of a silicon MOSFET rises, roughly doubling from room temperature to $125\ \text{°C}$ in typical devices.
- The forward drop of a diode falls with temperature, which makes diodes easier to parallel at high current.

## Safe operating area

The safe operating area (SOA) is the range of voltage, current, and time a device tolerates without damage. For a MOSFET it is bounded by $R_{DS(on)}$ (current), the maximum voltage, the power limit, and the thermal limit that depends on pulse duration. Operating outside the SOA under a short pulse can destroy a device even when the average power is low.

## Practice problems

**Problem 1.** For $N_A = 10^{15}\ \text{cm}^{-3}$ acceptor doping and $n_i = 10^{10}\ \text{cm}^{-3}$, find the hole density in a p-region and the electron density.

??? success "Solution"
    $p = N_A = 10^{15}\ \text{cm}^{-3}$. $n = n_i^2/p = 10^{20}/10^{15} = 10^5\ \text{cm}^{-3}$.

**Problem 2.** For a PN junction with $N_A = 10^{17}$ and $N_D = 10^{15}$ in silicon at 300 K, find the built-in potential.

??? success "Solution"
    The product is $N_A N_D = 10^{17}\cdot10^{15} = 10^{32}\ \text{cm}^{-6}$. Then $V_{bi} = 0.0259\cdot\ln(10^{32}/10^{20}) = 0.0259\cdot27.6 = 0.715\ \text{V}$.

    The result matches worked example 27, because the built-in potential depends only on the product $N_A N_D$.

**Problem 3.** A 600 V drift layer in silicon uses a critical field of $3\times10^5\ \text{V/cm}$. Find the approximate thickness with $W \approx 2V_B/E_c$, and compare it with a SiC layer at $3\times10^6\ \text{V/cm}$.

??? success "Solution"
    Silicon: $W = 2\cdot600/(3\times10^5) = 0.004\ \text{cm} = 40\ \mu\text{m}$.

    SiC: $W = 1200/(3\times10^6) = 0.0004\ \text{cm} = 4\ \mu\text{m}$.

**Problem 4.** The on-resistance of a silicon MOSFET is $20\ \text{m}\Omega$ at $25\ \text{°C}$. Using a factor of about 2 from room temperature to $125\ \text{°C}$, find the on-resistance at $125\ \text{°C}$ and the conduction loss at $10\ \text{A}$.

??? success "Solution"
    $R_{on}(125\ \text{°C}) \approx 2\cdot20 = 40\ \text{m}\Omega$. Loss: $10^2\cdot0.040 = 4\ \text{W}$, versus $2\ \text{W}$ at room temperature.

    The factor is an estimate. Use the datasheet curve for the final design.

## Checkpoint

Explain why a wide bandgap allows a thinner drift region for the same voltage. Derive the built-in potential of a PN junction from doping and explain why reverse recovery happens.
