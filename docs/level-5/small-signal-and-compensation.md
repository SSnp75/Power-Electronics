# Small-signal models and compensation

## Averaged model

Switching converters produce waveforms too fast to follow directly in a control loop. State-space averaging replaces the switched waveforms with their averages over one period. For a buck, the averaged inductor and capacitor equations are

$$
L\frac{d\langle i_L\rangle}{dt} = \langle d\rangle V_{in} - \langle v_o\rangle, \qquad C\frac{d\langle v_o\rangle}{dt} = \langle i_L\rangle - \frac{\langle v_o\rangle}{R}
$$

Linearize around a steady-state operating point by writing $d = D + \hat d$, $v_o = V_o + \hat v_o$, and so on. Dropping products of small terms gives the small-signal model.

## Control-to-output transfer function

For a buck with the output capacitor's ESR included, the duty-to-output transfer function is

$$
G_{vd}(s) = \frac{V_{in}\,(1 + s\,R_{ESR}C)}{1 + s\left(\dfrac{L}{R} + R_{ESR}C\right) + s^2 LC}
$$

It has two things to note:

- A double pole at the LC resonance, $f_{LC} = 1/(2\pi\sqrt{LC})$. This pole sets the phase lag that the compensator must handle.
- A zero at $f_{ESR} = 1/(2\pi R_{ESR}C)$. A low-ESR capacitor pushes this zero to high frequency, so it adds little phase boost in the crossover region.

## Loop gain, crossover, and phase margin

The loop gain is $T(s) = G_c(s) G_{vd}(s) H(s)$, where $G_c$ is the compensator and $H$ is the feedback divider gain.

- **Crossover frequency** $f_c$: the frequency where $|T| = 1$ (0 dB).
- **Phase margin** $PM = 180^\circ + \angle T(j\,2\pi f_c)$. A phase margin of 45° to 60° is a common design target.
- **Gain margin**: the gain headroom at the frequency where the phase crosses $-180^\circ$.

Crossover should sit well below the switching frequency. A common rule is $f_c \le f_{sw}/5$ to $f_{sw}/10$, so that the sampling and switching action does not distort the loop.

## Worked example 225: crossover from a Bode slope

A loop gain of $+20\ \text{dB}$ at $10\ \text{kHz}$ falls at $-20\ \text{dB/decade}$ near crossover. Each decade of frequency drops the gain by 20 dB. To reach 0 dB from $+20\ \text{dB}$ needs one decade:

$$
f_c = 10\ \text{kHz} \times 10 = 100\ \text{kHz}
$$

If the phase at $100\ \text{kHz}$ is $-120^\circ$, the phase margin is $180 - 120 = 60^\circ$.

## Compensation

A voltage-mode buck needs a compensator that gives high gain at low frequency for regulation, and enough phase near crossover to offset the LC double pole.

- **Type I:** an integrator only. It gives high DC gain and zero phase boost. It suits simple, well-damped plants.
- **Type II:** an integrator, one zero, and one high-frequency pole. It adds up to about 90° of phase boost near crossover, so it suits current-mode and many voltage-mode designs.
- **Type III:** two zeros and two poles. It adds up to about 180° of phase boost, which is useful for voltage-mode designs with a low-ESR output capacitor, where the ESR zero does not help.

Place the compensator zeros near the LC resonance, and place the poles near $f_{sw}/2$ or higher to attenuate switching ripple.

## Current-mode control

**Worked example 226.** In peak current mode the inner loop turns the LC double pole into a single pole at the load. With $R = 2\ \Omega$ and $C = 100\ \mu\text{F}$, that pole is at $f_p = 1/(2\pi RC) = 1/(2\pi\cdot2\times10^{-4}) = 796\ \text{Hz}$.

Peak current-mode control adds an inner current loop. This turns the output LC double pole into a single pole near the load pole, which simplifies compensation. The trade-off is subharmonic oscillation at duty cycles above 50%, which requires slope compensation.

## Digital control delay

**Worked example 593.** A digital loop with $1.5\ \mu\text{s}$ of total delay and a $60\ \text{kHz}$ crossover has a phase lag of $360\cdot60\times10^{3}\cdot1.5\times10^{-6} = 32.4^\circ$. That lag is subtracted from the phase margin, so the compensator must supply $32.4^\circ$ more lead or the crossover must move lower.

A digital controller adds a delay from sampling, computation, and the PWM update. Its phase lag at crossover is

$$
\phi_{delay} = 360^\circ \cdot f_c \cdot T_d
$$

where $T_d$ is the total loop delay.

## Worked example 227: digital delay budget

A digital buck runs at $f_{sw} = 500\ \text{kHz}$, so $T_s = 2\ \mu\text{s}$. Suppose the loop delay is one switching period, $T_d = 2\ \mu\text{s}$. At $f_c = 50\ \text{kHz}$:

$$
\phi_{delay} = 360\cdot50\times10^3\cdot2\times10^{-6} = 36^\circ
$$

That 36° comes straight out of the phase margin. If the analog design gave 60°, the digital design has about 24° left. Reducing $T_d$ or lowering $f_c$ restores margin.

## Practice problems

**Problem 1.** A loop has a gain of $+14\ \text{dB}$ at $5\ \text{kHz}$ falling at $-20\ \text{dB/decade}$. Estimate the crossover frequency. Then find the phase margin if the phase at crossover is $-132^\circ$.

??? success "Solution"
    Gain drop needed: $14\ \text{dB}$. Each decade drops 20 dB, so the crossover is $10^{14/20} = 10^{0.7} \approx 5.0$ times the starting frequency.

    $f_c \approx 5\ \text{kHz} \times 5.0 = 25\ \text{kHz}$.

    Phase margin: $180 - 132 = 48^\circ$, which meets a 45° target.

**Problem 2.** A buck has $L = 4.7\ \mu\text{H}$ and $C = 22\ \mu\text{F}$. Find the LC resonant frequency. Should the crossover be above or below it?

??? success "Solution"
    $f_{LC} = 1/(2\pi\sqrt{4.7\times10^{-6}\cdot22\times10^{-6}}) = 1/(2\pi\cdot1.017\times10^{-5}) \approx 15.6\ \text{kHz}$.

    The double pole at $f_{LC}$ contributes $-180^\circ$ of phase. A crossover near $15\ \text{kHz}$ sits on that pole, so the compensator has almost no room to add phase, and the loop has little margin. For this design, a crossover well above $f_{LC}$ is the usual goal. Design for a crossover of about $50\ \text{kHz}$, which is $f_{sw}/10$ at $500\ \text{kHz}$. Treat the $f_{sw}/10$ figure as a guide for this switching frequency, not a fixed rule.

**Problem 3.** Using the same buck, find the ESR zero frequency for an electrolytic capacitor with $R_{ESR} = 10\ \text{m}\Omega$ and $C = 22\ \mu\text{F}$. Then find the ESR zero for a ceramic option with $R_{ESR} = 2\ \text{m}\Omega$. Which one gives useful phase boost near a $50\ \text{kHz}$ crossover?

??? success "Solution"
    Electrolytic: $f_{ESR} = 1/(2\pi\cdot0.010\cdot22\times10^{-6}) \approx 724\ \text{kHz}$.

    Ceramic: $f_{ESR} = 1/(2\pi\cdot0.002\cdot22\times10^{-6}) \approx 3.6\ \text{MHz}$.

    Both zeros sit far above a $50\ \text{kHz}$ crossover, so neither gives useful phase boost there. In a voltage-mode loop, the ESR zero helps only when it sits near crossover. In this design the compensator has to supply the phase boost, which is why Type II or Type III compensation is needed.

**Problem 4.** A digital buck at $f_{sw} = 1\ \text{MHz}$ has a total loop delay of $1.5\,T_s$. Find the phase lag at $f_c = 100\ \text{kHz}$.

??? success "Solution"
    With $f_{sw} = 1\ \text{MHz}$, $T_s = 1\ \mu\text{s}$, so the loop delay is $T_d = 1.5\ \mu\text{s}$.

    $\phi = 360\cdot10^5\cdot1.5\times10^{-6} = 54^\circ$.

    That is more than half of a 90° budget. Either reduce the crossover, for example to $50\ \text{kHz}$ (which gives $27^\circ$), or cut the delay with a faster update scheme.

## Checkpoint

Write the averaged equations for a converter, linearize them, and design a Type II compensator for a given crossover and phase margin. Estimate the phase lag that a digital controller adds at crossover.
