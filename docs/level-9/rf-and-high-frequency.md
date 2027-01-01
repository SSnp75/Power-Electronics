# RF and high-frequency power

Power electronics at radio frequencies uses resonant networks, impedance matching, and switching amplifiers whose devices turn on and off with near-zero voltage or current. This page covers the amplifier classes used for RF power, matching networks, RF power measurement, and the magnetic and converter design at MHz frequencies.

## Switching amplifier classes

An RF power amplifier is classified by how its device conducts:

- **Class D:** two switches alternately drive a resonant load at the carrier frequency. Its efficiency is high because the switches see either zero voltage or zero current at the transitions, but the output must be filtered to remove harmonics.
- **Class E:** a single switch with a shunt capacitance and a series network. At the optimum design, the switch turns on at zero voltage, and its efficiency can reach $100\%$ in the ideal case.
- **Class F:** a tuned output network that shapes the drain voltage so that it is square-like, with odd harmonics shorted or opened. It gives high efficiency at high output power.

These classes are ideal limits. Real devices add capacitance, inductance, and loss that reduce the efficiency.

## Resonant RF converters

**Worked example 567.** A tank with $L = 1\ \mu\text{H}$ and $C = 100\ \text{pF}$ resonates at $1/(2\pi\sqrt{10^{-16}}) = 15.9\ \text{MHz}$. The drive frequency must track that resonance, because off resonance the tank's impedance and the switching losses both change.

A resonant converter operates near the resonance of its tank. Its switching is soft, which cuts loss at high frequency. The resonant frequency is $f = 1/(2\pi\sqrt{LC})$, as in [Isolated DC-DC converters](../level-3/isolated-dc-dc.md).

## High-frequency impedance matching

Matching a source to a load transfers the maximum power. An L-network matches a low load resistance to a higher source resistance, or the reverse. For an L-network that steps a resistance $R_{high}$ down to $R_{low}$:

$$
Q = \sqrt{\frac{R_{high}}{R_{low}} - 1}
$$

**Worked example 457.** To match $50\ \Omega$ down to $5\ \Omega$, the network's $Q$ is $\sqrt{50/5 - 1} = \sqrt{9} = 3$. The series and shunt reactances follow from $Q$ and the two resistances.

## RF power measurement

**Worked example 556.** A reading of $30\ \text{dBm}$ corresponds to $1\ \text{W}$, and a $3\ \text{dB}$ increase doubles the power to $2\ \text{W}$. Logarithmic readings make gains and losses in decibels simply add, so a chain of components is checked by summing its dB values.

RF power is often given in dBm, which is the power relative to $1\ \text{mW}$:

$$
P_{dBm} = 10\log_{10}\frac{P}{1\ \text{mW}}
$$

**Worked example 458.** A $1\ \text{W}$ output is $10\log_{10}(1000) = 30\ \text{dBm}$. A $100\ \text{mW}$ output is $20\ \text{dBm}$.

Measure the power at the load, with a matched power sensor, because the power at a mismatched point includes reflections.

## High-frequency magnetic components

At MHz frequencies, magnetic cores must have low loss at high frequency. Use ferrites designed for that range, air-core inductors, or planar windings. The skin depth is small, so use Litz wire or a thin foil.

**Worked example 459.** At $1\ \text{MHz}$, the skin depth of copper is $\delta = \sqrt{1.72\times10^{-8}/(\pi\cdot10^{6}\cdot4\pi\times10^{-7})} = 66\ \mu\text{m}$. A strand diameter of about $130\ \mu\text{m}$ or less is a practical limit for a single-strand winding at this frequency.

## Very-high-frequency DC-DC converters

**Worked example 460.** Inductance for a given ripple scales as $1/f$. Moving from $1\ \text{MHz}$ to $10\ \text{MHz}$ cuts the required inductance by a factor of ten. The loop inductance of the layout must fall by the same kind of factor to keep the overshoot the same.

At tens of MHz, the converter's inductor and capacitor become small, but the switching loss and the layout parasitics dominate. Wide-bandgap devices and integrated magnetics make these converters practical. The loop inductance must be a fraction of a nanohenry.

## MHz switching converters

**Worked example 557.** Inductance for a given ripple scales as $1/f$. At $5\ \text{MHz} = 10\times500\ \text{kHz}$, a $1\ \mu\text{H}$ inductor becomes $0.1\ \mu\text{H}$. The loop inductance of the layout must shrink in the same proportion, or the overshoot at the higher edge rate rises.

At MHz switching, the inductor size scales as $1/f$. Moving from $500\ \text{kHz}$ to $1\ \text{MHz}$ halves the required inductance, which is the reason for the trend in [Advanced technologies](../level-8/advanced-technologies.md).

## RF plasma power supplies

**Worked example 461.** A plasma supply delivers $1\ \text{kW}$ forward, and $10\%$ of it is reflected from the load. The $100\ \text{W}$ that returns must be absorbed by the matching network or a dummy load, or the amplifier's output stage sees it as excess stress.

A plasma supply drives a load whose impedance changes with the plasma state. It needs an impedance-matching network that tracks the load and a fast-acting protection for arcs. Its output frequency is set by the process, often in the MHz range.

## Inductive and capacitive power transfer

**Worked example 534.** A coupling capacitance of $100\ \text{pF}$ at $5\ \text{MHz}$ has reactance $X_C = 1/(2\pi\cdot5\times10^{6}\cdot10^{-10}) = 318\ \Omega$. A link with that reactance needs a matching inductor, or a series resonance, to deliver useful power across the gap at that frequency.

Inductive power transfer couples energy through a magnetic field between two resonant coils, as described in [Advanced technologies](../level-8/advanced-technologies.md). Capacitive power transfer couples energy through an electric field between two plates, with the coupling capacitance $C_c = \varepsilon_0\varepsilon_r A/d$ forming a resonant pair with a series inductor.

**Worked example 462.** A coupling capacitance of $100\ \text{pF}$ with a $10\ \mu\text{H}$ inductor resonates at $f = 1/(2\pi\sqrt{10^{-5}\cdot10^{-10}}) = 5.0\ \text{MHz}$.

## Resonant coupling optimization

**Worked example 463.** With coupling $k = 0.2$ and quality factors $Q_1 = Q_2 = 500$, $x = k^2Q_1Q_2 = 0.04\cdot250\,000 = 10\,000$. The maximum efficiency is $\eta = x/(1+\sqrt{1+x})^2 = 10\,000/101.0^2 = 0.98$. Raising $Q$ helps only while the coupling is strong enough to use it.

Maximum efficiency of a resonant link depends on the coupling coefficient and the quality factors of its two resonators, as derived in [Advanced technologies](../level-8/advanced-technologies.md). Raising the quality factor helps only if the coupling is strong enough to use it.

## RF power conversion

The power delivered by a sinusoid of peak amplitude $V_p$ into a resistive load $R$ is $P = V_p^2/(2R)$. The conversion efficiency is $\eta = P_{out}/P_{dc}$. **Worked example 488.** A $50\ \text{V}$ DC bus drawing $2\ \text{A}$ supplies $100\ \text{W}$. If $80\ \text{W}$ reaches a $50\ \Omega$ load, $\eta = 80\%$, and the output amplitude is $V_p = \sqrt{2RP} = \sqrt{2\cdot50\cdot80} = 89\ \text{V}$.

RF power conversion uses resonant switching at MHz frequencies to deliver power to a load. The amplifier class sets the trade between efficiency and harmonic content.

## Class D amplifier

**Worked example 604.** The fundamental of the $100\ \text{V}$ square wave from the example above has amplitude $127\ \text{V}$. Into a $50\ \Omega$ load the fundamental delivers $V_p^2/(2R) = 127^2/100 = 161\ \text{W}$. The harmonics in the square wave do not reach the load usefully, so the output network must filter them to keep the amplifier's emissions and efficiency in spec.

A class D amplifier drives a resonant load with a square-wave voltage from switches that are either fully on or fully off.

**Worked example 475.** A full-bridge class D amplifier on a $100\ \text{V}$ bus switches a $\pm100\ \text{V}$ square wave. Its fundamental amplitude is $4\cdot100/\pi = 127\ \text{V}$.

## Class E amplifier

**Worked example 592.** At $13.56\ \text{MHz}$, a common industrial frequency, the period is $1/13.56\times10^{6} = 73.8\ \text{ns}$. A class E switch turns on at zero voltage once per period, so the design timing is set in fractions of that period.

A class E amplifier uses one switch, a shunt capacitance, and a tuned network so that the switch turns on at zero voltage. In the ideal design its efficiency is $100\%$, and real designs lose efficiency to component parasitics.

## Class F amplifier

**Worked example 605.** A square-wave drain voltage of amplitude $V$ has its third harmonic at one third of its fundamental, $4V/(3\pi)$ against $4V/\pi$. Terminating that harmonic as an open circuit removes it from the voltage, which reshapes the waveform and reduces its overlap with the current.

A class F amplifier shapes the drain voltage with harmonic terminations. In the ideal case the even harmonics are shorted and the odd harmonics opened, so the voltage becomes nearly square with little overlap between voltage and current.

## Practice problems

**Problem 1.** Match $75\ \Omega$ to $7.5\ \Omega$ with an L-network. Find $Q$.

??? success "Solution"
    $Q = \sqrt{75/7.5 - 1} = \sqrt{9} = 3$.

**Problem 2.** Convert $250\ \text{mW}$ to dBm.

??? success "Solution"
    $10\log_{10}(250) = 24\ \text{dBm}$.

**Problem 3.** A capacitive link has $C_c = 47\ \text{pF}$ and $L = 20\ \mu\text{H}$. Find its resonant frequency.

??? success "Solution"
    $f = 1/(2\pi\sqrt{20\times10^{-6}\cdot47\times10^{-12}}) = 1/(2\pi\cdot3.07\times10^{-8}) = 5.2\ \text{MHz}$.

## Checkpoint

Design an L-network for a stated match, convert RF power to dBm, and compute the skin depth and the resonant frequency of an RF magnetic or capacitive link.
