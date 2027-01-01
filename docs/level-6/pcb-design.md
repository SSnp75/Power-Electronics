# Power electronics PCB design

A converter's PCB is part of its circuit. Trace inductance, copper resistance, and thermal paths all change the measured efficiency, the switching waveforms, and the EMI. This page covers the layout rules that matter most for power stages.

## Switching-current loop

The highest-frequency current in a converter flows in a small loop: the input capacitor, the high-side switch, the low-side switch, and back to the capacitor. Every nanohenry of loop inductance $L_{loop}$ produces a voltage spike when the current changes quickly:

$$
V_{spike} = L_{loop}\frac{di}{dt}
$$

**Worked example 237.** A loop has $L_{loop} = 5\ \text{nH}$ and the switch turns off at $di/dt = 2\ \text{A/ns} = 2\times10^{9}\ \text{A/s}$:

$$
V_{spike} = 5\times10^{-9}\cdot2\times10^{9} = 10\ \text{V}
$$

A 10 V spike on a 48 V device is significant, and it adds to the switch's blocking voltage. Reduce the loop area by placing the input capacitor, both switches, and their gate returns as close together as the package allows. Use a ground plane directly below the loop to reduce its inductance.

## Gate-drive return path

**Worked example 238.** A gate-drive return that shares $3\ \text{nH}$ with the power loop sees $L\,di/dt$ when the power current changes. At $di/dt = 4\ \text{A/ns}$, the disturbance on the gate loop is $3\times10^{-9}\cdot4\times10^{9} = 12\ \text{V}$, large enough to cause false turn-on. A separate return path to the source pin removes it.

The gate loop carries the switching charge to and from the gate. If the gate driver return shares the power-source path, the power current induces a voltage in the gate loop and causes false turn-on or ringing. Connect the driver return directly to the source pin, or to a Kelvin source where the package has one.

## Kelvin connections

A Kelvin source pin carries only gate current. Without a Kelvin pin, the power-source current flows through the package's common-source inductance, $L_s$, and the drop $L_s\,di/dt$ opposes the gate drive.

**Worked example 239.** With $L_s = 5\ \text{nH}$ and $di/dt = 2\ \text{A/ns}$, the common-source drop is $5\times10^{-9}\cdot2\times10^{9} = 10\ \text{V}$. The gate sees a voltage that is $10\ \text{V}$ lower than the driver output during the fast edge, which slows turn-on and can cause turn-off ringing. A Kelvin connection removes this drop from the gate loop. The power current flows through a separate pin. This removes the common-source inductance from the gate loop. Use Kelvin connections for current sensing as well: route the sense lines from the sense-resistor pads, not from the main current path.

## Current-sense routing

**Worked example 240.** A shared return of $1\ \text{m}\Omega$ carries $10\ \text{A}$, so it adds $10\ \text{mV}$ to the sense path. On a $100\ \text{mV}$ shunt signal, that is a $10\%$ error. A Kelvin connection routes the sense lines away from the shared current so this drop stays out of the measurement.

Route differential sense lines as a pair, close together, and away from the switch node. Keep them out of the switching loop. Put the filter capacitor at the sense input, not at the remote end of a long trace.

## Copper resistance and trace width

A trace resistance is

$$
R = \frac{\rho\, l}{w\, t}
$$

where $\rho = 1.72\times10^{-8}\ \Omega\cdot\text{m}$ for copper, $l$ is length, $w$ is width, and $t$ is thickness. One ounce of copper is about $35\ \mu\text{m}$ thick.

**Worked example 241.** A $2\ \text{mm}$ wide, $50\ \text{mm}$ long trace on 1 oz copper:

$$
R = \frac{1.72\times10^{-8}\cdot0.05}{0.002\cdot35\times10^{-6}} \approx 0.0123\ \Omega
$$

At $10\ \text{A}$, that trace dissipates $10^2\cdot0.0123 = 1.23\ \text{W}$. Widen the trace, add copper thickness, or use a copper pour for high-current paths. Trace-width tables such as IPC-2152 give the current limit for a temperature rise. Use them for the final choice, because the result depends on internal or external layers and on airflow.

## Thermal vias and copper planes

**Worked example 242.** A $35\ \mu\text{m}$ copper layer spreading heat over $1\ \text{cm}^2$ has a conduction resistance of $R = t/(kA) = 35\times10^{-6}/(390\cdot10^{-4}) = 0.0009\ \text{K/W}$. The copper itself is not the bottleneck. The dielectric and the via array carry most of the thermal resistance, so size the via count for those.

Heat from a power device leaves through its thermal pad into the PCB. Thermal vias conduct that heat to inner or bottom copper planes. A grid of vias under the pad is common. Each via carries a small share of the heat, so plan enough vias and copper area for the loss in the device.

Vias also carry current. A via has a resistance and inductance, so a high-current path should use several vias in parallel.

## DC-link capacitor placement

**Worked example 243.** Suppose the connection between the DC-link capacitor and the switches adds $10\ \text{nH}$ of loop inductance. At $di/dt = 2\ \text{A/ns}$, the added overshoot is $10\times10^{-9}\cdot2\times10^{9} = 20\ \text{V}$. Moving the capacitor closer removes that term from the loop.

The DC-link capacitor must sit closest to the switches it serves, with short, wide connections. A capacitor placed far away adds inductance and raises the voltage overshoot on the switches.

Use several small ceramic capacitors close to the switches for high-frequency decoupling, and a bulk electrolytic or film capacitor farther away for low-frequency ripple.

## Creepage and clearance

**Worked example 244.** A slot cut into the board between two conductors forces the creepage path to go around it. A slot of depth $2\ \text{mm}$ adds about $2\cdot2 = 4\ \text{mm}$ to the surface path. Use this to meet a creepage requirement without widening the board, checking the result against the table value in the applicable insulation standard.

Creepage is the shortest path along a surface between two conductors. Clearance is the shortest path through air. Both depend on the working voltage, the material group, and the pollution degree. The values come from the applicable standard, such as IEC 60664 for insulation coordination or a product safety standard for the equipment.

Do not take spacing numbers from this page. Find the standard that applies to your product and read the table for your voltage, pollution degree, and material group.

## Multilayer PCB stackup and copper-plane design

**Worked example 245.** A power plane pair with $\varepsilon_r = 4.2$ separated by $0.2\ \text{mm}$ gives an interplane capacitance of $C = \varepsilon_0\varepsilon_r A/d = 8.85\times10^{-12}\cdot4.2\cdot10^{-4}/(2\times10^{-4}) = 18.6\ \text{pF}$ per cm². It adds high-frequency decoupling for free, which is why close plane spacing is worth its cost.

A typical four-layer power board places the power layers on the outside and a solid ground plane inside. The inner ground plane gives a low-impedance return for the switching loop and shields the signal layers. Put the power layers on the outside only when the current paths need that copper thickness.

## Busbars and laminated structures

**Worked example 246.** A parallel-plate busbar has inductance per unit length of about $\mu_0 d/w$, where $d$ is the spacing and $w$ the width. For a $0.1\ \text{m}$ run with $d = 0.5\ \text{mm}$ and $w = 50\ \text{mm}$, $L \approx 1.2566\times10^{-6}\cdot0.1\cdot(0.5/50) = 1.26\ \text{nH}$. A wide, closely spaced laminated pair holds the loop inductance to a few nanohenries.

At high current, a laminated busbar replaces wires. Its two conductors are separated by a thin insulator and carry equal and opposite currents. This arrangement places the opposing fields close together, which cancels most of the loop inductance. Busbars are common in traction inverters and high-power modules.

## Power-module integration

**Worked example 247.** A module with $12\ \text{nH}$ of internal loop inductance and a $3\ \text{nH}$ PCB connection has $15\ \text{nH}$ in total. At $di/dt = 3\ \text{A/ns}$ the overshoot is $15\times10^{-9}\cdot3\times10^{9} = 45\ \text{V}$, of which the PCB connection contributes $9\ \text{V}$. The PCB part is the one the layout controls.

A power module packages several switches and their interconnects. Its internal parasitic inductance is set by the manufacturer. Your PCB and busbar must connect to the module's terminals without adding more inductance than the datasheet assumes. Follow the module's recommended layout, which usually shows the loop geometry, the gate-drive connections, and the decoupling placement.

## Grounding strategies

**Worked example 248.** A shared ground segment of $5\ \text{m}\Omega$ that carries $2\ \text{A}$ of return current shifts the reference for everything connected beyond it by $2\cdot0.005 = 10\ \text{mV}$. A sensitive input referenced at that point sees a $10\ \text{mV}$ error that the signal itself never contained.

Grounding sets the return path for every current. A solid ground plane gives the lowest-impedance return for the switching loop, as in the multilayer stackup above. Keep the power return and the signal return separate near the noisy parts, and join them at one point, usually at the connector or the input filter, so that switching return current does not flow through the sensitive signal circuits.

## High-current PCB layout and switching-current loops

**Worked example 249.** The same $10\ \text{A}$ in a $2\ \text{mm}$ wide trace of $35\ \mu\text{m}$ copper has a current density of $10/(2\cdot0.035) = 143\ \text{A/mm}^2$. Widening the trace to $10\ \text{mm}$ gives $10/(10\cdot0.035) = 28.6\ \text{A/mm}^2$. Its resistance falls by a factor of five, so its conduction loss falls by the same factor of five.

High-current PCB layout depends on the same rules as the switching loop above: a short, wide current path, a solid plane underneath, and vias sized to the current. Keep each high-current loop as small as the package allows.

## Power-ground versus signal-ground

**Worked example 250.** A $5\ \text{A}$ power return through a shared $5\ \text{m}\Omega$ segment shifts the signal ground by $5\cdot0.005 = 25\ \text{mV}$. A sense signal of $100\ \text{mV}$ then carries a $25\%$ error. Route the power return separately, and join the grounds at one point.

High-current returns and sensitive sense signals should share no path. A sense ground that carries switching current shifts by the drop across the shared path, which corrupts the measurement. Route the sense lines from a Kelvin point on the shunt, and keep them away from the power return, as covered in [Current-sense routing](#current-sense-routing).

## High-voltage PCB layout

**Worked example 251.** A $400\ \text{V}$ potential across $1\ \text{mm}$ of air is an average field of $0.4\ \text{MV/m}$. Clearance and creepage rules come from the insulation standard, which usually sets the spacing before the field does, so check both.

High-voltage boards need creepage and clearance distances that match the working voltage and the pollution degree, as set by the standard. Add slots or conformal coating where the spacing is tight, and keep high-voltage traces away from low-voltage connectors and test points.

## Practice problems

**Problem 1.** A switching loop of $8\ \text{nH}$ carries a current that turns off at $di/dt = 1.5\ \text{A/ns}$. Find the voltage overshoot. If the device is rated 650 V and the bus is 400 V, does the overshoot fit?

??? success "Solution"
    $V_{spike} = 8\times10^{-9}\cdot1.5\times10^{9} = 12\ \text{V}$.

    Peak voltage: $400 + 12 = 412\ \text{V}$. The 650 V device has a large margin, so this spike is not a risk. A 48 V device in the same loop would see the same 12 V, which would be a much larger fraction of its rating.

**Problem 2.** A 3 mm wide, 80 mm long trace on 2 oz copper ($70\ \mu\text{m}$) carries $20\ \text{A}$. Find the resistance and the power lost.

??? success "Solution"
    $R = 1.72\times10^{-8}\cdot0.08/(0.003\cdot70\times10^{-6}) = 1.376\times10^{-9}/(2.1\times10^{-7}) = 0.00655\ \Omega$.

    Power: $20^2\cdot0.00655 = 2.6\ \text{W}$.

**Problem 3.** A $2\ \text{W}$ device uses a thermal pad with $4$ vias. Each via has $0.3\ \text{°C/W}$ to an inner plane. Assume the vias share the heat equally and the planes act as a single sink. Find the thermal resistance through the vias, and whether 2 W adds $10\ \text{°C}$ or less.

??? success "Solution"
    Four vias in parallel: $0.3/4 = 0.075\ \text{°C/W}$.

    Temperature rise: $2\cdot0.075 = 0.15\ \text{°C}$ across the vias. The vias are not the bottleneck here. The rest of the path, from the inner plane to ambient, usually dominates, so the $10\ \text{°C}$ question depends on that copper area and airflow.

**Problem 4.** Explain why a DC-link capacitor placed $3\ \text{cm}$ away from the switches can cause the overshoot in problem 1 to be worse, even with the same bus voltage.

??? success "Solution"
    The connection from the capacitor to the switches adds loop inductance. A few centimeters of trace contributes several nanohenries, which adds to the loop inductance that sets $V = L\,di/dt$. The higher total inductance produces a larger overshoot at the same current slope. Placing the capacitor close to the switches removes that extra inductance from the loop.

## Checkpoint

Estimate the overshoot from a loop inductance and current slope, size a trace for a given current and temperature rise, and explain why Kelvin connections and short loops matter.
