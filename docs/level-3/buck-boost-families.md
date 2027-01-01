# Buck, boost, and buck-boost

These three converters are the building blocks for the rest of the curriculum. The derivations below assume ideal components and steady state, with $D$ as the switch duty cycle and $T_s = 1/f_{sw}$.

## Two principles used in every derivation

**Worked example 149.** Charge balance for a capacitor carrying $+2\ \text{A}$ for $40\%$ of the period needs an average of zero. The other $60\%$ must carry $-2\cdot0.4/0.6 = -1.33\ \text{A}$, since $2\cdot0.4 = 0.8 = 1.33\cdot0.6$.

**Volt-second balance.** In steady state, the average voltage across an inductor over one period is zero. So the volt-seconds applied during on time equal the volt-seconds applied during off time.

**Charge balance.** In steady state, the average current through a capacitor over one period is zero.

Volt-second balance gives the conversion ratio. Charge balance gives the output-capacitor current.

## Buck converter (step-down)

**Worked example 573.** A buck from $12\ \text{V}$ to $5\ \text{V}$ has ideal duty $D = 5/12 = 0.417$. Its average inductor current equals the output current, so a $2\ \text{A}$ load means $2\ \text{A}$ in the inductor on average, with the ripple riding on top of it.

With the switch on, the inductor sees $V_{in} - V_{out}$. With the switch off, it sees $-V_{out}$. Volt-second balance gives

$$
(V_{in} - V_{out})DT_s = V_{out}(1-D)T_s \quad\Rightarrow\quad V_{out} = D\,V_{in}
$$

Inductor ripple (continuous conduction mode, CCM):

$$
\Delta I_L = \frac{V_{out}(1-D)}{L f_{sw}}
$$

## Boost converter (step-up)

With the switch on, the inductor sees $V_{in}$. With the switch off, it sees $V_{in} - V_{out}$:

$$
V_{in}DT_s = (V_{out} - V_{in})(1-D)T_s \quad\Rightarrow\quad V_{out} = \frac{V_{in}}{1-D}
$$

Inductor ripple:

$$
\Delta I_L = \frac{V_{in} D}{L f_{sw}}
$$

Average input current equals the inductor average current, and the output current is the diode current averaged over the off interval. For an ideal converter, $I_{in} = I_{out}/(1-D)$.

## Buck-boost converter (inverting)

**Worked example 560.** With $V_{in} = 12\ \text{V}$ and $D = 0.3$, $V_{out} = -12\cdot0.3/0.7 = -5.1\ \text{V}$. The output is inverted, and its magnitude can be above or below the input depending on the duty cycle.

The output polarity reverses:

$$
V_{out} = -\frac{D}{1-D}V_{in}
$$

The output can be higher or lower than the input, depending on $D$. The switch and diode stresses are both high, which limits the buck-boost to low-power or specialized uses.

## Duty-cycle relationship, inductor-current ripple, and output-voltage ripple

**Worked example 594.** The ideal duty cycle of a buck from $12\ \text{V}$ to $5\ \text{V}$ is $0.417$. With the inductor ripple of $1.24\ \text{A}$ from the earlier example and $10\ \text{m}\Omega$ of ESR, the ESR contributes $12.4\ \text{mV}$ of output ripple, which adds to the capacitive ripple from the same current.

The duty-cycle relationship is the volt-second result above, $D = V_{out}/V_{in}$ for an ideal buck. The inductor-current ripple is $\Delta I_L$ from the previous section. The output-voltage ripple is the inductor ripple flowing into the output capacitance and its ESR, as in worked example 150.

## Conduction modes

In CCM, the inductor current never reaches zero. In discontinuous conduction mode (DCM), it does. The boundary is the critical inductance, where the ripple equals twice the average current, $\Delta I_L = 2I_{out}$ for a buck.

For a buck:

$$
L_{crit} = \frac{(1-D)R_{load}}{2f_{sw}}, \qquad R_{load} = \frac{V_{out}}{I_{out}}
$$

Below $L_{crit}$ the converter enters DCM. Its conversion ratio then depends on load, so the ideal $V_{out} = DV_{in}$ no longer holds.

## Worked example 150: buck design check

A buck takes $V_{in} = 12\ \text{V}$ to $V_{out} = 5\ \text{V}$ at $I_{out} = 2\ \text{A}$, with $f_{sw} = 500\ \text{kHz}$ and $L = 4.7\ \mu\text{H}$.

1. Duty cycle: $D = 5/12 = 0.4167$.
2. Ripple: $\Delta I_L = 5(1-0.4167)/(4.7\times10^{-6}\cdot5\times10^{5}) = 2.917/2.35 \approx 1.24\ \text{A}$.
3. Peak inductor current: $I_{pk} = 2 + 1.24/2 = 2.62\ \text{A}$.
4. Mode check: $\Delta I_L/2 = 0.62\ \text{A} < 2\ \text{A}$, so the converter is in CCM.
5. Output ripple with $C = 22\ \mu\text{F}$ and $ESR = 10\ \text{m}\Omega$: the capacitive part is $\Delta I_L/(8 f_{sw} C) = 1.24/(8\cdot5\times10^5\cdot22\times10^{-6}) \approx 14\ \text{mV}$, and the ESR part is $1.24\cdot0.010 \approx 12\ \text{mV}$. The sum is about $26\ \text{mV}$ peak-to-peak. The real ripple is smaller than this sum because the two terms are out of phase.

## Worked example 151: boost and buck-boost

A boost takes $5\ \text{V}$ to $12\ \text{V}$. Its duty cycle is $D = 1 - 5/12 = 0.583$. For $I_{out} = 1\ \text{A}$, the ideal input current is $I_{in} = 1/(1-0.583) = 2.4\ \text{A}$.

A buck-boost with $V_{in} = 12\ \text{V}$ and $D = 0.6$ gives $V_{out} = -12\cdot0.6/0.4 = -18\ \text{V}$.

## Practice problems

**Problem 1.** For the buck in worked example 150, find the duty cycle needed to hold $V_{out} = 5\ \text{V}$ if the input falls to $10\ \text{V}$. Then find the inductor ripple at that input.

??? success "Solution"
    $D = 5/10 = 0.5$.

    Ripple: $\Delta I_L = 5(1-0.5)/(4.7\times10^{-6}\cdot5\times10^5) = 2.5/2.35 \approx 1.06\ \text{A}$.

    The ripple falls with the input because the inductor sees a smaller voltage, even though the duty cycle rises.

**Problem 2.** A boost converter has $V_{in} = 5\ \text{V}$, $V_{out} = 12\ \text{V}$, $L = 10\ \mu\text{H}$, and $f_{sw} = 100\ \text{kHz}$. Find the inductor ripple at full duty cycle and at the duty cycle that gives $V_{out} = 12\ \text{V}$.

??? success "Solution"
    Duty cycle: $D = 0.583$.

    Ripple: $\Delta I_L = V_{in}D/(L f_{sw}) = 5\cdot0.583/(10\times10^{-6}\cdot10^5) = 2.92/1 \approx 2.9\ \text{A}$.

    A $2.9\ \text{A}$ ripple is large for a $1\ \text{A}$ output. At $2.4\ \text{A}$ average input current, the inductor current reaches $2.4 + 1.46 \approx 3.9\ \text{A}$ peak. This shows the boost inductor must be sized for the peak current, not the average.

**Problem 3.** A buck converter has $V_{in} = 24\ \text{V}$, $V_{out} = 3.3\ \text{V}$, and $I_{out} = 3\ \text{A}$. Find the critical inductance at $f_{sw} = 300\ \text{kHz}$.

??? success "Solution"
    $D = 3.3/24 = 0.1375$.

    $R_{load} = 3.3/3 = 1.1\ \Omega$.

    $L_{crit} = (1-0.1375)\cdot1.1/(2\cdot3\times10^5) = 0.9488/(6\times10^5) \approx 1.58\ \mu\text{H}$.

    Any inductor above $1.58\ \mu\text{H}$ keeps the converter in CCM at full load. A lighter load than $3\ \text{A}$ moves it toward DCM.

**Problem 4.** A buck-boost converter must produce $-9\ \text{V}$ from a $12\ \text{V}$ input. Find $D$. Then find the switch voltage stress, assuming the switch sees $V_{in} + |V_{out}|$ when off.

??? success "Solution"
    From $V_{out} = -D V_{in}/(1-D) = -9$: $12D = 9(1-D)$, so $21D = 9$ and $D = 0.4286$.

    Switch voltage stress: $12 + 9 = 21\ \text{V}$. The inductor and diode see the same sum. A converter rated for $21\ \text{V}$ needs margin for transients, so a $30\ \text{V}$ device is a more realistic choice.

## Checkpoint

Derive the buck and boost conversion ratios from volt-second balance without notes. State the CCM/DCM boundary condition for a buck and compute $L_{crit}$ for a given load.
