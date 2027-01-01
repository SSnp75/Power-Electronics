# Switching and modulation techniques

Modulation decides when each switch turns on and off. It sets the output voltage, the harmonic content, the switching loss, and the EMI spectrum. This page covers the main PWM methods, variable-frequency schemes, and spectrum control.

## Pulse-width modulation

In PWM, a control signal is compared with a carrier waveform. The switch output is high when the control signal exceeds the carrier. The duty cycle follows the control signal, and the switching frequency stays fixed at the carrier frequency.

For a triangular carrier with amplitude $V_{tri}$ and a control signal $v_c$, the duty cycle is $D = v_c/V_{tri}$. This is the modulator gain that the small-signal model in [Level 5](../level-5/small-signal-and-compensation.md) uses.

## Sinusoidal PWM

Sinusoidal PWM (SPWM) compares a sine reference with a triangular carrier. Unipolar SPWM uses one carrier and two complementary switch states per leg. Bipolar SPWM uses a single output transition per cycle and has a larger output ripple.

Unipolar modulation halves the output ripple frequency relative to bipolar for the same switching frequency, and it is the usual choice for single-phase inverters.

The modulation index is $m = \hat v_{ref}/\hat v_{tri}$, and the maximum linear modulation is $m = 1$.

## Space-vector PWM

Space-vector PWM (SVPWM) represents the three-phase output as a rotating vector in the $\alpha$-$\beta$ plane. The inverter can form six active vectors and two zero vectors. Within each sector, two adjacent active vectors and a zero vector produce the average output.

SVPWM gives about 15% more linear voltage than SPWM, as shown in [Level 3](../level-3/dc-ac-inverters.md), and it reduces the output harmonics for the same switching frequency.

## Hysteresis control

Hysteresis control keeps a variable within a band around its reference. It switches whenever the variable crosses the band edge. The switching frequency is not fixed. It depends on the band width, the load, and the bus voltage.

For a current loop with band $\pm h$ and load inductance $L$, the switching frequency is roughly

$$
f_{sw} \approx \frac{V_{dc}}{4 L h}
$$

for a simple bridge with a symmetric band.

**Worked example 180.** With $V_{dc} = 400\ \text{V}$, $L = 2\ \text{mH}$, and a band of $\pm 0.1\ \text{A}$ (so $h = 0.1$ A):

$$
f_{sw} \approx \frac{400}{4\cdot2\times10^{-3}\cdot0.1} = \frac{400}{8\times10^{-4}} = 500\ \text{kHz}
$$

This is high enough to be a problem for switching loss. A wider band lowers the frequency but increases current ripple.

Hysteresis control responds quickly and needs no carrier, but its variable frequency spreads EMI across the spectrum and makes filter design harder.

## Pulse-frequency modulation

**Worked example 181.** Each pulse delivers a fixed energy of $10\ \mu\text{J}$. At $1\ \text{W}$ output the converter fires $P/E = 1/(10\times10^{-6}) = 100{,}000$ pulses per second. At $0.1\ \text{W}$ it fires $10{,}000$ pulses per second, so switching losses fall with the load.

Pulse-frequency modulation (PFM) fixes the on time and varies the off time, or varies the frequency at a fixed duty cycle. It reduces switching loss at light load, where the converter skips cycles. Its output ripple grows at light load, and its EMI spectrum moves with the load.

## Constant-on-time and constant-off-time control

Constant-on-time (COT) control fixes the on time and lets the off time adjust with the output voltage. The switching frequency then varies with the input and output voltages:

$$
f_{sw} = \frac{V_{out}}{V_{in}\,T_{on}}
$$

**Worked example 182.** A buck with $V_{in} = 12\ \text{V}$, $V_{out} = 5\ \text{V}$, and $T_{on} = 200\ \text{ns}$ runs at $f_{sw} = 5/(12\cdot2\times10^{-7}) \approx 2.08\ \text{MHz}$.

COT has a fast transient response and needs little compensation, which makes it attractive for point-of-load regulators. Its drawbacks are a frequency that moves with the operating point and a need for an output-ripple design that does not depend on a fixed clock.

Constant-off-time control works the same way with the off time fixed.

## Variable-frequency switching

**Worked example 183.** In a resonant converter, moving the frequency changes the operating point on the gain curve. In one design the gain falls from $1.00$ at $160\ \text{kHz}$ to $0.90$ at $170\ \text{kHz}$. A $6\%$ frequency increase therefore cuts the output by $10\%$ on that curve. The controller reads the output and adjusts the frequency to hold the target.

Variable-frequency control changes the switching frequency to regulate the output. Resonant converters such as the LLC use this method (see [Level 3](../level-3/isolated-dc-dc.md)). Regulation comes from moving the operating point along the resonant gain curve.

## Spread-spectrum modulation

**Worked example 184.** Dithering the switching frequency by $\pm5\%$ around $500\ \text{kHz}$ spreads the energy across $475$ to $525\ \text{kHz}$. The peak in a narrow measurement bandwidth falls, but the total emitted energy does not change.

Spread-spectrum modulation varies the switching frequency slightly over time, usually by a few percent around a center value. It spreads the EMI energy across a wider band, so the peak in any narrow measurement band falls. It does not reduce the total emitted energy. The measured peak falls only when the spread is wide compared with the receiver's resolution bandwidth. Check the EMC standard before you rely on spread spectrum to pass a limit.

## Phase-shift modulation

**Worked example 185.** For a dual active bridge, power scales with $\varphi(\pi - \varphi)$. At $\varphi = 30^\circ$ the factor is $(\pi/6)(5\pi/6) = 1.37$, and at $\varphi = 90^\circ$ it is $(\pi/2)^2 = 2.47$. The $30^\circ$ setting delivers $56\%$ of the full-shift power, so the phase command sets the power directly.

Phase-shift modulation controls the phase between two legs or two bridges. It is the control variable in the phase-shifted full bridge and the dual active bridge, covered in [Level 3](../level-3/isolated-dc-dc.md).

## Interleaving

**Worked example 547.** Two interleaved phases at $300\ \text{kHz}$ produce output ripple at $2\cdot300 = 600\ \text{kHz}$. With $8\ \text{A}$ total, each phase carries $4\ \text{A}$. The output capacitor sees a smaller ripple at a higher frequency, so it can be smaller than for a single phase.

Interleaving runs $N$ converter phases at equal phase offsets of $360^\circ/N$. The ripple at the output falls, and the ripple frequency rises to $N f_{sw}$. For a two-phase interleaved buck at 50% duty, the output ripple cancels completely. Each phase carries half of the output current.

## Zero-voltage and zero-current switching

**Worked example 186.** Turning on with the drain voltage already at zero avoids the $\tfrac{1}{2}C_{oss}V^2$ loss. With $C_{oss} = 100\ \text{pF}$ at $400\ \text{V}$, that loss is $8\ \mu\text{J}$ per hard turn-on. At $200\ \text{kHz}$ it is $8\times10^{-6}\cdot2\times10^{5} = 1.6\ \text{W}$, which ZVS removes.

ZVS turns a switch on when its voltage is zero, so the output capacitance is not dumped into the channel. ZCS turns a switch off when its current is zero. Both methods are achieved through resonant or phase-shifted action, covered in [Level 2](../level-2/devices-and-gate-drive.md) and [Level 3](../level-3/isolated-dc-dc.md). Soft switching lowers switching loss at high frequency, which the Coss loss formula from [Level 1](../level-1/three-phase-and-losses.md) shows directly.

## Selective harmonic elimination

Selective harmonic elimination (SHE) chooses the switching angles within one quarter wave so that specific low-order harmonics are zero. For a three-level or multilevel inverter, $N$ switching angles can eliminate $N - 1$ harmonics while setting the fundamental to a target amplitude. The angles come from solving a set of nonlinear equations, usually offline, and the result is stored in a lookup table.

SHE lowers the harmonic content at a low switching frequency, which cuts switching loss. Its drawback is the need for a precomputed table and a response that is slower to change than PWM.

## Quasi-resonant switching

**Worked example 187.** The drain voltage of a quasi-resonant flyback rings with the effective inductance and the switch capacitance. Its first valley occurs at half the resonant period, $T/2 = \pi\sqrt{LC}$. With $L = 200\ \mu\text{H}$ and $C = 100\ \text{pF}$, $\sqrt{LC} = 1.41\times10^{-7}\ \text{s}$, so the first valley is at $\pi\cdot1.41\times10^{-7} = 0.44\ \mu\text{s}$ after the switch turns off.

Quasi-resonant switching turns a switch on at the valley of the resonant voltage across it, where the voltage is at or near its minimum. Turning on at the valley cuts the capacitive turn-on loss, as derived in [Three-phase power and losses](../level-1/three-phase-and-losses.md). The switching frequency varies with the line and load, because the valley occurs at a point set by the resonance.

## Transition-mode switching

**Worked example 188.** A boost in transition mode reaches zero inductor current at the end of each cycle. The next turn-on then occurs at zero current, so the diode has no stored charge to recover. The on-time and off-time follow the boundary-mode relations in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md), with $t_{on} = 4\ \mu\text{s}$ and $t_{off} = 2.86\ \mu\text{s}$ for the example values given there.

Transition-mode (or boundary-mode) switching operates at the boundary between continuous and discontinuous conduction. The switch turns on when the inductor current reaches zero, so the diode reverse-recovery loss disappears. The frequency varies with the operating point, which is the same trade-off described for boundary conduction mode in [Advanced non-isolated converters](../level-3/advanced-non-isolated.md).

## Bipolar PWM and multilevel modulation

Bipolar PWM switches each output between $+V_{dc}$ and $-V_{dc}$ in every period. It is simpler than unipolar PWM, but its output ripple frequency equals the switching frequency, which makes the filter larger. Multilevel modulation extends this by using several carriers or level-shifted references, so the output steps through more voltage levels and the ripple falls, as explained in [DC-AC inverters](../level-3/dc-ac-inverters.md).

## Practice problems

**Problem 1.** A triangular carrier has amplitude $V_{tri} = 2\ \text{V}$. Find the duty cycle for a control voltage of $1.5\ \text{V}$.

??? success "Solution"
    $D = 1.5/2 = 0.75$.

**Problem 2.** A COT buck uses $V_{in} = 24\ \text{V}$, $V_{out} = 3.3\ \text{V}$, and $T_{on} = 150\ \text{ns}$. Find its switching frequency.

??? success "Solution"
    $f_{sw} = 3.3/(24\cdot1.5\times10^{-7}) = 3.3/(3.6\times10^{-6}) = 917\ \text{kHz}$.

**Problem 3.** A hysteresis current loop uses $V_{dc} = 600\ \text{V}$, $L = 5\ \text{mH}$, and a band of $\pm 0.05\ \text{A}$. Find the switching frequency.

??? success "Solution"
    $f_{sw} \approx 600/(4\cdot5\times10^{-3}\cdot0.05) = 600/(10^{-3}) = 600\ \text{kHz}$.

    A wider band of $\pm 0.2\ \text{A}$ gives $150\ \text{kHz}$, at four times the ripple.

**Problem 4.** Two interleaved buck phases each deliver $4\ \text{A}$ at $f_{sw} = 300\ \text{kHz}$. Find the output ripple frequency and the current each phase carries.

??? success "Solution"
    Ripple frequency: $2 \cdot 300\ \text{kHz} = 600\ \text{kHz}$.

    Each phase carries $8/2 = 4\ \text{A}$ of the $8\ \text{A}$ total, so the phases share the load equally in steady state.

## Checkpoint

Relate the modulation index to the output voltage for SPWM and SVPWM. Explain how the switching frequency of a hysteresis or COT controller depends on the operating point, and why spread spectrum affects only measured peaks.
