# Motor drives and industrial power

A motor drive converts DC or AC into controlled voltage and frequency for a motor. It sets torque, speed, and position, and it must do so with good efficiency, fast response, and safe behavior. This page covers the drive types and the control methods that make them work.

## Motor types

**Worked example 306.** A $4$-pole induction motor on a $50\ \text{Hz}$ supply has a synchronous speed of $n_s = 120\cdot50/4 = 1500\ \text{rpm}$. At $1440\ \text{rpm}$ its slip is $(1500 - 1440)/1500 = 4\%$.

| Motor | Rotor | Typical drive |
|---|---|---|
| DC (brushed) | Wound or permanent-magnet rotor with brushes | Chopper or H-bridge |
| BLDC (brushless DC) | Permanent magnet, trapezoidal back-EMF | Six-step inverter with position sensing |
| PMSM | Permanent magnet, sinusoidal back-EMF | FOC inverter |
| Induction | Squirrel-cage or wound rotor | Variable-frequency drive with V/f or FOC |

## DC motor drives

**Worked example 307.** A $24\ \text{V}$ brushed DC motor with armature resistance $0.5\ \Omega$ draws $10\ \text{A}$. Its back-EMF is $E = V - IR = 24 - 5 = 19\ \text{V}$. A higher speed raises $E$ and lowers the current at the same voltage, which is why the current falls as the motor speeds up.

A DC motor's torque is proportional to armature current, and its speed depends on the voltage. A chopper sets the average armature voltage with PWM. Speed regulation uses a current loop inside a speed loop, so current limit protects the motor and the drive during acceleration.

## BLDC drives

**Worked example 308.** A four-pole-pair BLDC motor at $3000\ \text{rpm}$ has an electrical frequency of $4\cdot3000/60 = 200\ \text{Hz}$. Each electrical cycle has six commutation steps, so the inverter commutates $1200$ times per second.

A BLDC motor is commutated electronically. A six-step inverter energizes two phases at a time, using rotor position from Hall sensors or an encoder. Six-step drives are simple and efficient, but they produce torque ripple.

## PMSM and field-oriented control

A PMSM with sinusoidal back-EMF runs under field-oriented control (FOC). FOC transforms the three phase currents into two rotating components: $i_d$, aligned with the rotor flux, and $i_q$, perpendicular to it. Torque depends on $i_q$, as derived in [Solar, grid, and motor drives](solar-grid-motor.md):

$$
T = \frac{3}{2}\,p\,\psi_f\, i_q
$$

Setting $i_d = 0$ is the usual strategy for surface-mount PMSMs. The controller runs a fast current loop on $i_d$ and $i_q$, and a slower speed or position loop outside it.

The transform steps are:

1. **Clarke transform:** converts $(i_a, i_b, i_c)$ into a two-axis stationary frame $(i_\alpha, i_\beta)$.
2. **Park transform:** rotates the stationary frame with the rotor angle $\theta$ into the $(i_d, i_q)$ frame.

Both steps need an accurate rotor angle, which comes from a sensor or an observer.

**Worked example 309.** A PMSM with $p = 4$, $\psi_f = 0.1\ \text{Wb}$, and $i_q = 10\ \text{A}$ produces $T = 1.5\cdot4\cdot0.1\cdot10 = 6\ \text{N·m}$. Raising $i_q$ to $20\ \text{A}$ doubles the torque, as long as the current stays within the inverter and motor limits.

## Induction motor drives

An induction motor's rotor turns slightly slower than its synchronous speed, which depends on the supply frequency:

$$
n_s = \frac{120\,f}{p_{poles}}
$$

where $p_{poles}$ is the number of poles. The slip is $s = (n_s - n)/n_s$.

**Worked example 310.** A 4-pole induction motor on a $60\ \text{Hz}$ supply has $n_s = 120\cdot60/4 = 1800\ \text{rpm}$. At $n = 1750\ \text{rpm}$, the slip is $s = 50/1800 = 2.8\%$.

A variable-frequency drive (VFD) with constant volts-per-hertz control keeps the flux near constant. Its voltage follows $V/f = \text{const}$ below base speed, so a motor rated $400\ \text{V}$ at $50\ \text{Hz}$ runs at $240\ \text{V}$ at $30\ \text{Hz}$. FOC gives better low-speed torque and dynamic response.

## Direct torque control

**Worked example 311.** A DTC comparator uses a torque band of $\pm0.05\ \text{pu}$ and a flux band of $\pm0.02\ \text{pu}$. A $0.1\ \text{pu}$ torque error crosses its band and selects an inverter state immediately, with no PWM carrier. The switching frequency then depends on the bands and the speed, so it varies across the operating range.

Direct torque control (DTC) selects inverter switching states directly from hysteresis comparators on torque and flux, without a current loop or a PWM carrier. It responds quickly to torque commands, but its switching frequency varies, which makes EMI and acoustic noise harder to control.

## Current regulation

**Worked example 533.** A $100\ \text{V}$ voltage across a $10\ \text{mH}$ winding ramps its current at $di/dt = V/L = 100/0.01 = 10\,000\ \text{A/s}$, or $10\ \text{A}$ per millisecond. The current loop must act well within a millisecond to hold the reference, which sets its minimum bandwidth.

Current regulation is the inner loop of every motor drive. It holds the phase or $d$-$q$ currents at their reference, with a bandwidth well above the speed loop. A fast current loop gives the torque response, and its limit protects the inverter and the motor.

## Sensorless control

**Worked example 312.** A PMSM with back-EMF constant $K_e = 0.05\ \text{V·s/rad}$ at $1000\ \text{rpm}$ ($\omega = 104.7\ \text{rad/s}$) has a back-EMF magnitude of $E = 0.05\cdot104.7 = 5.2\ \text{V}$. An observer estimates position from this voltage. At very low speed the back-EMF is too small to measure reliably, so the drive uses a different starting method.

A sensorless drive estimates the rotor angle from the motor's electrical signals, using back-EMF or a model-based observer. Back-EMF is proportional to speed, so it vanishes at standstill. Sensorless drives therefore need a different method at low speed, such as high-frequency injection, and they usually use an encoder or Hall sensors for starting.

## Encoder feedback

**Worked example 532.** A $4096$-count encoder at $1500\ \text{rpm}$ produces $4096\cdot(1500/60) = 102\,400$ counts per second. Velocity is estimated by counting over a fixed window: counting over $1\ \text{ms}$ gives about $102$ counts, and the count's quantization error limits the speed resolution at low speed.

An encoder gives the rotor position with a resolution set by its pulses per revolution (PPR). A quadrature encoder counts each edge of two channels, which gives four counts per pulse.

**Worked example 313.** A $1024\ \text{PPR}$ quadrature encoder gives $4096$ counts per revolution. Its angular resolution is $360/4096 = 0.088^\circ$.

## Speed and torque regulation

The speed loop is a PI controller on speed error, and its output is the torque reference. **Worked example 504.** With a proportional gain of $0.5\ \text{A per rpm}$ and a speed error of $50\ \text{rpm}$, the proportional part gives a current reference of $25\ \text{A}$. The integral term then removes the remaining steady error, and the torque limit caps the output if the error stays large.

Speed regulation runs a PI controller on speed error, and its output sets the torque (or $i_q$) reference. The torque limit protects the drive, and the speed loop bandwidth should be well below the current loop bandwidth, so the two loops do not interact.

## Regenerative drives

When a motor slows, its kinetic energy flows back through the inverter. A regenerative drive returns that energy to the supply, or dumps it into a braking resistor. Returning it to the supply needs an active front end.

**Worked example 314.** A rotor with $J = 0.05\ \text{kg·m}^2$ spins at $1500\ \text{rpm}$ ($\omega = 157\ \text{rad/s}$). Its stored energy is

$$
E = \tfrac{1}{2}J\omega^2 = 0.5\cdot0.05\cdot157^2 \approx 617\ \text{J}
$$

Stopping this rotor must return or dissipate $617\ \text{J}$, which a braking resistor or an active front end must handle.

## Servo drives

**Worked example 315.** A servo with a $4096$-count encoder and a $10{:}1$ gearbox resolves $4096\cdot10 = 40\,960$ counts per output revolution, or $360/40\,960 = 0.0088^\circ$ at the load. The gearbox's backlash, not the encoder, then limits the real positioning accuracy.

A servo drive holds position precisely, with a position loop outside the speed loop and the current loop. Its bandwidth depends on the motor inertia, the load, and the encoder resolution. Servo drives are common in machine tools and robotics.

## Industrial power converters and active front ends

**Worked example 316.** An active front end on a $400\ \text{V}$ line-to-line grid supplying a $200\ \text{kW}$ drive at unity power factor draws $I = 200\,000/(\sqrt{3}\cdot400) = 289\ \text{A}$ per phase. Its current rating, not only its power rating, sets the size of the line filter and the semiconductors.

An active front end (AFE) is a bidirectional rectifier that draws sinusoidal current from the grid and supplies a DC bus. Drives with an AFE can regenerate energy to the grid and keep harmonics low. The AFE's design follows the PFC and three-phase rectifier methods in [AC-DC rectifiers and PFC](../level-3/ac-dc-rectifiers-pfc.md).

## Practice problems

**Problem 1.** A 6-pole induction motor runs on a $50\ \text{Hz}$ supply and turns at $960\ \text{rpm}$. Find the slip.

??? success "Solution"
    $n_s = 120\cdot50/6 = 1000\ \text{rpm}$. Slip: $(1000 - 960)/1000 = 4\%$.

**Problem 2.** A 400 V, 50 Hz motor runs on a VFD at 40 Hz with constant V/f. Find the output voltage.

??? success "Solution"
    $V = 400\cdot40/50 = 320\ \text{V}$.

**Problem 3.** A PMSM with $p = 3$, $\psi_f = 0.08\ \text{Wb}$, and $i_q = 15\ \text{A}$ is driven at $1200\ \text{rpm}$. Find the torque and the electrical frequency.

??? success "Solution"
    $T = 1.5\cdot3\cdot0.08\cdot15 = 5.4\ \text{N·m}$.

    $f_e = 3\cdot1200/60 = 60\ \text{Hz}$.

**Problem 4.** A $2\ \text{kg·m}^2$ flywheel spins at $600\ \text{rpm}$. Find its stored energy. Then find the average braking power needed to stop it in $10\ \text{s}$.

??? success "Solution"
    $\omega = 2\pi\cdot600/60 = 62.8\ \text{rad/s}$. $E = 0.5\cdot2\cdot62.8^2 = 3948\ \text{J}$.

    Average power: $3948/10 = 395\ \text{W}$.

## Checkpoint

Relate torque, speed, and electrical frequency for a PMSM and an induction motor. Explain the Clarke and Park transforms and why $i_d = 0$ is common for a surface-mount PMSM. Size the energy a regenerative drive must return when a load stops.
