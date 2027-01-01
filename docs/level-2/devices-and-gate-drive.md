# Devices, losses, and gate drive

## Device families at a glance

| Device | Typical use | Strengths | Limits |
|---|---|---|---|
| PN rectifier diode | Line rectification, low frequency | Low cost, high voltage | Slow reverse recovery |
| Fast or ultrafast diode | Freewheeling in hard-switched converters | Short recovery | Recovery loss rises with frequency |
| Schottky diode (Si) | Low-voltage output rectification | Negligible reverse recovery, low $V_F$ | Limited to roughly 200 V |
| SiC Schottky diode | Boost PFC, higher-voltage rectification | No recovery charge, high voltage | Higher $V_F$ than Si Schottky |
| Power MOSFET (Si) | Converters up to a few hundred kHz | Fast, voltage-driven, low loss at low voltage | $R_{DS(on)}$ rises steeply with voltage rating |
| IGBT | High-power, lower-frequency drives | Low conduction loss at high voltage and current | Current tail causes turn-off loss |
| SiC MOSFET | High-voltage, high-frequency converters | Fast, low loss, high temperature | Demands careful gate drive and layout |
| GaN HEMT | High-frequency, high-density converters | Very low $Q_g$ and $Q_{oss}$, no body-diode recovery | Low gate-voltage rating, sensitive layout |

## Conduction loss and RDS(on)

$R_{DS(on)}$ is the drain-source resistance of a MOSFET in its on state.

MOSFET conduction loss uses the RMS current through the channel:

$$
P_{cond} = I_{rms}^2\, R_{DS(on)}(T_j)
$$

$R_{DS(on)}$ rises with junction temperature. Datasheets give it at 25 °C and at a higher temperature such as 125 °C. For silicon devices, the rise is often close to a factor of 1.5 to 2 at high temperature. Use the datasheet curve for the final design.

IGBT conduction loss uses the saturation voltage, $P_{cond} \approx V_{CE(sat)} I_{avg}$ for a simple estimate. A diode uses $P = V_F I_{avg}$ plus $I_{rms}^2 r_d$ when the forward characteristic matters.

## MOSFET switching loss

For a hard-switched transition with linear voltage and current ramps, the loss per transition is

$$
E_{on} \approx \tfrac{1}{2}V I t_{r}, \qquad E_{off} \approx \tfrac{1}{2}V I t_{f}
$$

The total is $P_{sw} = (E_{on} + E_{off})f_{sw}$. Datasheets usually give $E_{on}$ and $E_{off}$ directly at stated test conditions. Scale them to your voltage and current with the datasheet rules, which are often linear in $V$ and $I$ for MOSFETs.

For IGBTs, the current tail after turn-off adds loss that a simple $t_f$ estimate can understate. Use the datasheet $E_{off}$.

## Gate charge and gate-drive power

The gate driver supplies the charge needed to move the gate voltage from its off level to its on level. The power the driver dissipates is

$$
P_g = Q_g\, V_{drv}\, f_{sw}
$$

where $V_{drv}$ is the gate-drive swing. Use the total gate charge $Q_g$ at $V_{drv}$ from the datasheet.

The Miller charge $Q_{gd}$ sets the transition time. It appears as a plateau in the gate waveform. Large $Q_{gd}$ relative to $Q_{gs}$ raises the risk of false turn-on when $dv/dt$ is high.

## Thermal estimate

**Worked example 529.** A device with $P = 3\ \text{W}$ and junction-to-ambient resistance $R_{\theta JA} = 20\ \text{K/W}$ in a $45\ \text{°C}$ ambient runs at $T_j = 45 + 3\cdot20 = 105\ \text{°C}$. If the rating is $125\ \text{°C}$, the margin is $20\ \text{K}$. The same estimate at $60\ \text{°C}$ ambient leaves only $5\ \text{K}$, so the ambient condition sets the design.

Junction temperature is

$$
T_j = T_a + P_{loss}\, R_{\theta JA}
$$

where $R_{\theta JA}$ is the junction-to-ambient thermal resistance. Use the sum of thermal resistances along the heat path when a heat sink is present. Level 6 covers this in detail.

## Gate-drive essentials

- **Drive voltage.** A standard silicon MOSFET is usually driven at 10 to 12 V. SiC MOSFETs are often driven at about +18 to +20 V on, with a negative turn-off voltage to avoid false turn-on. GaN devices have a low absolute gate-voltage limit, often about 6 V, so they need a regulated driver. Check the datasheet.
- **Gate resistor.** $R_g$ sets the turn-on and turn-off speed. Lower $R_g$ speeds up switching and reduces switching loss, but it increases $dv/dt$, ringing, and EMI.
- **Return path.** The driver return must connect to the source pin, or to a Kelvin source where one exists. A shared power-source path couples the switching current into the gate loop.
- **Dead time.** In a half-bridge, both switches must be off briefly to prevent shoot-through. Too little dead time causes shoot-through. Too much adds body-diode conduction loss.

## Worked example 106: gate-drive and device loss

A MOSFET has $Q_g = 60\ \text{nC}$ at $V_{drv} = 12\ \text{V}$. It switches at $f_{sw} = 200\ \text{kHz}$.

$$
P_g = 60\times10^{-9}\cdot12\cdot200\times10^3 = 0.144\ \text{W}
$$

Add a conduction loss of $0.5\ \text{W}$ and a switching loss of $0.6\ \text{W}$. The total device loss, including gate drive, is $0.144 + 0.5 + 0.6 = 1.244\ \text{W}$. With $R_{\theta JA} = 40\ \text{°C/W}$ and $T_a = 50\ \text{°C}$, the junction temperature is

$$
T_j = 50 + 1.244\cdot40 \approx 99.8\ \text{°C}
$$

## Practice problems

**Problem 1.** A buck converter's high-side MOSFET carries an RMS current of $1.3\ \text{A}$ and has $R_{DS(on)} = 50\ \text{m}\Omega$ at $T_j = 125\ \text{°C}$. Find the conduction loss.

??? success "Solution"
    $P_{cond} = 1.3^2\cdot0.050 = 1.69\cdot0.05 = 0.0845\ \text{W}$.

**Problem 2.** A GaN HEMT has $Q_g = 5\ \text{nC}$ at $V_{drv} = 5\ \text{V}$. It switches at $2\ \text{MHz}$. Find the gate-drive power. Then explain why the result is small compared with a silicon MOSFET at $200\ \text{kHz}$.

??? success "Solution"
    $P_g = 5\times10^{-9}\cdot5\cdot2\times10^{6} = 0.05\ \text{W}$.

    A silicon MOSFET with $Q_g = 60\ \text{nC}$ at $12\ \text{V}$ and $200\ \text{kHz}$ needs $0.144\ \text{W}$. The GaN device has about a twelfth of the gate charge and swings only $5\ \text{V}$. Its per-cycle gate energy is $Q_g V = 25\ \text{nJ}$, compared with $720\ \text{nJ}$ for the silicon device. The GaN device switches ten times more often and still needs less than half the gate-drive power of the silicon device.

**Problem 3.** A MOSFET dissipates $2.5\ \text{W}$ with $R_{\theta JC} = 1.5\ \text{°C/W}$, $R_{\theta CS} = 0.5\ \text{°C/W}$ (case to sink), and $R_{\theta SA} = 10\ \text{°C/W}$ (sink to ambient). The ambient is $40\ \text{°C}$. Find the junction temperature and decide whether it fits a $150\ \text{°C}$ rating.

??? success "Solution"
    Total thermal resistance: $1.5 + 0.5 + 10 = 12\ \text{°C/W}$.

    $T_j = 40 + 2.5\cdot12 = 70\ \text{°C}$. It fits the $150\ \text{°C}$ rating with a margin of $80\ \text{°C}$.

**Problem 4.** A SiC MOSFET's turn-on energy is $E_{on} = 150\ \mu\text{J}$ at $400\ \text{V}$ and $10\ \text{A}$. The converter runs at $400\ \text{V}$ and $5\ \text{A}$, at $100\ \text{kHz}$. Estimate the turn-on loss. Assume $E_{on}$ scales linearly with current and that $t_r$ is the only contributor you need.

??? success "Solution"
    Scale by current: $E_{on}' = 150\ \mu\text{J}\cdot5/10 = 75\ \mu\text{J}$.

    $P_{on} = 75\times10^{-6}\cdot100\times10^3 = 7.5\ \text{W}$.

    The value is large, which shows why a SiC device at 100 kHz needs a loss model that uses datasheet energies, not simple rise and fall time estimates. Check the real test conditions in the datasheet before you trust a linear scaling across a wide current range.

## Checkpoint

Given a device, a converter operating point, and a gate driver, compute conduction, switching, and gate-drive loss. Then estimate junction temperature against the datasheet rating.
