# Semiconductor packaging and power modules

The package sets how a power device connects electrically, how its heat leaves, and how long it lasts under thermal cycling. A good die in a poor package fails early. This page covers wire-bonded and press-pack modules, die attach and substrates, double-sided cooling, parasitic inductance, thermomechanical stress, bond-wire degradation, lifetime modeling, and module qualification.

## Wire-bonded power modules

A wire-bonded module connects each die to the substrate with aluminum or copper wires. The wire's resistance and inductance add to the loop.

The resistance of a bond wire is $R = \rho l / A$.

**Worked example 425.** An aluminum bond wire of $300\ \mu\text{m}$ diameter and $5\ \text{mm}$ length has $A = \pi(0.15\times10^{-3})^2 = 7.07\times10^{-8}\ \text{m}^2$ and $R = 2.65\times10^{-8}\cdot5\times10^{-3}/7.07\times10^{-8} = 1.9\ \text{m}\Omega$. A module with many wires in parallel shares the current among them, so a single wire's failure raises the current in the rest.

## Sintered die attachment and silver sintering

A die is attached to its substrate with solder or sintered silver. Sintered silver has a much higher thermal conductivity and melting point than solder, and it resists fatigue better. Its thermal resistance for a thin layer is small.

**Worked example 426.** A $20\ \mu\text{m}$ sintered silver layer with $k = 200\ \text{W/(m·K)}$ over $1\ \text{cm}^2$ has $R = 20\times10^{-6}/(200\cdot10^{-4}) = 0.001\ \text{K/W}$. The same area with a $100\ \mu\text{m}$ solder layer at $50\ \text{W/(m·K)}$ gives $0.02\ \text{K/W}$, twenty times larger.

## Direct-bonded copper and active-metal-brazed substrates

A direct-bonded copper (DBC) substrate bonds copper sheets to a ceramic. An active-metal-brazed (AMB) substrate uses a brazing alloy with an active metal, which gives a stronger bond and better cycling life. Both use ceramics such as alumina, aluminum nitride, or silicon nitride.

**Worked example 427.** An alumina substrate of $0.635\ \text{mm}$ thickness with $k = 24\ \text{W/(m·K)}$ over $1\ \text{cm}^2$ has $R = 0.635\times10^{-3}/(24\cdot10^{-4}) = 0.26\ \text{K/W}$. Aluminum nitride, with higher conductivity, gives a lower value for the same thickness.

## Double-sided cooling

Removing heat from both faces of a die gives two parallel thermal paths, so the resistances combine as $R_{total} = R_1R_2/(R_1 + R_2)$. **Worked example 515.** A top path of $1\ \text{K/W}$ and a bottom path of $1.5\ \text{K/W}$ give $R_{total} = 1.5/2.5 = 0.6\ \text{K/W}$, which is $40\%$ below the better single path. The gain is largest when the two paths are close in value.

Double-sided cooling removes heat from both faces of the die. The two paths run in parallel, so the combined thermal resistance is

$$
R_{total} = \frac{R_1 R_2}{R_1 + R_2}
$$

**Worked example 428.** Two paths of $0.5\ \text{K/W}$ each give $R_{total} = 0.25\ \text{K/W}$, half the single-sided value.

## Press-pack devices

**Worked example 429.** A press-pack die of $1\ \text{cm}^2$ needs a clamp pressure of $5\ \text{MPa}$ for good contact. The clamp force is $F = pA = 5\times10^{6}\cdot10^{-4} = 500\ \text{N}$. Too little force raises the contact resistance, and too much can crack the die.

A press-pack device has no bond wires. A mechanical clamp presses the die between two electrodes, which gives double-sided contact. Its advantages are low inductance, high current, and a failure mode that is usually a short circuit, which keeps a series string conducting. Its drawback is the need for a precise clamp force.

## Embedded power modules

**Worked example 430.** A die embedded in a board has a loop inductance of $2\ \text{nH}$. At $di/dt = 5\ \text{A/ns}$ the overshoot is $2\times10^{-9}\cdot5\times10^{9} = 10\ \text{V}$, which is small against a $650\ \text{V}$ device rating. The low inductance is the main benefit of embedding.

An embedded module places the die inside the PCB or a laminated substrate. Its interconnects are short and the parasitic inductance is low. Heat must leave through the board, so the thermal vias and copper planes in [PCB design](../level-6/pcb-design.md) become part of the power path.

## Parasitic extraction and package inductance optimization

A field solver extracts inductance from the flux linked by the loop: $L = \Phi/I$. **Worked example 514.** A loop linking $2\ \text{nWb}$ of flux per ampere has $L = 2\ \text{nH}$. Optimization shortens the loop, paralleling the current paths to split it, and placing the decoupling capacitor close to the module, and each change is checked by extracting again.

The package's loop inductance sets the overshoot on each switching edge, as in worked example 126 of [Power device physics](../level-2/power-device-physics.md). Extract the inductance from the layout or the package model, then compare it with the device's voltage margin. Reduce it by shortening the loop, paralleling the current paths, and placing the decoupling capacitor close to the module.

## Thermomechanical stress

Materials with different coefficients of thermal expansion (CTE) strain each other when the temperature changes. For two bonded materials with CTE difference $\Delta\alpha$ and temperature swing $\Delta T$, the strain is approximately

$$
\varepsilon = \Delta\alpha\cdot\Delta T
$$

**Worked example 431.** Silicon has a CTE of about $2.6\ \text{ppm/K}$ and copper about $17\ \text{ppm/K}$. Their difference of $14.4\ \text{ppm/K}$ over a $100\ \text{K}$ swing gives a strain of $1.44\times10^{-3}$. The strain is concentrated at the joints and edges, which is where cracks start.

## Solder fatigue and bond-wire degradation

Solder joints fail by fatigue under repeated strain. The Coffin-Manson relation, from [Reliability testing](../level-6/reliability-testing.md), gives the cycles to failure as a power law of the temperature swing.

Bond wires fail by lift-off, which happens when the wire separates from the die metallization. A lifted wire raises the device's on-resistance, which is the usual sign of degradation.

**Worked example 432.** A module's on-resistance rises by $10\%$ from the lift-off of some bond wires. Its conduction loss rises by the same $10\%$ at the same current, and its temperature rise rises with it.

## Power-module lifetime modeling

The lifetime under power cycling follows

$$
N_f = C\,(\Delta T_j)^{-n}
$$

with $n$ often between $4$ and $6$ for bond-wire failures in power cycling. The exponent is larger than for slow thermal cycling, because the junction swings more sharply.

**Worked example 433.** With $n = 5$, doubling the junction swing from $50\ \text{K}$ to $100\ \text{K}$ cuts the cycle life by $2^5 = 32$. A design that doubles the swing loses most of its power-cycling life.

## Advanced thermal interfaces

**Worked example 434.** A phase-change material layer of $20\ \mu\text{m}$ with $k = 5\ \text{W/(m·K)}$ over $1\ \text{cm}^2$ has $R = 20\times10^{-6}/(5\cdot10^{-4}) = 0.04\ \text{K/W}$. Compare that with a $50\ \mu\text{m}$ grease layer at $1\ \text{W/(m·K)}$, which gives $0.5\ \text{K/W}$. The thinner, better material is worth the cost when the device is close to its limit.

Advanced thermal interface materials (TIM) include thin sintered layers, phase-change materials, and liquid-metal compounds. Choose the material for its conductivity, its thickness under pressure, and its life under thermal cycling. Covered in [Thermal, EMI, and reliability](../level-6/thermal-emi-reliability.md).

## Power-module qualification

Qualify a module with:

- Power cycling at stated $\Delta T_j$, to test bond wires and solder.
- Thermal cycling, to test the substrate and attach.
- High-temperature reverse bias (HTRB) and humidity tests, to test the die and the package seal.
- Electrical checks before and after each test, to detect degradation.

Each test has a pass criterion, such as a limit on the on-resistance change, defined in the qualification plan.

## Silver-sintering technology

**Worked example 599.** A $30\ \mu\text{m}$ sintered layer over $1\ \text{cm}^2$ with $k = 200\ \text{W/(m·K)}$ has $R = 30\times10^{-6}/(200\cdot10^{-4}) = 0.0015\ \text{K/W}$. Its low thermal resistance is the reason sintering is chosen for high-power attach, at the cost of a more demanding process.

Silver sintering joins a die to its substrate with a porous silver layer. Its conductivity is far higher than solder's, and it resists fatigue better.

**Worked example 474.** A $20\ \mu\text{m}$ sintered layer over $1\ \text{cm}^2$ with $k = 200\ \text{W/(m·K)}$ has $R = 20\times10^{-6}/(200\cdot10^{-4}) = 0.001\ \text{K/W}$, the value used in the sintered-attachment example above.

## Practice problems

**Problem 1.** A $250\ \mu\text{m}$ diameter aluminum bond wire of $4\ \text{mm}$ length. Find its resistance.

??? success "Solution"
    $A = \pi(0.125\times10^{-3})^2 = 4.91\times10^{-8}\ \text{m}^2$. $R = 2.65\times10^{-8}\cdot4\times10^{-3}/4.91\times10^{-8} = 2.2\ \text{m}\Omega$.

**Problem 2.** A $50\ \mu\text{m}$ solder layer with $k = 50\ \text{W/(m·K)}$ over $2\ \text{cm}^2$. Find the thermal resistance.

??? success "Solution"
    $R = 50\times10^{-6}/(50\cdot2\times10^{-4}) = 0.005\ \text{K/W}$.

**Problem 3.** A module has $n = 4$. The junction swing falls from $80\ \text{K}$ to $40\ \text{K}$. Find the change in cycle life.

??? success "Solution"
    Life ratio $= (80/40)^4 = 2^4 = 16$. The life rises $16$ times.

## Checkpoint

Compute the resistance of a bond wire and the thermal resistance of a die-attach or substrate layer, estimate the strain from a CTE mismatch, and predict the power-cycling life from a junction swing.
