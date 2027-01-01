# Resonant and variant converters

This page covers converter families that the main topology pages do not: the series, parallel, and LCC resonant converters, the current-fed and multiport isolated converters, the two-switch and active-clamp forward and flyback converters, synchronous buck and boost converters, the single-phase inverter, and the controlled rectifiers. The LLC converter and the dual active bridge are covered in [Isolated DC-DC converters](isolated-dc-dc.md).

## Series resonant converter

A series resonant converter (SRC) places a resonant inductor $L_r$ and capacitor $C_r$ in series with the load path. Its resonant frequency is

$$
f_r = \frac{1}{2\pi\sqrt{L_r C_r}}
$$

At $f_r$ the impedance is purely resistive, so the output voltage equals the ideal transformer output, independent of load. Away from $f_r$, the gain falls. The converter switches with zero-current switching (ZCS) when it runs at or slightly above resonance, because the resonant current returns to zero before the switch turns off.

**Worked example 165.** With $L_r = 10\ \mu\text{H}$ and $C_r = 100\ \text{nF}$, $LC = 10^{-12}$, so $f_r = 1/(2\pi\cdot10^{-6}) \approx 159\ \text{kHz}$.

## Parallel resonant converter

**Worked example 166.** A parallel tank with $L = 20\ \mu\text{H}$ and $C = 50\ \text{nF}$ has characteristic impedance $Z_0 = \sqrt{L/C} = \sqrt{400} = 20\ \Omega$. At resonance the tank impedance is $Q\,Z_0$, which is large, so the tank acts as a current source to the load in parallel with it.

In a parallel resonant converter (PRC), the resonant tank sits in parallel with the load. The tank behaves as a current source to the load, so the output depends on the load, and a light load raises the voltage. Its gain at resonance is set by the tank impedance and the load, and it is used where a current output or a high-voltage output with a capacitive load is needed.

## LCC resonant converter

The LCC converter adds a second capacitor $C_p$ in parallel with the transformer primary to the series $L_r$ and $C_r$. It has two resonant frequencies, which give it a gain curve that is flat over a wide load range at its series resonance. It offers good ZVS and a gain curve that suits constant-voltage loads, and it is common in high-power chargers and traction systems.

The series resonance is

$$
f_{r,s} = \frac{1}{2\pi\sqrt{L_r C_r}}
$$

and the parallel resonance, set by $L_r$ in series with $C_p$ and the magnetizing path, lies below $f_{r,s}$.

## Current-fed isolated converters

**Worked example 167.** The input inductor of a current-fed converter holds $\tfrac{1}{2}LI^2$. With $L = 100\ \mu\text{H}$ at $20\ \text{A}$, that is $\tfrac{1}{2}\cdot10^{-4}\cdot400 = 20\ \text{mJ}$. The inductor must carry the full input current at all times, so its saturation current sets the design limit.

A current-fed converter places an inductor in series with the input, so the input current is continuous and the input sees a current source. The primary switches then steer the inductor current through the transformer. Its advantages are low input ripple and a natural boost. Its limitations are a large input inductor, a need for a clamp for the switch voltage spike, and more complex control than a voltage-fed topology.

## Multiport isolated converters

**Worked example 168.** A solar port delivers $2\ \text{kW}$ and a battery port delivers $1\ \text{kW}$ into a common transformer. With $5\%$ conversion loss, the load receives $3\,000\cdot0.95 = 2.85\ \text{kW}$. Power balance across the ports must hold at every operating point, or the stored energy in the battery changes unexpectedly.

A multiport isolated converter uses one transformer with three or more windings or bridges. It connects a battery, a solar array, and a load through a single magnetic stage. The power flow between ports depends on phase shifts between the port bridges, in the same way as the dual active bridge. Control must account for the interaction: changing one port's power changes the others.

## Two-switch forward converter

A two-switch forward converter uses two switches on one primary leg. Each switch sees only $V_{in}$ when off, because two clamp diodes return the magnetizing energy to the input. Its output ratio is the forward converter's:

$$
V_{out} = V_{in}\,\frac{N_s}{N_p}\,D, \qquad D < 0.5
$$

The two-switch form is popular for medium power at 300 to 400 V input, because its switch voltage stays at $V_{in}$ with no clamp loss.

## Active-clamp flyback

An active-clamp flyback adds a clamp switch and capacitor across the primary winding, in place of the RCD clamp of [Snubbers and clamps](../level-4/snubbers-and-clamps.md). The clamp recovers the leakage energy into the clamp capacitor and returns it to the output, so clamp loss falls. It also lets the main switch turn on at zero voltage when its timing is correct. The ideal output ratio is the flyback's:

$$
V_{out} = V_{in}\,\frac{N_s}{N_p}\,\frac{D}{1 - D}
$$

## Synchronous buck and synchronous boost converters

A synchronous converter replaces the freewheeling or rectifying diode with a MOSFET. Its on-state loss is $I^2R_{DS(on)}$ instead of $V_F I$.

**Worked example 169.** A buck at $10\ \text{A}$ freewheels through a diode with $V_F = 0.5\ \text{V}$ and a synchronous MOSFET with $R_{DS(on)} = 10\ \text{m}\Omega$:

- Diode: $P = 0.5\cdot10 = 5\ \text{W}$.
- MOSFET: $P = 10^2\cdot0.010 = 1\ \text{W}$.

The MOSFET saves $4\ \text{W}$ at this current. At low current, the diode's fixed drop is smaller relative to the MOSFET's $I^2R$, so the benefit shrinks. Dead time between the two switches avoids shoot-through, and the body diode conducts during that dead time, which adds loss. Keep the dead time short and use adaptive timing when the device allows.

## Single-phase half-bridge inverter

A single-phase half-bridge inverter uses two switches and two series capacitors across the DC bus. Its output swings between $\pm V_{dc}/2$ and it delivers half the voltage of the full bridge at the same bus. It is simpler and uses fewer switches, which suits low-power standalone and UPS applications.

With sinusoidal PWM and modulation index $m$, the fundamental output amplitude is $m V_{dc}/2$, as stated in [DC-AC inverters](dc-ac-inverters.md).

## Controlled rectifiers: half-controlled and full-controlled

A single-phase controlled rectifier uses thyristors to delay the firing angle $\alpha$.

- **Fully controlled (four thyristors):** $V_{dc} = \dfrac{2\sqrt{2}}{\pi}V_{rms}\cos\alpha \approx 0.9\,V_{rms}\cos\alpha$. It regenerates when $\alpha > 90^\circ$ with a DC source on the output.
- **Half-controlled (two thyristors and two diodes):** $V_{dc} = \dfrac{\sqrt{2}}{\pi}V_{rms}(1 + \cos\alpha) \approx 0.45\,V_{rms}(1 + \cos\alpha)$. It cannot regenerate, and its diodes provide a freewheeling path.

**Worked example 170.** A $230\ \text{V}$ RMS supply with $\alpha = 60^\circ$. The fully controlled output is $0.9\cdot230\cdot0.5 = 103.5\ \text{V}$. The half-controlled output is $0.45\cdot230\cdot1.5 = 155.3\ \text{V}$. The half-controlled bridge gives a higher output at the same firing angle, but it lacks regeneration.

## Practice problems

**Problem 1.** A series resonant converter has $L_r = 22\ \mu\text{H}$ and $C_r = 47\ \text{nF}$. Find its resonant frequency.

??? success "Solution"
    $LC = 22\times10^{-6}\cdot47\times10^{-9} = 1.034\times10^{-12}$, so $\sqrt{LC} = 1.017\times10^{-6}$.

    $f_r = 1/(2\pi\cdot1.017\times10^{-6}) = 156.5\ \text{kHz}$.

**Problem 2.** A buck delivers $15\ \text{A}$ with a diode $V_F = 0.6\ \text{V}$ and a synchronous MOSFET of $6\ \text{m}\Omega$. Find the loss in each and the saving.

??? success "Solution"
    Diode: $0.6\cdot15 = 9\ \text{W}$. MOSFET: $15^2\cdot0.006 = 1.35\ \text{W}$. Saving: $7.65\ \text{W}$.

**Problem 3.** A two-switch forward runs from $400\ \text{V}$ with $N_s/N_p = 0.1$ and $D = 0.4$. Find the output voltage and the switch's off-state voltage.

??? success "Solution"
    $V_{out} = 400\cdot0.1\cdot0.4 = 16\ \text{V}$. Each switch sees $400\ \text{V}$ when off.

**Problem 4.** A half-controlled single-phase rectifier runs from $120\ \text{V}$ RMS at $\alpha = 90^\circ$. Find the output voltage, and the output at $\alpha = 0$.

??? success "Solution"
    At $90^\circ$: $0.45\cdot120\cdot(1 + 0) = 54\ \text{V}$.

    At $0^\circ$: $0.45\cdot120\cdot2 = 108\ \text{V}$. This equals the fully controlled output at $\alpha = 0$ ($0.9\cdot120 = 108\ \text{V}$). The half-controlled bridge reaches the same maximum with fewer thyristors, because its diodes provide the freewheel path.

## Checkpoint

Compute the resonant frequency of a series or LCC converter and explain why the series resonant output is load-independent at resonance. Compare the loss of a synchronous MOSFET and a diode at a given current, and derive the output of a controlled rectifier from its firing angle.
