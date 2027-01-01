# EMI measurement, filter design, and EMC troubleshooting

[Thermal, EMI, and reliability](thermal-emi-reliability.md) introduces common-mode noise and the filter corner. This page covers how emissions are measured, how to read the results against a limit, how to design and damp a filter, and how to find and fix the source of a failure.

## Conducted and radiated emissions

- **Conducted emissions** travel on the power cable. They are measured from $150\ \text{kHz}$ to $30\ \text{MHz}$ through a line impedance stabilization network (LISN), which presents a defined impedance to the supply line and gives a measurement port.
- **Radiated emissions** travel through the air. They are measured in a shielded or semi-anechoic chamber from $30\ \text{MHz}$ to $1\ \text{GHz}$ and above, with an antenna at a stated distance.

The standard that applies depends on the product and the market. CISPR 32 (or the equivalent EN 55032) covers multimedia equipment, and the automotive standard CISPR 25 covers vehicle components.

## Reading a measurement

EMI levels are expressed in dBµV, with $0\ \text{dB}\mu\text{V} = 1\ \mu\text{V}$ at the input of the receiver:

$$
L_{dB\mu V} = 20\log_{10}\frac{V}{1\ \mu\text{V}}
$$

**Worked example 228.** A $1\ \text{mV}$ emission is $20\log_{10}(1000) = 60\ \text{dB}\mu\text{V}$.

The margin is the limit minus the measured level. A positive margin passes. A good pre-compliance target is at least $6\ \text{dB}$ of margin, so that a change in setup or a production spread does not cause a failure.

### Detectors and resolution bandwidth

A spectrum analyzer has three detectors. The peak detector captures the highest level and is fastest. The quasi-peak detector weights the reading by how often the signal repeats, and it is used for the conducted and radiated limits in the CISPR bands. The average detector is used for some limits. For conducted emissions from $150\ \text{kHz}$ to $30\ \text{MHz}$, the resolution bandwidth is typically $9\ \text{kHz}$.

A peak reading with a wide bandwidth can exceed the quasi-peak limit, so always check the measured value with the detector the standard requires.

## Common-mode and differential-mode noise

**Worked example 229.** An X capacitor of $0.1\ \mu\text{F}$ at $150\ \text{kHz}$ has an impedance of $1/(2\pi\cdot150\times10^{3}\cdot0.1\times10^{-6}) = 10.6\ \Omega$. It shunts differential-mode noise across the line, so its value sets the differential attenuation at that frequency.

Differential-mode noise flows in the supply loop. Common-mode noise flows through the parasitic capacitance to earth, as derived in [Thermal, EMI, and reliability](thermal-emi-reliability.md). Each has its own filter element: a differential-mode inductor or X capacitor for the first, and a common-mode choke with Y capacitors for the second.

## Filter corner and attenuation

**Worked example 552.** A second-order filter with a $50\ \text{kHz}$ corner falls at $40\ \text{dB/decade}$. At $500\ \text{kHz}$, one decade above the corner, the attenuation is about $40\ \text{dB}$. The slope applies only above the corner, so the corner must sit below the lowest frequency that must be attenuated.

A second-order LC low-pass falls at $-40$ dB per decade above its corner:

$$
f_c = \frac{1}{2\pi\sqrt{LC}}
$$

**Worked example 230.** Suppose the filter must give $20\ \text{dB}$ of attenuation at $150\ \text{kHz}$. Since the attenuation is $40\log_{10}(f/f_c)$ beyond the corner, $40\log_{10}(150\ \text{kHz}/f_c) = 20$, so $f_c = 150/10^{0.5} = 47.4\ \text{kHz}$. With $C = 1\ \mu\text{F}$, $L = 1/[(2\pi\cdot47.4\times10^3)^2\cdot10^{-6}] = 11.3\ \mu\text{H}$.

## Filter damping

A filter's LC resonance at $f_c$ can amplify noise at that frequency. Damping reduces the peak. A common method is a resistor in series with a capacitor across the filter's output, or a resistor in parallel with the inductor. The characteristic impedance of the filter is

$$
Z_0 = \sqrt{L/C}
$$

and the damping resistor is usually chosen near $Z_0$.

**Worked example 231.** For $L = 10\ \mu\text{H}$ and $C = 1\ \mu\text{F}$, $Z_0 = \sqrt{10^{-5}/10^{-6}} = 3.16\ \Omega$. A damping branch of about $3\ \Omega$ in series with a capacitor of several times $C$ damps the peak while passing most of the attenuation above the corner.

## Shielding and grounding

**Worked example 232.** At $300\ \text{MHz}$ the wavelength is $c/f = 3\times10^8/3\times10^8 = 1\ \text{m}$. A rule of thumb treats an aperture or seam shorter than about $\lambda/10 = 10\ \text{cm}$ as a small leak. A $5\ \text{cm}$ slot leaks little at this frequency, while a $30\ \text{cm}$ seam is a strong radiator.

A shield reduces radiated emissions by providing a conductive enclosure. Its effectiveness depends on the material, the seams, and the openings. A seam or a cable penetration that is long compared with a tenth of the wavelength leaks noise. Ground connections should be low impedance at the noise frequency, which means short, wide, and bonded to the chassis in one place for the noise return path.

## Near-field probing

**Worked example 233.** Near-field probes give relative readings, not calibrated emissions. A $6\ \text{dB}$ change in the probe reading corresponds to a factor of two in field amplitude, since $20\log_{10}2 = 6\ \text{dB}$. Use the probe to find the hot spot, then confirm the fix with a calibrated measurement.

A near-field probe measures the magnetic or electric field close to a component or trace. It does not give calibrated emissions, but it locates hot spots, such as a switch-node loop or a clock trace. Use it to find the source, then confirm the fix with a calibrated measurement.

## Pre-compliance testing

**Worked example 234.** A measured level of $60\ \text{dB}\mu\text{V}$ against a $66\ \text{dB}\mu\text{V}$ limit gives a margin of $6\ \text{dB}$. If the production spread between units is $\pm3\ \text{dB}$, the worst unit keeps $3\ \text{dB}$ of margin, which is why the pre-compliance target is set at $6\ \text{dB}$.

Pre-compliance testing uses a LISN, a spectrum analyzer, and a receiver or a near-field probe, before the accredited test. Its purpose is to find problems early, when they are cheap to fix. Record the setup, the cable routing, the load, and the operating mode, because emissions depend on all of them.

## EMC troubleshooting

A structured approach works better than trial and error:

1. **Identify the frequency.** Note the frequencies where the margin is negative.
2. **Relate the frequency to the source.** The switching frequency and its harmonics, and the ring frequency of the switch node, are the usual suspects.
3. **Check the mode.** A common-mode failure usually responds to the Y capacitors, the choke, and the chassis connection. A differential-mode failure responds to the X capacitor and the differential inductor.
4. **Change one thing at a time.** Measure after each change.
5. **Confirm the fix with the real setup.** Cable routing and the load change emissions.

**Worked example 235.** A conducted failure sits at $3\ \text{MHz}$, which matches the sixth harmonic of a $500\ \text{kHz}$ switching frequency. Increasing the gate resistor slows the edges and lowers the harmonic. If the failure moves with cable length, it is common mode.

## EMI-aware converter design

**Worked example 236.** A $400\ \text{V}$ edge that takes $5\ \text{ns}$ has $dv/dt = 80\ \text{V/ns}$. Slowing it to $10\ \text{ns}$ gives $40\ \text{V/ns}$. With $C_{par} = 10\ \text{pF}$, the common-mode current $C_{par}\,dv/dt$ falls from $0.8\ \text{A}$ to $0.4\ \text{A}$. Slowing the edge is a cheap way to lower that current, at the cost of switching loss.

Design for EMI from the start:

- Keep the switching loop small, as in [PCB design](pcb-design.md).
- Slow the edges that do not need to be fast, through the gate resistor or soft turn-off.
- Choose a spread-spectrum or a constant frequency to suit the filter, as in [Modulation techniques](../level-4/modulation-techniques.md).
- Place the filter at the input connector, with a short, clean ground connection.
- Keep the input filter away from the switch node.

## Noise sources: switching-node coupling, dv/dt, and di/dt

Each fast edge in a converter is a noise source, and each has a path to the measurement port.

- **dv/dt-induced noise:** the switch-node voltage edge drives a current $C_{par}\,dv/dt$ through parasitic capacitance into the chassis. This is a common-mode source. Slowing the edge or reducing $C_{par}$ cuts it, as in worked example 280 of [Thermal, EMI, and reliability](thermal-emi-reliability.md).
- **di/dt-induced noise:** the switching current edge induces a voltage across the loop inductance, $L\,di/dt$. This is a differential-mode source, and it couples into the input as conducted noise.
- **Switching-node coupling:** the switch node couples to nearby traces and to the heat sink through capacitance, which creates a separate common-mode path.
- **Common-mode current path:** the return goes through the earth connection or the chassis capacitance back to the source. Breaking or controlling that path is usually the most effective fix.

## Practice problems

**Problem 1.** A conducted emission measures $2\ \text{mV}$ at $1\ \text{MHz}$. Express it in dBµV. If the limit is $66\ \text{dB}\mu\text{V}$, find the margin.

??? success "Solution"
    $20\log_{10}(2000) = 66.0\ \text{dB}\mu\text{V}$. Margin: $66 - 66 = 0\ \text{dB}$. The design is exactly at the limit, which fails the pre-compliance target of $6\ \text{dB}$.

**Problem 2.** A filter needs $30\ \text{dB}$ of attenuation at $300\ \text{kHz}$. Find the corner frequency, using the $40\ \text{dB}$ per decade slope.

??? success "Solution"
    $40\log_{10}(300/f_c) = 30$, so $\log_{10}(300/f_c) = 0.75$ and $300/f_c = 5.62$, giving $f_c = 53.4\ \text{kHz}$.

**Problem 3.** A filter has $L = 4.7\ \mu\text{H}$ and $C = 2.2\ \mu\text{F}$. Find the corner frequency and the characteristic impedance.

??? success "Solution"
    $f_c = 1/(2\pi\sqrt{4.7\times10^{-6}\cdot2.2\times10^{-6}}) = 1/(2\pi\cdot3.22\times10^{-6}) = 49.5\ \text{kHz}$.

    $Z_0 = \sqrt{4.7\times10^{-6}/2.2\times10^{-6}} = 1.46\ \Omega$.

**Problem 4.** A switching frequency of $250\ \text{kHz}$ produces a failure at $1.5\ \text{MHz}$. Which harmonic is it, and what does that suggest?

??? success "Solution"
    $1.5/0.25 = 6$, so it is the sixth harmonic. Slowing the edges or changing the frequency by a few percent shifts the harmonic and may clear the limit. Check the mode with a common-mode probe or by changing the cable.

## Checkpoint

Convert a measurement to dBµV and compute its margin against a limit. Design a filter corner for a stated attenuation at a stated frequency, and damp it with a resistor near its characteristic impedance.
