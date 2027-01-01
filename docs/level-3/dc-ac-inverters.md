# DC-AC inverters

An inverter converts DC into AC at a chosen voltage and frequency. Inverters drive motors, feed the grid from solar or batteries, and supply standalone loads. This page covers the voltage-source topologies, multilevel variants, how modulation sets the output voltage, and the filters that make the output usable.

## Single-phase half-bridge and full-bridge

A half-bridge uses two switches and two series capacitors. The output swings between $\pm V_{dc}/2$. A full bridge uses four switches and swings between $\pm V_{dc}$, which doubles the output for the same bus voltage.

With sinusoidal PWM (SPWM) and modulation index $m = V_{ref}/V_{tri}$ (with $m \le 1$), the full-bridge fundamental output amplitude is

$$
\hat V_{out,1} = m\,V_{dc}
$$

The half-bridge fundamental amplitude is $m V_{dc}/2$.

## Three-phase two-level voltage-source inverter

The three-phase two-level inverter uses six switches, one leg per phase. Each leg connects the phase to $+V_{dc}/2$ or $-V_{dc}/2$ relative to the DC midpoint.

The maximum output depends on the modulation:

| Modulation | Max phase peak (fundamental) | Max line-to-line RMS |
|---|---|---|
| Sinusoidal PWM, $m = 1$ | $V_{dc}/2$ | $\approx 0.612\,V_{dc}$ |
| Space-vector PWM | $V_{dc}/\sqrt{3}$ | $V_{dc}/\sqrt{2} \approx 0.707\,V_{dc}$ |

Space-vector PWM (SVPWM) uses the zero-vector time more effectively, so it gives about 15% more output voltage than SPWM for the same bus.

**Worked example 152.** A 600 V DC bus feeds a three-phase inverter:

- SPWM: $0.612 \cdot 600 = 367\ \text{V}$ line-to-line RMS at full modulation.
- SVPWM: $0.707 \cdot 600 = 424\ \text{V}$ line-to-line RMS.

A 400 V line-to-line grid needs a bus above the level the modulation can reach. With SVPWM, $424$ V is available at 600 V DC, which is enough for a 400 V grid.

## Multilevel inverters

A multilevel inverter builds its output from several voltage levels, which reduces the voltage each switch blocks and the filter size needed.

- **Three-level neutral-point-clamped (NPC):** each phase has four switches and two clamping diodes. Output levels are $+V_{dc}/2$, $0$, and $-V_{dc}/2$. Each switch blocks $V_{dc}/2$.
- **T-type:** a three-level topology that replaces one diode arrangement with bidirectional switches. It has lower conduction loss than NPC at some operating points, but needs careful switch selection.
- **Flying-capacitor:** capacitors in each phase set the intermediate levels. It gives good harmonic performance but requires capacitor voltage balancing.
- **Cascaded H-bridge:** series H-bridges, each on its own DC source. It suits photovoltaic and battery arrays with one source per module.
- **Modular multilevel converter (MMC):** series submodules per arm. It is used in high-voltage DC transmission and large grid converters. Covered in [Level 8](../level-8/advanced-technologies.md).

A three-level NPC output has $N = 3$ levels and a voltage step of $V_{dc}/2$, so its output filter can be much smaller than a two-level filter for the same switching frequency.

## Voltage-source and current-source inverters

**Worked example 153.** A $1\ \text{mF}$ DC-link capacitor at $400\ \text{V}$ stores $\tfrac{1}{2}\cdot10^{-3}\cdot400^2 = 80\ \text{J}$. A $10\ \text{mH}$ inductor at $20\ \text{A}$ stores $\tfrac{1}{2}\cdot0.01\cdot400 = 2\ \text{J}$. The capacitor is the large energy reserve that keeps a voltage source stiff, and the inductor is the corresponding reserve in a current source.

A voltage-source inverter (VSI) has a stiff DC link, usually a large capacitor, and behaves as a voltage source to the load. A current-source inverter (CSI) has a stiff DC link inductor and behaves as a current source. VSIs dominate modern power electronics because capacitors are smaller and cheaper than large DC-link inductors, and because they support higher-frequency PWM.

## Grid-following and grid-forming inverters

**Worked example 154.** A grid-forming inverter acts as a voltage source $E = 1.0\ \text{pu}$ behind a reactance $X = 0.15\ \text{pu}$. Delivering $1.0\ \text{pu}$ of current in phase with its voltage, its terminal voltage is $V = E - jXI = 1 - j0.15$, so $|V| = 1.011\ \text{pu}$. A grid-following inverter instead locks to the grid voltage and injects current, and it has no internal voltage to hold.

- **Grid-following:** the inverter measures the grid voltage angle with a phase-locked loop and injects a controlled current. It needs a stable grid to synchronize to.
- **Grid-forming:** the inverter sets its own voltage and frequency, as a voltage source behind an impedance. It can supply a weak or islanded grid without a synchronizing reference.

## Standalone inverters

**Worked example 155.** A standalone inverter with an output impedance of $0.5\ \Omega$ sees a $10\ \text{A}$ load step. Its output drops by $0.5\cdot10 = 5\ \text{V}$ before the control restores it. On a $230\ \text{V}$ output, the control must recover that $5\ \text{V}$ quickly to keep the voltage within its band.

A standalone inverter regulates its own output voltage and frequency into a local load. It needs voltage control with a fast response to load steps, because the load is not stiff.

## Bidirectional inverters

**Worked example 156.** Charging a battery from a $230\ \text{V}$ single-phase supply at $3\ \text{kW}$ draws $3000/230 = 13\ \text{A}$ from the grid at unity power factor. Discharging back at the same power draws the same current in the other direction, so the current rating applies to both modes.

A bidirectional inverter also rectifies, so it can charge a battery from AC or send battery power to the grid. Its control must switch smoothly between the two modes.

## LC filter and LCL filter

A switched output has high-frequency content that the filter must remove. An LC filter has a resonance at

$$
f_{res} = \frac{1}{2\pi\sqrt{LC}}
$$

Place it well above the fundamental and well below the switching frequency. An LCL filter (an inductor on each side of a capacitor) attenuates switching harmonics more strongly for the same total inductance, and it is the usual choice for grid-connected inverters.

For an LCL filter, the resonant frequency is

$$
f_{res} = \frac{1}{2\pi}\sqrt{\frac{L_1 + L_2}{L_1 L_2 C}}
$$

**Worked example 157.** For $L_1 = 1\ \text{mH}$, $L_2 = 0.5\ \text{mH}$, and $C = 10\ \mu\text{F}$:

$$
f_{res} = \frac{1}{2\pi}\sqrt{\frac{1.5\times10^{-3}}{5\times10^{-7}\cdot10^{-5}}} = \frac{1}{2\pi}\sqrt{3\times10^{8}} \approx 2.76\ \text{kHz}
$$

For a 50 Hz grid and a 10 kHz switching frequency, this resonance sits between the grid frequency and the switching frequency, which is the usual placement for an LCL filter. Check the damping, because the resonance itself must not be excited by grid or control dynamics.

## Harmonic filtering and multilevel modulation

**Worked example 158.** A two-level inverter switches between $\pm V_{dc}/2$, a step of $V_{dc}$. A three-level inverter on the same bus steps between $V_{dc}/2$, $0$, and $-V_{dc}/2$, so each step is $V_{dc}/2$. Halving the step halves the voltage change at each transition, and the filter must remove roughly half the harmonic amplitude.

Multilevel inverters reduce the harmonic content of the output for a given switching frequency, because each added level shrinks the voltage step between transitions. Multilevel modulation uses level-shifted carriers or space-vector methods to place the switching states, as detailed in [Modulation techniques](../level-4/modulation-techniques.md). Any remaining harmonics go to the LCL filter described above.

## Practice problems

**Problem 1.** A full-bridge inverter runs from a $400\ \text{V}$ DC bus with SPWM at $m = 0.8$. Find the fundamental output amplitude.

??? success "Solution"
    $\hat V_{out,1} = 0.8\cdot400 = 320\ \text{V}$ peak, or $226\ \text{V}$ RMS.

**Problem 2.** A three-phase inverter uses SVPWM from a $560\ \text{V}$ bus. Find the maximum line-to-line RMS output.

??? success "Solution"
    $560/\sqrt{2} = 396\ \text{V}$ line-to-line RMS.

**Problem 3.** A three-level NPC runs from a $800\ \text{V}$ bus. What is the voltage each switch blocks, and the output levels?

??? success "Solution"
    Each switch blocks $V_{dc}/2 = 400\ \text{V}$. The phase output takes values $+400\ \text{V}$, $0$, and $-400\ \text{V}$ relative to the midpoint.

**Problem 4.** An LCL filter has $L_1 = 2\ \text{mH}$, $L_2 = 1\ \text{mH}$, and $C = 5\ \mu\text{F}$. Find its resonance.

??? success "Solution"
    $(L_1 + L_2)/(L_1L_2C) = 3\times10^{-3}/(2\times10^{-3}\cdot10^{-3}\cdot5\times10^{-6}) = 3\times10^{-3}/(10^{-11}) = 3\times10^{8}$.

    $f_{res} = \sqrt{3\times10^8}/(2\pi) = 17\,321/6.283 \approx 2.76\ \text{kHz}$.

    The same ratio $(L_1+L_2)/(L_1L_2C)$ equals $3\times10^8$ in worked example 157, so both filters resonate at the same frequency, even though their component values differ.

## Checkpoint

Compute the fundamental output of an inverter from its bus voltage and modulation method. Choose between SPWM and SVPWM for a given grid voltage, and size an LCL filter resonance between the grid frequency and the switching frequency.
