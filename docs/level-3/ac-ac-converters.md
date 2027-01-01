# AC-AC converters

AC-AC converters change AC voltage, frequency, or both without a DC link in the classic forms, or through a DC link in modern solid-state transformers. This page covers phase-controlled voltage regulators, cycloconverters, matrix converters, and the solid-state transformer.

## AC voltage controllers

An AC voltage controller uses two anti-parallel thyristors (or a TRIAC) in series with a load. Each device turns on at a firing angle $\alpha$ within each half cycle. The output is the input waveform with the leading part of each half cycle cut away.

For a resistive load with input $V_{in,rms}$, the output RMS voltage is

$$
V_{out,rms} = V_{in,rms}\sqrt{\frac{1}{\pi}\left[(\pi - \alpha) + \frac{\sin 2\alpha}{2}\right]} \quad\text{for}\ \alpha \in [0, \pi]
$$

At $\alpha = 0$ the output equals the input. At $\alpha = \pi$ the output is zero.

**Worked example 127.** For $V_{in,rms} = 230\ \text{V}$ and $\alpha = \pi/2$ (90°):

$$
V_{out,rms} = 230\sqrt{\frac{1}{\pi}\left[\frac{\pi}{2} + 0\right]} = 230\sqrt{0.5} = 163\ \text{V}
$$

The controller delivers about 71% of the full-voltage RMS at a 90° firing angle. Phase control produces harmonics and a lagging power factor, so it is used for light dimming, soft starting, and simple heaters rather than precision supplies.

## Cycloconverters

**Worked example 128.** From a $50\ \text{Hz}$ input, an output of $15\ \text{Hz}$ spans $50/15 = 3.3$ input cycles per output cycle. Each output cycle is therefore assembled from about three input cycles, which is why the output frequency must stay well below the input.

A cycloconverter synthesizes a low-frequency AC output directly from the input by selecting sections of the input waveform. Its output frequency must be well below the input frequency, typically no more than about one third to one half of it, because each output cycle needs several input cycles to shape.

It suits large, low-speed drives such as mill motors and ship propulsion, where it needs no DC link and can run at high power.

## Matrix converters

A matrix converter connects each of three input phases to each of three output phases through a bidirectional switch. It needs nine bidirectional switches and no energy storage element.

Its maximum voltage transfer ratio with space-vector modulation is $0.866$ of the input, the same as SPWM on a two-level inverter. Its advantages are sinusoidal input current with controllable power factor, bidirectional power flow, and no bulky DC link. Its drawbacks are the commutation problem (the switches must never short the input phases or open an inductive output path) and the complexity of the protection.

- **Direct matrix converter:** the nine switches connect the input to the output directly.
- **Indirect matrix converter:** uses a virtual DC link with a rectifier stage and an inverter stage. It is easier to commutate safely and is common in practice.

## Solid-state transformers

**Worked example 129.** For the same flux swing, a transformer's core area scales roughly as $1/f$. Replacing a $50\ \text{Hz}$ core with a $10\ \text{kHz}$ link gives a core area about $50/10\,000 = 1/200$ as large, before the converter's own volume is added.

A solid-state transformer (SST) replaces a 50 or 60 Hz iron-core transformer with a power-electronic converter running at high frequency. The typical structure is:

1. An AC-DC stage at the medium-voltage input.
2. A high-frequency isolated DC-DC stage (for example, a dual active bridge) with a transformer.
3. A DC-AC stage at the low-voltage output, or a DC output for data centers.

The SST reduces the size and weight of the transformer, adds voltage regulation and fault isolation, and allows bidirectional power flow. Its cost and reliability at medium voltage are the main open questions.

## Solid-state AC switches

**Worked example 130.** A solid-state AC switch carries $10\ \text{A}$ RMS through two anti-series MOSFETs, each with $R_{DS(on)} = 20\ \text{m}\Omega$. The conduction loss is $2\cdot10^2\cdot0.020 = 4\ \text{W}$, because current passes through two devices in every half cycle.

A solid-state AC switch is a pair of anti-series power devices, such as two MOSFETs or IGBTs with common source, that blocks or conducts in both directions. It replaces an electromechanical relay in applications that need fast, silent switching. The controlled AC voltage and matrix converter both build on this switch as their basic element.

## Practice problems

**Problem 1.** A TRIAC controls a $230\ \text{V}$ RMS resistive load at a firing angle of $120^\circ$. Find the output RMS voltage.

??? success "Solution"
    $\alpha = 2\pi/3 = 2.094$ rad. $(\pi - \alpha) = 1.047$. $\sin 2\alpha/2 = \sin(4.189)/2 = (-0.866)/2 = -0.433$.

    Bracket: $1.047 - 0.433 = 0.614$. Divide by $\pi$: $0.1955$. Square root: $0.442$.

    $V_{out,rms} = 230\cdot0.442 = 102\ \text{V}$.

**Problem 2.** A cycloconverter runs from $50\ \text{Hz}$ input. What is the highest output frequency the design can reasonably target?

??? success "Solution"
    Roughly one third to one half of the input, so about $17$ to $25\ \text{Hz}$.

**Problem 3.** A matrix converter runs from a $400\ \text{V}$ line-to-line input with SVPWM. Find the maximum output line-to-line voltage.

??? success "Solution"
    $0.866\cdot400 = 346\ \text{V}$ line-to-line.

**Problem 4.** Explain why a direct matrix converter needs commutation care but an indirect matrix converter with a virtual DC link is easier to protect.

??? success "Solution"
    In a direct matrix converter, current in an inductive output load must transfer from one input-phase switch to another with no energy storage to absorb it. A wrong sequence short-circuits two input phases or opens the load current path, either of which can destroy the device. Safe commutation needs a switching sequence that depends on the measured direction of the output current.

    The indirect form places a DC link between the rectifier and the inverter. The DC link stores energy and gives the inverter freewheeling paths, so the commutation problem moves into a conventional, well-understood inverter stage.

## Checkpoint

Compute the RMS output of a phase-controlled AC regulator at a given firing angle. Explain why a cycloconverter's output frequency is limited and why the matrix converter needs no DC link.
