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

### Worked example 18: RL step response in the s-domain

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

### Worked example 19: gain at a frequency

A system has $G(s) = 100/(1 + s/\omega_c)$ with $\omega_c = 2\pi\cdot1000$ rad/s. At $f = 10$ kHz, which is ten times the corner frequency of $1$ kHz, the magnitude is $100/\sqrt{1 + 10^2} \approx 9.95$, or $20\log_{10}(9.95) \approx 19.96$ dB. The DC gain is $40$ dB, and the slope above the corner is $-20$ dB/decade. One decade above the corner drops the gain by 20 dB, which gives the same $20$ dB result.

## Roots, poles, and stability

**Worked example 495.** For the denominator $s^2 + 4s + 20$, the roots are $s = (-4 \pm \sqrt{16 - 80})/2 = -2 \pm j4$. Both have real part $-2 < 0$, so the system is stable, with a damped natural frequency of $4\ \text{rad/s}$ and a decay rate of $2\ \text{s}^{-1}$.

The poles of a transfer function are the roots of its denominator. A continuous-time linear system is stable when all poles have negative real parts. Poles near the imaginary axis mean slow decay or sustained oscillation. The root-locus plot shows how the poles move as a gain $K$ varies, which is how you see when a loop becomes unstable.

## State-space models

A linear system can be written as

$$
\dot{\mathbf{x}} = A\mathbf{x} + B\mathbf{u}, \qquad \mathbf{y} = C\mathbf{x} + D\mathbf{u}
$$

The eigenvalues of $A$ are the system poles. For a buck with state vector $\mathbf{x} = [i_L, v_C]^T$ and the ideal averaged model, the $A$ matrix has eigenvalues at the LC resonance and at the load damping, as derived in Level 1.

### Worked example 20: eigenvalues

For $A = \begin{bmatrix} 0 & 1 \\ -4 & -2 \end{bmatrix}$, the characteristic equation is $\lambda^2 + 2\lambda + 4 = 0$. The roots are $\lambda = -1 \pm j\sqrt{3}$. Both have negative real parts, so the system is stable. The natural frequency is $\sqrt{4} = 2\ \text{rad/s}$ and the damping ratio is $1/2$.

## Discrete-time systems

Digital controllers sample the converter and update the PWM at discrete instants $kT_s$. The z-transform replaces the Laplace variable, and $z = e^{sT_s}$ links the two. A discrete pole at $z_0$ is stable when $|z_0| < 1$. A simple discrete integrator that updates as $y[k] = y[k-1] + K e[k]$ has transfer function $K z/(z-1)$ in the z-domain.

The Nyquist frequency of the sampler is $f_s/2$. Content above it folds back and aliases. A sampling rate far above the loop crossover avoids distortion in the loop.

## Numerical and probabilistic tools

**Worked example 569.** A simulation step of $0.1\ \mu\text{s}$ resolves a $2\ \mu\text{s}$ switching period with $20$ points, which is enough to follow the edges. A step of $1\ \mu\text{s}$ gives only two points per period and misses the switching detail, so the step is chosen from the fastest event, not from the total run time.

Numerical integration (for example, the forward Euler or Runge-Kutta methods) is how circuit simulators solve switched models. Use a step small enough that several steps fall within a switching period.

Statistical tools appear in component tolerance stack-ups and reliability. A typical case is the root-sum-square of independent tolerances: $\Delta_{total} = \sqrt{\sum \Delta_i^2}$.

## Calculus and ordinary differential equations

**Worked example 496.** An RC circuit obeys $\dot v + v/\tau = V/\tau$ with $\tau = RC$. The integrating factor $e^{t/\tau}$ gives $\frac{d}{dt}\left(v\,e^{t/\tau}\right) = (V/\tau)\,e^{t/\tau}$, and integrating from $v(0) = 0$ yields $v(t) = V(1 - e^{-t/\tau})$. The method applies to any first-order linear equation with a constant coefficient.

A first-order linear ODE $y' + ay = f(t)$ has the solution $y(t) = e^{-at}\!\int e^{at}f(t)\,dt$, which is how the RL and RC responses in [Circuit transients](circuit-transients.md) are derived. Calculus also gives the averages and RMS values used throughout: the RMS of a waveform is the square root of the mean of its square, $\sqrt{\frac{1}{T}\int_0^T x^2\,dt}$.

## Linear algebra

**Worked example 503.** For $A = \begin{bmatrix}4 & 7\\2 & 6\end{bmatrix}$, $\det A = 24 - 14 = 10$ and $A^{-1} = \frac{1}{10}\begin{bmatrix}6 & -7\\-2 & 4\end{bmatrix}$. Check: $A A^{-1} = I$. A nonzero determinant means the system has a unique solution, which is the condition for the nodal equations to be solvable.

Nodal analysis, state-space models, and the least-squares fit of a measured transfer function all reduce to solving $A\mathbf{x} = \mathbf{b}$.

**Worked example 21.** Solve $\begin{bmatrix}2 & 1\\1 & 3\end{bmatrix}\mathbf{x} = \begin{bmatrix}5\\10\end{bmatrix}$. The determinant is $5$, so $\mathbf{x} = \tfrac{1}{5}\begin{bmatrix}3 & -1\\-1 & 2\end{bmatrix}\begin{bmatrix}5\\10\end{bmatrix} = \begin{bmatrix}1\\3\end{bmatrix}$. Check: $2 + 3 = 5$ and $1 + 9 = 10$.

## Complex numbers

**Worked example 538.** Euler's form gives $e^{j\pi/2} = j$, so multiplying by $j$ rotates a phasor by $90^\circ$. For $(3 + j4)(1 - j) = 3 - 3j + 4j + 4 = 7 + j$, the magnitudes multiply: $|7 + j| = \sqrt{50} = 5\sqrt{2}$, and $|3 + j4| = 5$ times $|1 - j| = \sqrt{2}$ gives the same value.

A phasor is a complex number. For $z = a + jb$, the magnitude is $|z| = \sqrt{a^2 + b^2}$, and the angle is $\arctan(b/a)$. Euler's form $e^{j\theta} = \cos\theta + j\sin\theta$ turns multiplication into rotation.

**Worked example 22.** For $z = 3 + j4$: $|z| = 5$ and the angle is $53.1^\circ$. Its impedance role is the same as in [Circuit analysis methods](circuit-theory-methods.md).

## Optimization

Many design choices minimize a sum of competing losses. A switching loss that rises with frequency and a magnetic loss that falls with it have a minimum between them.

**Worked example 23.** Take $P(f) = 0.5f + 20/f$, with $f$ in kHz, as a model of switching loss plus magnetic loss. Setting $dP/df = 0.5 - 20/f^2 = 0$ gives $f = \sqrt{40} = 6.3$ kHz. Check the minimum with the second derivative, which is positive.

## Probability and tolerance

Independent tolerances combine as a root-sum-square, not a straight sum. Worst-case stacking is a separate and more pessimistic check.

**Worked example 24.** A divider with components of $\pm5\%$ and $\pm3\%$ tolerance has an RSS tolerance of $\sqrt{5^2 + 3^2} = 5.8\%$ and a worst-case tolerance of $8\%$. Use the RSS value for typical yield and the worst case when a failure would be dangerous.

## Nonlinear dynamics

**Worked example 570.** The system $\dot x = -x^3$ has a stable origin. With $V = x^2/2$, $\dot V = x\dot x = -x^4 < 0$ for $x \neq 0$, so $V$ decreases along every trajectory. Starting from $x(0) = 2$, the state decays toward zero, though more slowly than a linear system because the restoring term weakens near the origin.

Converters with current-mode control, hysteresis, or a saturating inductor are nonlinear. Their small-signal model is valid only near the operating point. A subharmonic oscillation at duty cycles above $50\%$, covered in [Feedback control methods](../level-5/feedback-control-methods.md), is a nonlinear effect that a linear model cannot show.

## Numerical simulation

A circuit simulator solves the model in time steps. Choose a step size small enough to resolve the fastest time constant, a common rule being at least $20$ to $50$ steps per switching period for switched waveforms. Too large a step hides switching detail, and too small a step makes the run slow. Check the result by changing the step size and confirming that the answer does not move.

## Fourier transform and differential and integral calculus

The Fourier series covers periodic signals. The Fourier transform extends the idea to signals that are not periodic, by writing them as a continuous sum of sinusoids, $X(f) = \int x(t)e^{-j2\pi ft}\,dt$. Converter waveforms are periodic, so the series is the usual tool, and the transform is used for pulses and for transient spectra.

Differential and integral calculus underlie every result on this page: the derivative gives the slope in the inductor equation $v = L\,di/dt$, and the integral gives the charge $q = \int i\,dt$ that a capacitor stores.

## Nonlinear dynamical systems

**Worked example 25.** The discrete map $x_{n+1} = r\,x_n(1 - x_n)$ has a fixed point $x^* = 1 - 1/r$ with multiplier $2 - r$. At $r = 2.8$ the multiplier is $-0.8$, inside the unit circle, so the fixed point is stable. At $r = 3.2$ it is $-1.2$, outside the circle, and the orbit period-doubles. The same test, the multiplier against the unit circle, applies to a converter's sampled map.

A nonlinear system has behavior that a linear model misses. Examples in converters are subharmonic oscillation in current-mode control and the chaos-like bifurcations that appear in some digital loops at high gain. Analysis tools include phase portraits and simulation over the full operating range.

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
