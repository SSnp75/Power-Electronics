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

## Worked example 279: thermal chain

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

## Worked example 280: common-mode current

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

### Worked example 281: acceleration factor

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

## Heat-sink selection

**Worked example 586.** A $6\ \text{W}$ device with an allowed rise of $50\ \text{K}$ and $2\ \text{K/W}$ from junction to case needs a sink-to-ambient resistance of at most $50/6 - 2 = 6.3\ \text{K/W}$. A sink rated above that value fails at full load, whatever its cost.

Choose a heat sink that keeps the junction below its limit at the worst-case ambient. Solve the thermal chain for the sink-to-ambient resistance:

$$
R_{\theta SA,max} = \frac{T_{j,max} - T_a}{P} - (R_{\theta JC} + R_{\theta CS})
$$

**Worked example 282.** A $4\ \text{W}$ device with $T_{j,max} = 125\ \text{°C}$, $T_a = 50\ \text{°C}$, and $R_{\theta JC} + R_{\theta CS} = 2\ \text{°C/W}$ needs $R_{\theta SA} \le (75/4) - 2 = 16.75\ \text{°C/W}$.

## Forced-air and liquid cooling

Forced air raises the heat transfer of a sink by moving air over its fins. Liquid cooling carries heat away in a coolant loop. The coolant temperature rise is

$$
P = \dot m\, c_p\, \Delta T
$$

**Worked example 283.** Water ($c_p = 4186\ \text{J/(kg·K)}$) flowing at $0.1\ \text{kg/s}$ removes $2\ \text{kW}$ with a rise of $2000/(0.1\cdot4186) = 4.8\ \text{K}$. A liquid loop keeps the coolant close to its inlet temperature, which lets the devices run cooler than air cooling at the same loss.

## Thermal interface materials

A thermal interface material (TIM) fills the gap between a device and its sink. Its thermal resistance is $R = t/(kA)$, where $t$ is the thickness, $k$ the conductivity, and $A$ the area.

**Worked example 284.** A $50\ \mu\text{m}$ layer of TIM with $k = 3\ \text{W/(m·K)}$ over $1\ \text{cm}^2$ gives $R = 50\times10^{-6}/(3\cdot10^{-4}) = 0.17\ \text{°C/W}$. A thinner, better-conducting layer cuts this value, and the mounting pressure sets the final thickness.

## Hotspot identification, infrared thermography, and power-module thermal design

**Worked example 285.** A die dissipating $2\ \text{W}$ with $R_{\theta JC} = 1.5\ \text{K/W}$ sits $3\ \text{K}$ above its case. An infrared camera reads the case or package surface, so the junction is estimated as the surface reading plus this offset, not taken as the reading itself.

A power module concentrates losses in a few dies, so its thermal design must cool each die through the base plate. The module datasheet gives the junction-to-case value for each die, and the hottest die sets the derating.

A hotspot is the device or region with the highest temperature, which sets the design margin. Infrared thermography maps surface temperature. Its readings depend on emissivity, so calibrate the camera against a thermocouple, and remember that a camera sees the surface, not the junction.

## Electrothermal simulation

**Worked example 286.** A device whose loss rises with temperature, as in the iteration of worked example 93 in the Level 10 simulation page, settles about $13\ \text{K}$ above the first single-pass estimate. A fixed-loss calculation underestimates the peak temperature by that amount.

Losses depend on temperature, and temperature depends on losses. An electrothermal simulation iterates between the two until they settle. It shows runaway behavior that a single-pass estimate misses.

## Temperature-dependent losses and thermal derating

A conductor's resistance rises with temperature:

$$
R(T) = R_{25}\left[1 + \alpha(T - 25)\right], \qquad \alpha \approx 0.0039\ \text{/K for copper}
$$

**Worked example 287.** A $10\ \text{m}\Omega$ conductor at $100\ \text{°C}$ has $R = 0.010\cdot(1 + 0.0039\cdot75) = 12.9\ \text{m}\Omega$, which is $29\%$ more loss.

Thermal derating reduces the allowed current or power above a set temperature. A linear derating from full rating at $50\ \text{°C}$ to zero at $125\ \text{°C}$ gives $50\%$ of rated power at $87.5\ \text{°C}$.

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

**Problem 4.** Using the acceleration factor in worked example 281, how many hours at $85\ \text{°C}$ would represent $10$ years of operation at $40\ \text{°C}$ for the same mechanism?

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
