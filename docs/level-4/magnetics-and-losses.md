# Magnetics and loss budgets

## Flux swing from volt-seconds

Faraday's law for a winding of $N$ turns on a core of cross-section $A_e$ gives

$$
v = N A_e \frac{dB}{dt}
$$

If a voltage $V$ is applied for a time $t_{on}$, the flux swing is

$$
\Delta B = \frac{V\, t_{on}}{N A_e}
$$

The volt-seconds $V t_{on}$ set the flux swing. A core that sees too much volt-seconds saturates, and its inductance collapses.

For a symmetric excitation that swings between $+B_{pk}$ and $-B_{pk}$, the peak flux density is $B_{pk} = \Delta B/2$. Keep $B_{pk}$ below the saturation flux density at the maximum operating temperature, with margin for temperature and transient conditions.

## Inductance and air gap

**Worked example 548.** With $N = 100$, the core reluctance is $3.98\times10^5$ A·turn/Wb, and a $0.5\ \text{mm}$ gap adds $3.98\times10^6$. Inductance falls from $25\ \text{mH}$ to $100^2/(4.38\times10^6) = 2.3\ \text{mH}$, about a tenth of its ungapped value, while the core stores more energy before it saturates.

For a gapped core, the inductance is

$$
L = \frac{\mu_0 N^2 A_e}{l_g}
$$

where $l_g$ is the air-gap length, when the gap dominates the reluctance. Adding a gap raises the saturation current and stores more energy, at the cost of fringing flux and extra loss in nearby windings.

## Core loss

Core loss follows the Steinmetz relation, which is an empirical fit:

$$
P_v = k\, f^{\alpha}\, B^{\beta}
$$

Typical values for ferrite are $\alpha \approx 1.2$ to $1.6$ and $\beta \approx 2.4$ to $2.8$ over a limited range. Read the constants from the material datasheet, because they change with temperature and frequency.

Total core loss is $P_{core} = P_v V_e$, where $V_e$ is the effective core volume.

## Copper loss, transformer copper loss, and skin depth

**Worked example 574.** A winding of $10\ \text{m}$ of copper wire with cross-section $1\ \text{mm}^2 = 10^{-6}\ \text{m}^2$ has $R_{dc} = \rho l/A = 1.72\times10^{-8}\cdot10/10^{-6} = 0.172\ \Omega$. At $5\ \text{A}$ RMS its copper loss is $25\cdot0.172 = 4.3\ \text{W}$, and skin and proximity effects raise this at high frequency.

DC copper loss is $I_{rms}^2 R_{dc}$. At high frequency, current crowds toward the conductor surface. The skin depth is

$$
\delta = \sqrt{\frac{\rho}{\pi f \mu_0}}
$$

For copper, $\rho = 1.72\times10^{-8}\ \Omega\cdot\text{m}$. Proximity effect from nearby windings adds more loss. Litz wire or thin foil reduces both effects.

## Worked example 178: skin depth and flux swing

**Skin depth at 100 kHz.** Use $\rho = 1.72\times10^{-8}$, $f = 10^5$, and $\mu_0 = 4\pi\times10^{-7}$:

$$
\delta = \sqrt{\frac{1.72\times10^{-8}}{\pi\cdot10^5\cdot4\pi\times10^{-7}}} = \sqrt{4.36\times10^{-8}} \approx 0.21\ \text{mm}
$$

A solid wire thicker than about $0.4\ \text{mm}$ has a conductor region near the surface that carries most of the current at this frequency. Use a smaller strand diameter or foil.

**Flux swing in a forward-type transformer.** A winding sees $12\ \text{V}$ for $5\ \mu\text{s}$ (half of a $10\ \mu\text{s}$ period at $100\ \text{kHz}$ with $D = 0.5$). The volt-seconds are $60\ \mu\text{V·s}$. With $N = 20$ and $A_e = 50\ \text{mm}^2 = 5\times10^{-5}\ \text{m}^2$:

$$
\Delta B = \frac{60\times10^{-6}}{20\cdot5\times10^{-5}} = 0.06\ \text{T}
$$

Symmetric excitation gives $B_{pk} = 0.03\ \text{T}$. Check this against the saturation flux density of the ferrite at the maximum temperature.

## Loss budget

**Worked example 584.** A $200\ \text{W}$ converter at $94\%$ efficiency loses $200(1/0.94 - 1) = 12.8\ \text{W}$. Allocating $40\%$ of that to switches gives $5.1\ \text{W}$ for the switches, $25\%$ (3.2 W) to magnetics, and $35\%$ (4.5 W) to everything else, which is the split the design must then meet term by term.

A loss budget adds the loss terms for each component and compares the sum against the efficiency target. For a converter delivering $P_{out}$ at efficiency $\eta$:

$$
P_{loss} = P_{out}\left(\frac{1}{\eta} - 1\right)
$$

For $P_{out} = 60\ \text{W}$ at $\eta = 0.92$, the total loss is $60(1/0.92 - 1) \approx 5.2\ \text{W}$.

## Worked example 179: loss budget

Split the $5.2\ \text{W}$ budget across the main loss terms:

| Loss term | Estimate | Share |
|---|---|---|
| Switch conduction | $1.4\ \text{W}$ | 27% |
| Switch turn-on and turn-off | $1.1\ \text{W}$ | 21% |
| Diode or synchronous rectifier | $0.9\ \text{W}$ | 17% |
| Magnetic core | $0.7\ \text{W}$ | 13% |
| Magnetic copper | $0.6\ \text{W}$ | 12% |
| Gate drive, output capacitor, other | $0.5\ \text{W}$ | 10% |
| Total | $5.2\ \text{W}$ | 100% |

The largest single term is switch conduction. The second is switching loss, which a higher switching frequency increases. Trading a lower switching frequency for a larger inductor can move the budget toward the core and copper terms. Each step in a design should compare the change in total loss, not only the change in the term being edited.

## Practice problems

**Problem 1.** A boost inductor carries a $3\ \text{A}$ average current with $0.6\ \text{A}$ peak-to-peak ripple. The wire has $R_{dc} = 20\ \text{m}\Omega$. Find the copper loss, taking the ripple RMS as $\Delta I/\sqrt{12}$.

??? success "Solution"
    RMS current: $I_{rms}^2 = I_{avg}^2 + \Delta I^2/12 = 9 + 0.36/12 = 9.03\ \text{A}^2$.

    Copper loss: $P = 9.03\cdot0.020 = 0.18\ \text{W}$.

    The ripple adds only $0.03\ \text{W}$ here, so the average current dominates.

**Problem 2.** A transformer winding sees $24\ \text{V}$ for $2.5\ \mu\text{s}$ per half cycle at $200\ \text{kHz}$. Find the volt-seconds. With $N = 10$ and $A_e = 80\ \text{mm}^2$, find the symmetric flux density $B_{pk}$.

??? success "Solution"
    Volt-seconds: $24\cdot2.5\times10^{-6} = 60\ \mu\text{V·s}$.

    $\Delta B = 60\times10^{-6}/(10\cdot80\times10^{-6}) = 60\times10^{-6}/8\times10^{-4} = 0.075\ \text{T}$.

    Symmetric $B_{pk} = 0.0375\ \text{T}$. This is well below a typical ferrite saturation of about $0.3$ to $0.4\ \text{T}$, but a high temperature lowers the saturation flux density, so check the datasheet at the maximum operating temperature.

**Problem 3.** A converter delivers $100\ \text{W}$ at $\eta = 0.90$. Find the total loss. If the switch conduction loss is $2.5\ \text{W}$, what share of the total does it take, and how much loss remains for all other terms?

??? success "Solution"
    Total loss: $100(1/0.90 - 1) = 11.1\ \text{W}$.

    Conduction share: $2.5/11.1 \approx 22\%$.

    Remaining loss: $11.1 - 2.5 = 8.6\ \text{W}$ for switching, diodes, magnetics, gate drive, and everything else. Each of these terms needs its own estimate before the budget closes.

**Problem 4.** Explain why a design that meets efficiency at full load can still fail thermally at light load or at high ambient temperature.

??? success "Solution"
    Light-load efficiency depends on losses that do not scale with output power, such as gate drive, core loss, and control power. At light load these fixed losses take a larger share of the output, so efficiency drops even when the absolute losses are small.

    High ambient temperature reduces the allowed temperature rise. A device that runs at $85\ \text{°C}$ junction temperature with $40\ \text{°C}$ ambient has $45\ \text{°C}$ of headroom. At $70\ \text{°C}$ ambient, the same loss leaves only $15\ \text{°C}$, so the thermal limit can be reached at a lower loss. Check both the full-load and worst-case ambient conditions.

## Checkpoint

Given a power level, an efficiency target, and a topology, build a loss budget and identify the term to reduce first. Compute the flux swing for a transformer from its volt-seconds and core area.
