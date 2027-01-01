# Circuit analysis methods

The transient and AC methods in [Circuit transients](circuit-transients.md) and [Three-phase power](three-phase-and-losses.md) rest on a small set of analysis tools. This page covers those tools: Ohm's and Kirchhoff's laws, nodal and mesh analysis, equivalent circuits, superposition, maximum power transfer, and the phasor and admittance methods used for AC steady state.

## Ohm's law and power

**Worked example 535.** A $50\ \Omega$ resistor carrying $0.2\ \text{A}$ drops $10\ \text{V}$ and dissipates $2\ \text{W}$. Doubling the voltage across the same resistor doubles the current and quadruples the power: $20\ \text{V}$ gives $400/50 = 8\ \text{W}$.

**Worked example 492.** A $6\ \Omega$ resistor across $12\ \text{V}$ carries $I = 2\ \text{A}$ and dissipates $P = 24\ \text{W}$. The same power follows from $I^2R = 4\cdot6 = 24\ \text{W}$ and from $V^2/R = 144/6 = 24\ \text{W}$, so the three forms agree.

For a resistor, $V = IR$. The power it dissipates is

$$
P = VI = I^2R = \frac{V^2}{R}
$$

## Kirchhoff's laws

- **Current law (KCL):** the currents entering a node sum to zero.
- **Voltage law (KVL):** the voltage rises and drops around any closed loop sum to zero.

Every nodal and mesh method below is KCL or KVL written for a particular set of unknowns.

**Worked example 1.** Three resistors $R_1 = 2\ \Omega$, $R_2 = 4\ \Omega$, and $R_3 = 6\ \Omega$ are in series across $12\ \text{V}$. The series current is $I = 12/12 = 1\ \text{A}$. KVL around the loop gives the voltage drops $2\ \text{V}$, $4\ \text{V}$, and $6\ \text{V}$, which sum to $12\ \text{V}$. KCL holds at each junction because the same $1\ \text{A}$ enters and leaves each node.

## Nodal analysis

Choose a reference (ground) node and write KCL at each other node, with currents written as voltage differences divided by resistance.

**Worked example 2.** A $2\ \text{A}$ current source feeds a node connected to ground through $R_1 = 4\ \Omega$ and $R_2 = 4\ \Omega$ in parallel. KCL at the node gives $2 = V/4 + V/4$, so $V = 4\ \text{V}$. The equivalent resistance $R_1\|R_2 = 2\ \Omega$ times $2\ \text{A}$ gives the same result.

## Mesh analysis

Assign a loop current to each independent loop and write KVL around each loop.

**Worked example 3.** Loop 1 has a $10\ \text{V}$ source, $R_1 = 2\ \Omega$, and a shared resistor $R_3 = 5\ \Omega$. Loop 2 has $R_2 = 3\ \Omega$ and the shared $R_3$. The KVL equations are

$$
(R_1 + R_3)I_1 - R_3 I_2 = 10, \qquad -R_3 I_1 + (R_2 + R_3) I_2 = 0
$$

that is, $7I_1 - 5I_2 = 10$ and $-5I_1 + 8I_2 = 0$. Solving gives $I_1 = 80/31 = 2.58\ \text{A}$ and $I_2 = 1.61\ \text{A}$.

## Thévenin and Norton equivalents

Any linear two-terminal network can be replaced by a voltage source $V_{th}$ in series with $R_{th}$ (Thévenin), or a current source $I_N$ in parallel with $R_{th}$ (Norton). The two are related by

$$
I_N = \frac{V_{th}}{R_{th}}
$$

$V_{th}$ is the open-circuit voltage, and $R_{th}$ is the resistance seen looking back into the network with its independent sources turned off.

**Worked example 4.** A $12\ \text{V}$ source feeds a divider of $R_1 = 3\ \Omega$ in series with $R_2 = 6\ \Omega$. Across $R_2$:

$$
V_{th} = 12\cdot\frac{6}{9} = 8\ \text{V}, \qquad R_{th} = 3\|6 = 2\ \Omega, \qquad I_N = 4\ \text{A}
$$

## Superposition

In a linear network with several independent sources, the response is the sum of the responses to each source acting alone, with the other voltage sources shorted and current sources opened.

**Worked example 5.** Use the $12\ \text{V}$ source with $R_1 = 3\ \Omega$ in series, and $R_2 = 6\ \Omega$ from the node to ground. Add a $2\ \text{A}$ current source injecting into the same node. Find the node voltage $V$.

- With the $12\ \text{V}$ source alone (current source opened), $V = 12\cdot6/9 = 8\ \text{V}$.
- With the current source alone (voltage source shorted), $R_1\|R_2 = 2\ \Omega$ carries the current, so $V = 2\cdot2 = 4\ \text{V}$.
- The total is $V = 8 + 4 = 12\ \text{V}$.

Check with KCL at the node: $(V - 12)/3 + V/6 = 2$, which gives $V = 12\ \text{V}$.

## Maximum power transfer

A source with Thévenin resistance $R_{th}$ delivers the most power to a load $R_L$ when $R_L = R_{th}$. The power is

$$
P_{max} = \frac{V_{th}^2}{4R_{th}}
$$

**Worked example 6.** With $V_{th} = 8\ \text{V}$ and $R_{th} = 2\ \Omega$ from worked example 4, the maximum load power is $64/8 = 8\ \text{W}$, delivered when $R_L = 2\ \Omega$. Matching impedance maximizes power, but it halves the efficiency, so power converters avoid matching and aim for low source impedance.

## AC steady-state analysis and phasors

For a sinusoid at angular frequency $\omega$, use phasors. The impedances are

$$
Z_R = R, \qquad Z_L = j\omega L, \qquad Z_C = \frac{1}{j\omega C}
$$

The admittance is $Y = 1/Z = G + jB$, where $G$ is the conductance and $B$ the susceptance.

**Worked example 7.** A $10\ \Omega$ resistor in series with $L = 10\ \text{mH}$ at $f = 1\ \text{kHz}$:

$$
\omega L = 2\pi\cdot1000\cdot0.01 = 62.8\ \Omega, \qquad |Z| = \sqrt{10^2 + 62.8^2} = 63.6\ \Omega
$$

At $10\ \text{V}$ RMS, the current is $10/63.6 = 0.157\ \text{A}$ RMS.

## Unbalanced three-phase loads

A balanced load has equal phase currents, 120° apart, so the neutral current is zero. An unbalanced load produces a neutral current equal to the phasor sum of the phase currents.

**Worked example 8.** Phase currents are $10\angle0^\circ$, $8\angle{-120^\circ}$, and $6\angle120^\circ$ A. Their sum is

$$
I_N = 10 + 8(-0.5 - j0.866) + 6(-0.5 + j0.866) = -j1.73\ \text{A}
$$

A neutral current of $1.73\ \text{A}$ flows even though the line currents are large. Unbalance also produces negative-sequence current, which heats motors and generators.

## Frequency-domain analysis

**Worked example 9.** For an RC low-pass with $R = 1\ \text{k}\Omega$ and $C = 1\ \mu\text{F}$, $H(j\omega) = 1/(1 + j\omega RC)$. The corner is $f_c = 1/(2\pi RC) = 159\ \text{Hz}$. At $f = 1\ \text{kHz}$, $\omega RC = 6.28$, so $|H| = 1/\sqrt{1 + 39.5} = 0.157$, or $-16.1\ \text{dB}$.

For a linear circuit, the transfer function from input to output is the ratio of their phasors at each frequency. Its magnitude and phase form the Bode plot covered in [Mathematics](math-for-power-electronics.md). Use the frequency-domain view when a filter or a loop's response matters, and the time-domain view when you need the waveform.

## Voltage, current, power, and energy

**Worked example 494.** A $12\ \text{V}$ source delivering $2\ \text{A}$ for $5$ minutes supplies power $P = 24\ \text{W}$ and energy $E = Pt = 24\cdot300 = 7200\ \text{J}$. Energy is the integral of power over time, so a short high-power burst and a long low-power run can store the same energy.

Voltage is energy per unit charge, $v = dw/dq$. Current is charge per unit time, $i = dq/dt$. Power is $p = vi$, and energy is the integral of power over time. In a converter, power balance means the input power minus the losses equals the output power, which is the basis of every efficiency calculation in this course.

## Complex impedance and admittance

**Worked example 536.** A $100\ \Omega$ resistor in parallel with an inductor of reactance $X = 50\ \Omega$ has admittances $0.01\ \text{S}$ and $-j0.02\ \text{S}$. The total is $Y = 0.01 - j0.02\ \text{S}$ with $|Y| = 0.0224\ \text{S}$, so the equivalent impedance has magnitude $1/0.0224 = 44.7\ \Omega$.

Admittance is $Y = 1/Z$. **Worked example 491.** For $Z = 3 + j4\ \Omega$, $Y = (3 - j4)/25 = 0.12 - j0.16\ \text{S}$. Series branches add their impedances, and parallel branches add their admittances.

An impedance $Z = R + jX$ combines resistance and reactance. Its admittance $Y = 1/Z = G + jB$ is the natural form for parallel branches, where admittances add. Use admittance for parallel networks and impedance for series networks.

## Balanced and unbalanced loads

**Worked example 10.** Take a $230\ \text{V}$ phase voltage with phase impedances of $10\ \Omega$ (phase A) and $20\ \Omega$ (phases B and C). The currents are $23\angle0^\circ$, $11.5\angle-120^\circ$, and $11.5\angle120^\circ$ A. Their sum is $23 - 11.5 = 11.5\ \text{A}$, so the neutral carries $11.5\ \text{A}$ even though the source is balanced. A balanced load would give zero neutral current.

A load is balanced when its three phase impedances are equal. The unbalanced case is the one worked in example 8 above, and it matters because negative-sequence currents heat rotating machines and stress converters on a weak grid.

## Practice problems

**Problem 1.** A $5\ \text{A}$ source feeds a node connected to ground through $10\ \Omega$ and $5\ \Omega$ in parallel. Find the node voltage.

??? success "Solution"
    Parallel resistance: $10\|5 = 3.33\ \Omega$. Node voltage: $5\cdot3.33 = 16.7\ \text{V}$.

**Problem 2.** Two loops share a $4\ \Omega$ resistor. Loop 1 has a $12\ \text{V}$ source and a $2\ \Omega$ resistor. Loop 2 has a $6\ \Omega$ resistor. Write the mesh equations and solve for the loop currents.

??? success "Solution"
    Loop 1: $(2+4)I_1 - 4I_2 = 12$, so $6I_1 - 4I_2 = 12$.

    Loop 2: $-4I_1 + (6+4)I_2 = 0$, so $-4I_1 + 10I_2 = 0$, giving $I_2 = 0.4I_1$.

    Substituting: $6I_1 - 1.6I_1 = 12$, so $I_1 = 2.73\ \text{A}$ and $I_2 = 1.09\ \text{A}$.

**Problem 3.** A source has $V_{th} = 24\ \text{V}$ and $R_{th} = 6\ \Omega$. Find the load resistance and power for maximum power transfer, and the efficiency at that operating point.

??? success "Solution"
    $R_L = R_{th} = 6\ \Omega$. Current: $24/12 = 2\ \text{A}$. Load power: $2^2\cdot6 = 24\ \text{W}$.

    Source power: $24\cdot2 = 48\ \text{W}$. Efficiency: $24/48 = 50\%$, as expected for matched impedance.

**Problem 4.** A $100\ \mu\text{F}$ capacitor and a $20\ \Omega$ resistor are in series at $60\ \text{Hz}$. Find the impedance magnitude.

??? success "Solution"
    $X_C = 1/(2\pi\cdot60\cdot100\times10^{-6}) = 26.5\ \Omega$. $|Z| = \sqrt{20^2 + 26.5^2} = 33.2\ \Omega$.

## Checkpoint

Solve a resistive network with nodal or mesh analysis, reduce a network to its Thévenin equivalent, and compute the impedance and current of an RLC branch at a given frequency.
