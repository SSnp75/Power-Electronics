# Passive components

Passive components set how much ripple a converter produces, how much energy it stores, how much it loses, and how long it lasts. This page covers the choices for resistors, inductors, transformers, capacitors, and EMI chokes.

## Resistors

Power resistors and current-sense resistors are rated by power, temperature coefficient, and tolerance. A current-sense resistor dissipates $I^2R$ and sets the accuracy of the current-limit signal.

**Worked example 116.** A $10\ \text{A}$ load uses a $5\ \text{m}\Omega$ shunt. The sense voltage is $10 \cdot 0.005 = 50\ \text{mV}$. The dissipation is $10^2 \cdot 0.005 = 0.5\ \text{W}$. A 1 W resistor gives a margin of two.

A shunt with a $\pm 1\%$ tolerance and $\pm 50\ \text{ppm/°C}$ tempco introduces a current-limit error that grows with temperature. Include this error when you set the protection threshold.

## Power inductors

An inductor stores energy $E = \tfrac{1}{2}LI^2$. Its key specifications are:

- **Inductance** at the operating DC bias. Powdered iron and gapped ferrite cores lose inductance as current rises, which is a soft saturation.
- **Saturation current** $I_{sat}$, where inductance drops by a stated percentage, usually 20% or 30%. Use this to size the peak current.
- **Temperature rise current** $I_{rms}$, which sets the self-heating from copper loss.
- **AC loss** from core loss and proximity effect, covered in [Level 4](../level-4/magnetics-and-losses.md).

**Worked example 117.** A boost inductor carries 3.9 A peak. With $I_{sat} = 4.5\ \text{A}$ (at 20% inductance drop), the design has 15% margin. A transient of 1.5 times the nominal current would saturate it, so the design needs either a larger core or a current limit.

## Transformers

**Worked example 499.** The magnetizing inductance of a gapless-equivalent winding is $L_m = \mu_0\mu_r N^2 A_e/l_e$. With $N = 100$, $A_e = 10^{-4}\ \text{m}^2$, $l_e = 0.1\ \text{m}$, and $\mu_r = 2000$, $L_m = 1.2566\times10^{-6}\cdot2000\cdot10^4\cdot10^{-4}/0.1 = 25\ \text{mH}$. The magnetizing current from this inductance is what must be reset or clamped, and the leakage sets the spike energy.

A transformer's key parameters are turns ratio, magnetizing inductance, leakage inductance, and winding capacitance.

- **Leakage inductance** $L_{lk}$ stores energy that does not couple to the secondary. In a flyback it must be clamped (see [Snubbers and clamps](../level-4/snubbers-and-clamps.md)).
- **Interwinding capacitance** couples the switching voltage to the secondary, which adds common-mode current.

## Capacitors

Capacitor selection is the most specification-sensitive part of most converters. The key parameters are capacitance, voltage rating, ESR, ESL, ripple-current rating, temperature, and lifetime.

| Type | Strengths | Limits |
|---|---|---|
| Aluminum electrolytic | High capacitance per volume, low cost | Limited ripple current, finite life, ESR rises at low temperature |
| Polymer aluminum | Low ESR, high ripple current | Higher cost, lower capacitance at high voltage |
| Ceramic (MLCC, X7R/X5R) | Very low ESR and ESL, stable at high frequency | Capacitance drops with DC bias and temperature |
| Film (polypropylene, etc.) | Low loss, stable, long life | Bulky at high capacitance |
| Supercapacitor | Very high capacitance for energy buffering | Low voltage per cell, high ESR, balancing needed |

### Ripple current and ESR loss

A capacitor in a converter carries ripple current. Its ESR turns that current into heat:

$$
P_{ESR} = I_{c,rms}^2\, R_{ESR}
$$

The ripple current rating is the RMS current the capacitor can carry at a stated temperature and frequency. Exceeding it heats the capacitor and shortens its life.

**Ripple in a buck.** The input capacitor of a buck carries an RMS current of $I_{c,rms} = I_{out}\sqrt{D(1-D)}$. At $D = 0.5$ and $I_{out} = 2\ \text{A}$, the RMS current is $1\ \text{A}$.

**Ripple in a boost.** The output capacitor of an ideal boost carries $I_{c,rms} = I_{out}\sqrt{D/(1-D)}$. At $D = 0.583$ and $I_{out} = 1\ \text{A}$, the RMS is $1.18\ \text{A}$. With a $20\ \text{m}\Omega$ ESR, the loss is $1.18^2 \cdot 0.020 = 28\ \text{mW}$.

### Electrolytic lifetime

Electrolytic lifetime follows an approximate rule. The life at an operating temperature is

$$
L = L_0\cdot 2^{(T_{max} - T_{amb} - \Delta T)/10}
$$

where $L_0$ is the rated life at the maximum temperature $T_{max}$, $T_{amb}$ is the ambient, and $\Delta T$ is the self-heating from ripple current. Each 10 °C of reduction doubles life.

**Worked example 118.** A capacitor is rated for 2000 h at 105 °C. It runs at $T_{amb} = 65\ \text{°C}$ with $\Delta T = 10\ \text{°C}$.

$$
L = 2000\cdot2^{(105 - 65 - 10)/10} = 2000\cdot2^{3} = 16\,000\ \text{h}
$$

Check the manufacturer's data. This rule assumes the capacitor operates within its rated voltage and ripple current.

### Ceramic DC bias

A class II ceramic (X7R or X5R) can lose a large share of its rated capacitance at its rated DC voltage. A 10 µF, 25 V part may deliver only 4 to 6 µF at 12 V, depending on the dielectric and package. Always check the capacitance-versus-bias curve, not the nominal value.

## Common-mode and differential-mode chokes

A common-mode choke has two windings on one core, wound so that differential current flux cancels. Its impedance to common-mode current is the inductive reactance of its common-mode inductance $L_{cm}$:

$$
|Z_{cm}| = 2\pi f L_{cm}
$$

**Worked example 119.** A $1\ \text{mH}$ common-mode choke at $150\ \text{kHz}$ presents $|Z_{cm}| = 2\pi\cdot150\times10^{3}\cdot10^{-3} = 942\ \Omega$ to common-mode current. Compared with a $50\ \Omega$ source and load, the choke attenuates common-mode noise strongly at this frequency. The differential current sees only the leakage inductance, which is much smaller, so the line current is barely affected. It presents high impedance to common-mode current and little impedance to the differential line current. A differential-mode inductor is a plain inductor in the line. The choke, together with the X and Y capacitors, forms the EMI filter covered in [Level 6](../level-6/thermal-emi-reliability.md).

## Polymer capacitors

**Worked example 120.** At a ripple current of $2\ \text{A}$, a polymer capacitor with $10\ \text{m}\Omega$ ESR dissipates $4\cdot0.010 = 0.04\ \text{W}$. An electrolytic with $60\ \text{m}\Omega$ dissipates $0.24\ \text{W}$ at the same current, six times more heat.

A polymer aluminum capacitor replaces the liquid electrolyte with a conductive polymer. Its ESR is low and stable over temperature, and its ripple-current rating is high for its size. Its capacitance per volume is lower than a wet electrolytic, and it can fail short, so its voltage derating matters.

## Supercapacitors

A supercapacitor stores energy electrostatically in a double layer, with very high capacitance and low voltage per cell. It buffers short, high-power events. Its energy is $E = \tfrac{1}{2}CV^2$, and its usable energy runs from its full voltage down to the minimum voltage of the converter that uses it.

**Worked example 121.** A $100\ \text{F}$ supercapacitor charged to $2.5\ \text{V}$ stores $0.5\cdot100\cdot6.25 = 312\ \text{J}$. If the converter needs $1.5\ \text{V}$ minimum, the usable energy is $0.5\cdot100\cdot(6.25 - 2.25) = 200\ \text{J}$.

## Capacitor aging

**Worked example 122.** An electrolytic rated $2000\ \text{h}$ at $105\ \text{°C}$ that runs at $85\ \text{°C}$ with no self-heating is $(105-85)/10 = 2$ halvings below its rating in the life rule, so its life is $2000\cdot2^{2} = 8000\ \text{h}$.

Electrolytic capacitors lose capacitance and gain ESR as the electrolyte dries out. The electrolytic lifetime rule earlier on this page describes the temperature effect. A design should check ESR and capacitance at end of life, not at the start.

## Practice problems

**Problem 1.** A $2\ \text{A}$ RMS current flows through a $50\ \text{m}\Omega$ capacitor ESR. Find the heat in the capacitor.

??? success "Solution"
    $P = 2^2\cdot0.050 = 0.2\ \text{W}$.

**Problem 2.** An electrolytic is rated 5000 h at 105 °C. It runs at 85 °C ambient with 5 °C self-heating. Find the expected life.

??? success "Solution"
    Exponent: $(105 - 85 - 5)/10 = 1.5$.

    $L = 5000\cdot2^{1.5} = 5000\cdot2.83 = 14\,100\ \text{h}$.

**Problem 3.** A forward converter's input capacitor has a $D = 0.3$ and $I_{out} = 4\ \text{A}$. Estimate the ripple RMS on the buck-type input capacitor, and compare it with the output current.

??? success "Solution"
    Using the buck-input approximation: $I_{c,rms} = 4\sqrt{0.3\cdot0.7} = 4\cdot0.458 = 1.83\ \text{A}$.

    That is about 46% of the output current. The input capacitor must handle this RMS current, which is why it is usually a large low-ESR part or a bank of ceramics.

    Note that a forward converter's input current differs from a buck's, so treat this as an estimate and confirm it by simulation.

**Problem 4.** A $22\ \mu\text{F}$ X7R ceramic is rated 25 V. The datasheet shows 35% capacitance loss at 12 V. What capacitance do you use in a ripple calculation at 12 V?

??? success "Solution"
    $C_{eff} = 22 \cdot(1 - 0.35) = 14.3\ \mu\text{F}$.

    Use $14.3\ \mu\text{F}$, not $22\ \mu\text{F}$, in the output ripple calculation. Using the nominal value overestimates the filtering and underestimates the ripple.

## Checkpoint

Select a capacitor from its ripple current, ESR, bias-dependent capacitance, and lifetime. Size an inductor against its saturation current with margin for transients.
