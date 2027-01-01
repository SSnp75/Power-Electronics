# Circuit transients

This page covers the transient analysis of RL, RC, and RLC circuits: their time constants, damping, and overshoot.

## First-order circuits

### RL circuit

Apply a step voltage $V$ to a series resistor $R$ and inductor $L$. Kirchhoff's voltage law gives

$$
L\frac{di}{dt} + Ri = V
$$

The solution, with $i(0)=0$, is

$$
i(t) = \frac{V}{R}\left(1 - e^{-t/\tau}\right), \qquad \tau = \frac{L}{R}
$$

The current reaches 63% of its final value $V/R$ after one time constant $\tau$. It reaches 99% after about $5\tau$.

### RC circuit

For a capacitor charged through $R$, the capacitor voltage is

$$
v_C(t) = V\left(1 - e^{-t/RC}\right)
$$

## Second-order circuit: series RLC

Take a series $R$, $L$, and $C$ with a step input $V_s$ and zero initial conditions. Write KVL and substitute $i = C\,dv_C/dt$:

$$
LC\frac{d^2 v_C}{dt^2} + RC\frac{dv_C}{dt} + v_C = V_s
$$

Divide by $LC$ to get the standard form:

$$
\frac{d^2 v_C}{dt^2} + 2\alpha\frac{dv_C}{dt} + \omega_0^2 v_C = \omega_0^2 V_s
$$

where

$$
\alpha = \frac{R}{2L}, \qquad \omega_0 = \frac{1}{\sqrt{LC}}, \qquad \zeta = \frac{\alpha}{\omega_0}
$$

The damping ratio $\zeta$ decides the behavior:

| Condition | Response |
|---|---|
| $\zeta < 1$ (underdamped) | Decaying oscillation at $\omega_d = \sqrt{\omega_0^2 - \alpha^2}$ |
| $\zeta = 1$ (critically damped) | Fastest response with no overshoot |
| $\zeta > 1$ (overdamped) | Slow, non-oscillating response |

For the underdamped case, the step response is

$$
v_C(t) = V_s\left[1 - e^{-\alpha t}\left(\cos\omega_d t + \frac{\alpha}{\omega_d}\sin\omega_d t\right)\right]
$$

The peak overshoot above the final value is

$$
M_p = \exp\left(-\frac{\pi\zeta}{\sqrt{1-\zeta^2}}\right)
$$

Converters use this result directly. A parasitic $L$ and $C$ in a switching loop form an RLC network, and a low damping ratio shows up as voltage ringing on the switch node.

## Worked example 11: RLC step response

Take $R = 10\ \Omega$, $L = 10\ \text{mH}$, $C = 1\ \mu\text{F}$, and $V_s = 10\ \text{V}$.

1. Natural frequency: $\omega_0 = 1/\sqrt{LC} = 1/\sqrt{10^{-2}\cdot 10^{-6}} = 10^4\ \text{rad/s}$.
2. Damping coefficient: $\alpha = R/(2L) = 10/0.02 = 500\ \text{s}^{-1}$.
3. Damping ratio: $\zeta = 500/10^4 = 0.05$. The circuit is underdamped.
4. Damped frequency: $\omega_d = \sqrt{10^8 - 2.5\times10^5} \approx 9987.5\ \text{rad/s}$, which is about $1.59\ \text{kHz}$.
5. Overshoot: $M_p = \exp(-\pi\cdot 0.05/\sqrt{1-0.0025}) \approx 0.855$, so the peak is $V_s(1 + 0.145) \approx 11.45\ \text{V}$.

Raising $R$ to $200\ \Omega$ gives $\zeta = 1$, which removes the overshoot.

## Practice problems

**Problem 1.** A series RL circuit has $L = 2\ \text{mH}$, $R = 4\ \Omega$, and a $12\ \text{V}$ step. Find the final current, the time constant, and the current at $t = 1\ \text{ms}$.

??? success "Solution"
    Final current: $I_\infty = V/R = 12/4 = 3\ \text{A}$.

    Time constant: $\tau = L/R = 2\times10^{-3}/4 = 0.5\ \text{ms}$.

    Current at $t = 1\ \text{ms}$: $i = 3\left(1 - e^{-2}\right) = 3(1 - 0.1353) \approx 2.59\ \text{A}$.

**Problem 2.** For $L = 10\ \text{mH}$ and $C = 1\ \mu\text{F}$, find the resistance that makes the series RLC circuit critically damped.

??? success "Solution"
    Critical damping requires $\zeta = 1$, which means $R = 2\sqrt{L/C}$.

    $\sqrt{L/C} = \sqrt{0.01/10^{-6}} = 100\ \Omega$, so $R = 200\ \Omega$.

**Problem 3.** An RC circuit has $R = 1\ \text{k}\Omega$ and $C = 10\ \mu\text{F}$. How long does the capacitor take to reach 95% of the step voltage?

??? success "Solution"
    $\tau = RC = 10\ \text{ms}$. For 95%, $1 - e^{-t/\tau} = 0.95$, so $t = \tau\ln 20 \approx 3.0\tau \approx 30\ \text{ms}$.

**Problem 4.** A switching loop has an effective $L = 50\ \text{nH}$ and $C = 2\ \text{nF}$ and a loop resistance of $0.1\ \Omega$. Estimate the ringing frequency and the overshoot for a $48\ \text{V}$ step.

??? success "Solution"
    $\omega_0 = 1/\sqrt{50\times10^{-9}\cdot 2\times10^{-9}} = 1/\sqrt{10^{-16}} = 10^8\ \text{rad/s}$, which is about $15.9\ \text{MHz}$.

    $\alpha = R/(2L) = 0.1/(100\times10^{-9}) = 10^6\ \text{s}^{-1}$. Then $\zeta = 0.01$.

    $M_p = \exp(-\pi\cdot 0.01/\sqrt{1-10^{-4}}) \approx 0.968$, so the overshoot is about 97%. The peak reaches roughly $48 \times 1.97 \approx 94.6\ \text{V}$. This is why switching loops need low inductance and damping.

## Checkpoint

Derive the underdamped step response and name the three damping regimes from memory.
