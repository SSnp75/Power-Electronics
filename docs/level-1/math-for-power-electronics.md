# Mathematics for power electronics

Power electronics uses a small set of mathematical tools over and over. This page covers the ones you need most: Fourier series for waveforms, Laplace transforms for linear dynamics, transfer functions and frequency response, state-space models, and discrete-time models for digital control.

## Fourier series

Any periodic waveform $x(t)$ with period $T$ and fundamental angular frequency $\omega = 2\pi/T$ can be written as

$$
x(t) = a_0 + \sum_{n=1}^{\infty}\left[a_n\cos(n\omega t) + b_n\sin(n\omega t)\right]
$$

The coefficients are

$$
a_0 = \frac{1}{T}\int_0^T x(t)\,dt, \qquad a_n = \frac{2}{T}\int_0^T x(t)\cos(n\omega t)\,dt, \qquad b_n = \frac{2}{T}\int_0^T x(t)\sin(n\omega t)\,dt
$$

A switched voltage is a square wave. A symmetric square wave of amplitude $\pm V$ has only odd harmonics:

$$
v(t) = \frac{4V}{\pi}\sum_{n\ \text{odd}}\frac{\sin(n\omega t)}{n}
$$

The RMS value of a periodic waveform is $X_{rms} = \sqrt{\sum_n X_n^2}$, where $X_n$ is the RMS value of harmonic $n$. This relation gives the RMS current in a converter, which sets conduction loss.

## Laplace transforms

The Laplace transform converts a linear differential equation with constant coefficients into an algebraic equation in $s$. Use the standard pairs:

| $f(t)$ | $F(s)$ |
|---|---|
| $1$ (unit step) | $1/s$ |
| $e^{-at}$ | $1/(s+a)$ |
| $\sin(\omega t)$ | $\omega/(s^2+\omega^2)$ |
| $f'(t)$ (zero initial value) | $sF(s)$ |

### Worked example 1: RL step response in the s-domain

For a series RL circuit with input $V/s$ (a step):

$$
I(s) = \frac{V}{s\,(R + sL)} = \frac{V}{R}\left(\frac{1}{s} - \frac{1}{s + R/L}\right)
$$

Inverting gives $i(t) = (V/R)(1 - e^{-Rt/L})$, which matches the time-domain result from Level 1.

## Transfer functions and frequency response

A transfer function $G(s) = Y(s)/X(s)$ describes a linear system with zero initial conditions. Substitute $s = j\omega$ to get the frequency response. Express the gain and phase as

$$
|G(j\omega)|_{dB} = 20\log_{10}|G(j\omega)|, \qquad \angle G(j\omega)
$$

Bode plots show these two quantities on logarithmic frequency axes. Each real pole adds a slope of $-20$ dB/decade, and each real zero adds $+20$ dB/decade. A first-order low-pass with corner $\omega_c$ is

$$
G(s) = \frac{1}{1 + s/\omega_c}
$$

At $\omega = \omega_c$ the gain is $-3$ dB and the phase is $-45^\circ$.

### Worked example 2: gain at a frequency

A system has $G(s) = 100/(1 + s/\omega_c)$ with $\omega_c = 2\pi\cdot1000$ rad/s. At $f = 10$ kHz, which is ten times the corner frequency of $1$ kHz, the magnitude is $100/\sqrt{1 + 10^2} \approx 9.95$, or $20\log_{10}(9.95) \approx 19.96$ dB. The DC gain is $40$ dB, and the slope above the corner is $-20$ dB/decade. One decade above the corner drops the gain by 20 dB, which gives the same $20$ dB result.

## Roots, poles, and stability

The poles of a transfer function are the roots of its denominator. A continuous-time linear system is stable when all poles have negative real parts. Poles near the imaginary axis mean slow decay or sustained oscillation. The root-locus plot shows how the poles move as a gain $K$ varies, which is how you see when a loop becomes unstable.

## State-space models

A linear system can be written as

$$
\dot{\mathbf{x}} = A\mathbf{x} + B\mathbf{u}, \qquad \mathbf{y} = C\mathbf{x} + D\mathbf{u}
$$

The eigenvalues of $A$ are the system poles. For a buck with state vector $\mathbf{x} = [i_L, v_C]^T$ and the ideal averaged model, the $A$ matrix has eigenvalues at the LC resonance and at the load damping, as derived in Level 1.

### Worked example 3: eigenvalues

For $A = \begin{bmatrix} 0 & 1 \\ -4 & -2 \end{bmatrix}$, the characteristic equation is $\lambda^2 + 2\lambda + 4 = 0$. The roots are $\lambda = -1 \pm j\sqrt{3}$. Both have negative real parts, so the system is stable. The natural frequency is $\sqrt{4} = 2\ \text{rad/s}$ and the damping ratio is $1/2$.

## Discrete-time systems

Digital controllers sample the converter and update the PWM at discrete instants $kT_s$. The z-transform replaces the Laplace variable, and $z = e^{sT_s}$ links the two. A discrete pole at $z_0$ is stable when $|z_0| < 1$. A simple discrete integrator that updates as $y[k] = y[k-1] + K e[k]$ has transfer function $K z/(z-1)$ in the z-domain.

The Nyquist frequency of the sampler is $f_s/2$. Content above it folds back and aliases. A sampling rate far above the loop crossover avoids distortion in the loop.

## Numerical and probabilistic tools

Numerical integration (for example, the forward Euler or Runge-Kutta methods) is how circuit simulators solve switched models. Use a step small enough that several steps fall within a switching period.

Statistical tools appear in component tolerance stack-ups and reliability. A typical case is the root-sum-square of independent tolerances: $\Delta_{total} = \sqrt{\sum \Delta_i^2}$.

## Practice problems

**Problem 1.** Find the RMS value of a $\pm 10\ \text{V}$ square wave, and the ratio of its third-harmonic amplitude to the fundamental.

??? success "Solution"
    A square wave of amplitude $\pm V$ has RMS value $V$ (its magnitude is $V$ for all time). So the RMS value is $10\ \text{V}$.

    From the series, the fundamental amplitude is $4V/\pi = 12.73\ \text{V}$, and the third harmonic amplitude is $4V/(3\pi) = 4.24\ \text{V}$. The ratio is $1/3$.

**Problem 2.** A transfer function is $G(s) = 1/(s^2 + 0.2s + 4)$. Find the natural frequency, the damping ratio, and whether the poles are real.

??? success "Solution"
    Compare with $s^2 + 2\zeta\omega_n s + \omega_n^2$. Here $\omega_n = 2\ \text{rad/s}$ and $2\zeta\omega_n = 0.2$, so $\zeta = 0.05$.

    Because $\zeta < 1$, the poles are complex: $s = -0.1 \pm j1.99$.

**Problem 3.** A first-order low-pass has a corner at $1\ \text{kHz}$. Find its gain and phase at $10\ \text{kHz}$.

??? success "Solution"
    Ratio $f/f_c = 10$. Magnitude: $1/\sqrt{1 + 100} = 0.0995$, which is $-20.0$ dB.

    Phase: $-\arctan(10) = -84.3^\circ$.

**Problem 4.** A digital controller samples at $100\ \text{kHz}$. What is the highest frequency it can represent without aliasing? If the loop crossover is $10\ \text{kHz}$, is the sampling rate adequate?

??? success "Solution"
    The Nyquist frequency is $f_s/2 = 50\ \text{kHz}$.

    A $10\ \text{kHz}$ crossover is a fifth of the Nyquist frequency, well within the range. A common rule keeps crossover at $f_{sw}/5$ to $f_{sw}/10$, which this sampling rate also meets.

## Checkpoint

Compute the harmonics of a square wave, find the poles of a second-order system from its transfer function, and state the stability condition for a discrete pole.
