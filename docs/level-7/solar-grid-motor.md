# Solar, grid, and motor drives

## Maximum power point tracking

A PV cell produces power that depends on its operating voltage. The power-voltage curve has one peak, the maximum power point (MPP). At the MPP:

$$
\frac{dP}{dV} = 0
$$

The MPP shifts with irradiance and temperature, so a converter must track it. The perturb-and-observe (P&O) method is the most common:

1. Nudge the operating voltage by a small step.
2. Measure power.
3. If power rose, keep stepping in the same direction. If power fell, reverse the direction.

P&O is simple and robust. Its drawbacks are oscillation around the MPP and slow response to fast changes in irradiance. A smaller step reduces oscillation but slows tracking.

## Grid-tied inverter current

A grid-tied inverter delivers power $P$ at grid line-to-line voltage $V_{LL}$ and power factor $\text{pf}$. For a three-phase inverter:

$$
I = \frac{P}{\sqrt{3}\,V_{LL}\,\text{pf}}
$$

For a single-phase inverter on a grid of voltage $V$, the current is $I = P/(V\,\text{pf})$.

Grid codes set limits on harmonic distortion, power factor, and the response to grid faults. Anti-islanding requires the inverter to detect loss of grid and stop delivering power, usually within a short, specified time.

A phase-locked loop (PLL) measures the grid voltage angle so the inverter can synchronize its output current to the grid.

## Worked example 327: grid-tied inverter

A 10 kW three-phase inverter feeds a 400 V line-to-line grid at unity power factor:

$$
I = \frac{10\,000}{\sqrt{3}\cdot400\cdot1} = 14.4\ \text{A}
$$

At 97% efficiency, the input power is $10/0.97 = 10.31\ \text{kW}$, and the loss is $0.31\ \text{kW}$.

## Motor torque and speed

Mechanical power and torque relate through the shaft speed $\omega$ in rad/s:

$$
P_{mech} = T\omega, \qquad \omega = \frac{2\pi n}{60}
$$

where $n$ is the speed in rpm.

For a permanent-magnet synchronous motor with $p$ pole pairs, flux linkage $\psi_f$, and quadrature current $i_q$ in a field-oriented frame, the torque is

$$
T = \frac{3}{2}\,p\,\psi_f\, i_q
$$

The electrical frequency that the inverter must produce is

$$
f_e = \frac{p\,n}{60}
$$

## Worked example 328: motor sizing

A 5 kW motor runs at 1500 rpm.

- Angular speed: $\omega = 2\pi\cdot1500/60 = 157.1\ \text{rad/s}$.
- Torque: $T = 5000/157.1 = 31.8\ \text{N·m}$.

A 4-pole-pair machine at 1500 rpm needs an electrical frequency of $f_e = 4\cdot1500/60 = 100\ \text{Hz}$.

## Practice problems

**Problem 1.** A single-phase grid-tied inverter delivers $5\ \text{kW}$ into a $230\ \text{V}$ grid at unity power factor. Find the output current.

??? success "Solution"
    $I = 5000/230 = 21.7\ \text{A}$.

**Problem 2.** A $7.5\ \text{kW}$ motor runs at $3000\ \text{rpm}$. Find the shaft torque.

??? success "Solution"
    $\omega = 2\pi\cdot3000/60 = 314.2\ \text{rad/s}$.

    $T = 7500/314.2 = 23.9\ \text{N·m}$.

**Problem 3.** A six-pole motor (three pole pairs) runs at $1200\ \text{rpm}$. Find the electrical frequency.

??? success "Solution"
    $f_e = 3\cdot1200/60 = 60\ \text{Hz}$.

    The inverter must output $60\ \text{Hz}$ to hold this speed.

**Problem 4.** A PMSM has $p = 4$, $\psi_f = 0.1\ \text{Wb}$, and $i_q = 10\ \text{A}$. Find the torque. Then explain why the torque is proportional to $i_q$ in this frame.

??? success "Solution"
    $T = 1.5\cdot4\cdot0.1\cdot10 = 6\ \text{N·m}$.

    In the field-oriented (d-q) frame, the magnet flux lies on the d axis. The current component $i_q$ lies perpendicular to the flux, so it produces the maximum torque per ampere. Setting $i_d = 0$ is the usual strategy for surface-mount PMSMs, which have no reluctance torque.

**Problem 5.** A 10 kW inverter has a measured efficiency of $97\%$ at full load. The grid voltage is $400\ \text{V}$ line-to-line. Find the output current and the heat the inverter must reject at full load.

??? success "Solution"
    Output current at unity power factor: $I = 10\,000/(\sqrt{3}\cdot400) = 14.4\ \text{A}$.

    Loss: $10\,000(1/0.97 - 1) \approx 309\ \text{W}$. The heat must leave through the heatsink or cooling loop, so the thermal design from Level 6 applies directly.

## Checkpoint

Explain perturb-and-observe tracking in terms of $dP/dV$. Size an inverter's output current from its power, grid voltage, and power factor, and relate torque, speed, and electrical frequency for a motor.
