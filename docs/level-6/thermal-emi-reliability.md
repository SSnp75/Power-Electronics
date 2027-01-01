# Thermal, EMI, and reliability

## Thermal resistance chains

Heat flows from the junction through the case, the interface, and the heat sink to the ambient air. Each step adds a thermal resistance, and the resistances in series add:

$$
R_{\theta JA} = R_{\theta JC} + R_{\theta CS} + R_{\theta SA}
$$

$$
T_j = T_a + P_{loss} R_{\theta JA}
$$

Use the worst-case ambient temperature and the worst-case loss when you check this. The margin that remains is the design margin, and it should cover tolerances in the loss estimate and in the thermal resistances.

Thermal impedance $Z_{\theta JC}(t)$ describes the response to short pulses. A short pulse that produces a high peak junction temperature can matter even when the average loss is low. Use the transient thermal impedance curve from the datasheet for pulsed operation.

## Worked example 11: thermal chain

A MOSFET dissipates $2\ \text{W}$. The junction-to-case resistance is $1.5\ \text{°C/W}$, the case-to-sink resistance is $0.5\ \text{°C/W}$, and the sink-to-ambient resistance is $10\ \text{°C/W}$. The ambient is $40\ \text{°C}$.

$$
R_{\theta JA} = 1.5 + 0.5 + 10 = 12\ \text{°C/W}, \qquad T_j = 40 + 2\cdot12 = 64\ \text{°C}
$$

## Common-mode and differential-mode noise

Differential-mode noise flows in the loop formed by the two supply conductors. Common-mode noise flows through the parasitic capacitance from the switching node to ground, and returns through the ground and the chassis.

A switching node with a rapidly changing voltage drives a current through its parasitic capacitance to ground:

$$
i_{cm} = C_{par}\frac{dv}{dt}
$$

Two common causes are a heatsink-to-switch-node capacitance and a transformer winding-to-shield capacitance. Reducing $dv/dt$ or $C_{par}$ reduces the common-mode current.

## Worked example 12: common-mode current

A switch node with $C_{par} = 10\ \text{pF}$ to chassis switches at $dv/dt = 10\ \text{V/ns} = 10^{10}\ \text{V/s}$:

$$
i_{cm} = 10\times10^{-12}\cdot10^{10} = 0.1\ \text{A}
$$

A $100\ \text{mA}$ common-mode current is large enough to fail a conducted emissions limit. A common-mode choke or a shield reduces it.

## Filter corner

A simple LC low-pass filter has a corner frequency

$$
f_c = \frac{1}{2\pi\sqrt{LC}}
$$

Above the corner, the attenuation rises at $-40\ \text{dB/decade}$. With $L = 10\ \mu\text{H}$ and $C = 1\ \mu\text{F}$:

$$
f_c = \frac{1}{2\pi\sqrt{10^{-5}\cdot10^{-6}}} \approx 50\ \text{kHz}
$$

Place the corner well below the lowest frequency that must be attenuated, and damp the filter so that its resonance does not amplify noise.

## Reliability

### Arrhenius acceleration

For a thermally activated failure mechanism with activation energy $E_a$, the acceleration factor between a use temperature $T_{use}$ and a stress temperature $T_{stress}$ (both in kelvin) is

$$
AF = \exp\left[\frac{E_a}{k}\left(\frac{1}{T_{use}} - \frac{1}{T_{stress}}\right)\right], \qquad k = 8.617\times10^{-5}\ \text{eV/K}
$$

Activation energies depend on the mechanism. Electrolytic capacitor wear-out is often modeled with a rule of thumb: life roughly halves for each 10 °C above the rated temperature. Check the manufacturer's life-temperature data.

### Worked example 13: acceleration factor

Take $E_a = 0.7\ \text{eV}$, $T_{use} = 40\ \text{°C} = 313.15\ \text{K}$, and $T_{stress} = 85\ \text{°C} = 358.15\ \text{K}$.

$$
\frac{E_a}{k} = \frac{0.7}{8.617\times10^{-5}} = 8123\ \text{K}
$$

$$
AF = \exp\left[8123\left(\frac{1}{313.15} - \frac{1}{358.15}\right)\right] = \exp(8123\cdot4.01\times10^{-4}) \approx e^{3.25} \approx 26
$$

A test at $85\ \text{°C}$ that runs for 1000 hours represents about 26 000 hours at $40\ \text{°C}$, under this mechanism and activation energy.

### Series reliability

Failure rates add for components in series. A failure rate in FIT (failures per $10^9$ device-hours) gives the MTBF as $10^9/\lambda_{FIT}$ hours.

## Practice problems

**Problem 1.** A converter's hot-spot device dissipates $3\ \text{W}$ with $R_{\theta JA} = 25\ \text{°C/W}$. The ambient is $60\ \text{°C}$, and the maximum junction temperature is $125\ \text{°C}$. Does the design pass? If not, what is the largest allowed $R_{\theta JA}$?

??? success "Solution"
    $T_j = 60 + 3\cdot25 = 135\ \text{°C}$. This exceeds $125\ \text{°C}$, so the design fails.

    Largest allowed: $R_{\theta JA} \le (125 - 60)/3 = 21.7\ \text{°C/W}$. A heatsink or a lower loss is needed.

**Problem 2.** A switch node has $C_{par} = 5\ \text{pF}$ to the heatsink and switches at $5\ \text{kV}/\mu\text{s}$. Find the common-mode current.

??? success "Solution"
    $dv/dt = 5\times10^{3}/10^{-6} = 5\times10^{9}\ \text{V/s}$.

    $i_{cm} = 5\times10^{-12}\cdot5\times10^{9} = 0.025\ \text{A} = 25\ \text{mA}$.

    Halving $C_{par}$ or $dv/dt$ halves this current. Reducing the heatsink-to-switch-node capacitance is usually the cheapest first step.

**Problem 3.** You need an LC filter with a corner at $20\ \text{kHz}$ and $C = 4.7\ \mu\text{F}$. Find the required inductance.

??? success "Solution"
    $\sqrt{LC} = 1/(2\pi\cdot2\times10^4) = 7.96\times10^{-6}$, so $LC = 6.33\times10^{-11}$.

    $L = 6.33\times10^{-11}/4.7\times10^{-6} \approx 13.5\ \mu\text{H}$.

**Problem 4.** Using the acceleration factor in worked example 13, how many hours at $85\ \text{°C}$ would represent $10$ years of operation at $40\ \text{°C}$ for the same mechanism?

??? success "Solution"
    $10$ years $= 87\,600$ hours at $40\ \text{°C}$.

    Stress hours needed: $87\,600/26 \approx 3370$ hours.

    A test of about $3400$ hours at $85\ \text{°C}$ covers ten years of use under this mechanism. Real test plans also account for variation between parts, which a single acceleration factor does not capture.

**Problem 5.** A converter uses three modules in series, each with a failure rate of $100\ \text{FIT}$. Find the system failure rate and MTBF.

??? success "Solution"
    $\lambda_{sys} = 300\ \text{FIT} = 300\times10^{-9}\ \text{per hour}$.

    $\text{MTBF} = 1/\lambda_{sys} = 3.33\times10^{6}\ \text{hours}$.

    A series MTBF is not a guarantee of life. It is an average over a large population under constant failure rate, which holds only in the flat part of the bathtub curve.

## Checkpoint

Build a thermal resistance chain from a datasheet and a heatsink spec, then check the junction temperature at worst-case ambient. Estimate a common-mode current from $C_{par}$ and $dv/dt$, and size a filter corner for it.
