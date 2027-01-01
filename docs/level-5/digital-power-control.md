# Digital power control

A digital controller replaces the analog compensator with code running on a microcontroller, DSP, or FPGA. It gives flexibility, telemetry, and adaptive features, and it brings its own limits: sampling delay, quantization, and computation time. This page covers those limits and the control methods built on them.

## Architecture

**Worked example 197.** A loop at $500\ \text{kHz}$ with $0.2\ \mu\text{s}$ of sampling and $0.8\ \mu\text{s}$ of computation has a delay of $1.0\ \mu\text{s}$, half a switching period. At $f_c = 50\ \text{kHz}$ the phase lag is $360\cdot50\times10^{3}\cdot1\times10^{-6} = 18^\circ$.

A digital power loop has four parts:

1. **Sampling:** an ADC measures the output voltage or inductor current.
2. **Computation:** a control law computes the duty cycle from the error.
3. **PWM update:** the new duty cycle is written to the timer.
4. **Delay:** the loop's total delay is the sum of sampling, computation, and PWM-update delays.

The delay is the main constraint. As [Small-signal models and compensation](small-signal-and-compensation.md) shows, delay adds phase lag at crossover.

## ADC sampling and quantization

An $N$-bit ADC with reference $V_{ref}$ has a least significant bit (LSB) of

$$
\text{LSB} = \frac{V_{ref}}{2^N}
$$

**Worked example 198.** A 12-bit ADC with a 3.3 V reference has $\text{LSB} = 3.3/4096 = 0.806\ \text{mV}$. A regulated output of 5 V measured through a divider with a ratio of 0.5 has its resolution multiplied by 2, so the output resolution is $1.6\ \text{mV}$. A loop that regulates tighter than about 2 LSB cannot see its own error.

Sampling should happen at a well-defined point in the switching period. Sampling at the peak of the switching ripple or during a switching edge adds noise. Many digital controllers sample at the middle of the on time or at the valley, aligned with the PWM.

## Digital PWM resolution

A timer counts a clock $f_{clk}$ each switching period. The number of counts per period is $f_{clk}/f_{sw}$, and the duty-cycle resolution is set by it:

**Worked example 199.** A 200 MHz timer with $f_{sw} = 500\ \text{kHz}$ has $200\,000\,000/500\,000 = 400$ counts per period. Duty-cycle resolution is about $\log_2 400 = 8.6$ bits. If the loop needs finer control, raise the clock, raise the switching frequency's count, or use a high-resolution PWM with sub-count dithering.

## Sampling delay and computation delay

**Worked example 550.** A loop with $0.6\ \mu\text{s}$ of computation, $0.2\ \mu\text{s}$ of sampling, and a $1\ \mu\text{s}$ PWM update has a total delay of $1.8\ \mu\text{s}$. At $f_c = 40\ \text{kHz}$ the lag is $360\cdot40\times10^{3}\cdot1.8\times10^{-6} = 26^\circ$, which comes straight out of the phase margin.

The loop delay sets the phase lag at crossover, as derived in [Small-signal models and compensation](small-signal-and-compensation.md):

$$
\phi_{delay} = 360^\circ\cdot f_c\cdot T_d
$$

A common digital-loop budget is one to one and a half switching periods of delay. For a 500 kHz converter with a 2 µs delay and crossover at 50 kHz, the lag is 36°.

## Fixed-point arithmetic

**Worked example 501.** In Q1.15 format a 16-bit signed integer represents values from $-1$ to just below $+1$, with a step of $2^{-15} = 3.05\times10^{-5}$. A product of two Q1.15 numbers needs a 32-bit intermediate, which is shifted right by 15 to return to Q1.15. A loop gain that pushes a product past $+1$ saturates, so the scaling of each variable must keep every intermediate in range.

Many microcontrollers and DSPs do not have fast floating-point units. Fixed-point arithmetic stores values as integers with an implied scale. In a Q1.15 format, a 16-bit signed integer represents values in $[-1, 1)$ with a step of $2^{-15} \approx 3.05\times10^{-5}$.

Choose the format so that the largest intermediate value fits, and check for overflow in multiplications, which need a wider accumulator.

## Digital compensators and discrete PID

A digital compensator is a difference equation. A discrete PI controller is

$$
u[k] = u[k-1] + K_p\left(e[k] - e[k-1]\right) + K_i T_s\, e[k]
$$

where $e[k]$ is the error, $u[k]$ is the control output, and $T_s$ is the control sample period. Convert an analog compensator to a digital one with a bilinear (Tustin) or similar transform, then check the discrete loop's crossover and phase margin. The transform shifts the response, so the digital design must be verified against its discrete model.

**Worked example 200.** A discrete integrator $u[k] = u[k-1] + K_i T_s e[k]$ with $K_i = 1000\ \text{s}^{-1}$ and $T_s = 2\ \mu\text{s}$ adds $0.002$ to the output per unit error per sample. The gain rises by $K_i T_s$ per sample, so a loop gain must be checked against the sample rate, not only against the analog design.

## Interrupt-driven control and real-time scheduling

A control loop runs in an interrupt that fires at the PWM rate. Its execution time must fit within the period with margin, and all other tasks, such as communication or telemetry, must run at lower priority or in a background loop. A control interrupt that overruns its period causes missed samples and unstable behavior.

**Worked example 201.** At $f_{sw} = 500\ \text{kHz}$, the control period is $2\ \mu\text{s}$. If the control law takes $1.2\ \mu\text{s}$, the CPU has $0.8\ \mu\text{s}$ per period for everything else, and the load is $60\%$. Keep this load well under $100\%$ to leave room for interrupt latency.

## Digital current-mode and voltage-mode control

**Worked example 202.** A digital current loop inside a digital voltage loop adds both delays. If each loop has the $18^\circ$ lag from worked example 197 at $50\ \text{kHz}$, the outer loop has $36^\circ$ less phase than its analog counterpart, which must come from the compensator.

Digital voltage-mode control uses one loop on the output voltage. Digital current-mode control adds an inner current loop, the same as analog current mode, and the inner loop's delay adds to the total.

## Adaptive control

**Worked example 203.** An estimator updates an inductance estimate from the prediction error. For a nominal $10\ \mu\text{H}$, the estimate is bounded to $\pm20\%$, between $8$ and $12\ \mu\text{H}$. An estimate of $13\ \mu\text{H}$ hits the bound, so the controller stops adapting and raises a fault instead of trusting a drifted model.

Adaptive control updates its parameters from measurement. It can track a changing load, a drifting inductance, or a capacitor's aging. Its risk is instability if the parameter estimate is wrong, so bound the parameter range and check stability over the full range.

## Model predictive control

**Worked example 204.** The model predicts $4.6\ \text{V}$ for one switch state and $5.3\ \text{V}$ for the other, with a reference of $5.0\ \text{V}$. The tracking costs $(e)^2$ are $0.16$ and $0.09$, so the controller applies the second state. If a switching-count penalty were added to the cost, the choice could change when the two costs are close.

Model predictive control (MPC) predicts the converter's behavior over a short horizon for each possible switch state, and picks the state that minimizes a cost function. Its cost usually combines tracking error and switching count. MPC handles constraints directly, but it needs an accurate model and enough computation to run each prediction within one sample.

## State observers

A state observer estimates internal states that the sensors do not measure, such as the inductor current, from the measured output voltage and the model. A Luenberger observer has the form

$$
\dot{\hat{\mathbf{x}}} = A\hat{\mathbf{x}} + B u + L_o\left(y - \hat y\right)
$$

where $L_o$ sets how fast the estimate converges. Observers let a design drop a current sensor, at the cost of model dependence.

## Fault detection

**Worked example 205.** A $5\ \text{V}$ reference ADC channel has a plausibility window of $\pm0.1\ \text{V}$. A reading of $4.98\ \text{V}$ passes, and $5.4\ \text{V}$ fails and raises a fault. A stuck sensor shows as a value that does not change over $N$ samples. At $1\ \text{kHz}$ sampling with $N = 100$, a stuck channel is detected within $0.1\ \text{s}$.

Digital control can detect faults from the measured signals. Examples include overcurrent trends, output voltage that does not track the reference, and an ADC reading that is stuck or out of range. A fault detector should be tested with injected faults, not only with normal operation.

## Telemetry and firmware validation

**Worked example 206.** A control interrupt with a $2\ \mu\text{s}$ period and a measured worst-case jitter of $0.1\ \mu\text{s}$ has jitter at $0.1/2 = 5\%$ of the period. Validate the worst-case latency measured on the target processor, not the nominal figure from the datasheet.

Telemetry reports voltages, currents, temperatures, and fault counts over a communication link. Log them at a rate that fits the interface, and keep the most recent fault history in non-volatile memory.

Firmware validation tests the code against its requirements: timing on the target hardware, behavior at limits, fault injection, and regression after each change. Run the control code in simulation before it runs on hardware, and measure the real interrupt timing on the target.

## Microcontroller-based, DSP-based, and FPGA-based control

**Worked example 207.** A $500\ \text{kHz}$ loop has a $2\ \mu\text{s}$ period. A $100\ \text{MHz}$ microcontroller executes $200$ cycles in that period, and a $200\ \text{MHz}$ DSP executes $400$. A control law of $300$ cycles fits the DSP with room for other tasks, but not the microcontroller.

A microcontroller (MCU) is the simplest platform. It has a general CPU, timers, and ADCs, and it suits moderate-rate loops at low cost. A digital signal processor (DSP) adds hardware multiply-accumulate units and fast ADCs, which suit high-rate control loops. An FPGA runs the control logic in parallel hardware, which gives the lowest and most predictable latency, at the cost of a harder design and verification task.

The choice follows the control rate and the latency budget. A loop at 500 kHz with a 1 µs computation budget usually needs a DSP or an FPGA, while a slow outer loop such as a battery management loop runs well on an MCU.

## Practice problems

**Problem 1.** A 10-bit ADC with a 5 V reference measures a current sense signal. Find the LSB. Then find the LSB in amperes for a $0.01\ \Omega$ shunt with a 50 V/V amplifier.

??? success "Solution"
    LSB: $5/1024 = 4.88\ \text{mV}$.

    Input-referred: $4.88\ \text{mV}/50 = 97.7\ \mu\text{V}$ across the shunt. Current: $97.7\times10^{-6}/0.01 = 9.8\ \text{mA}$ per LSB.

**Problem 2.** A 250 MHz timer drives a 400 kHz converter. Find the counts per period and the duty-cycle resolution in bits.

??? success "Solution"
    $250\times10^6/400\times10^3 = 625$ counts. $\log_2 625 = 9.3$ bits.

**Problem 3.** A digital loop at $f_{sw} = 300\ \text{kHz}$ has a delay of $1\ T_s$. Find the phase lag at crossover $f_c = 30\ \text{kHz}$.

??? success "Solution"
    $T_s = 3.33\ \mu\text{s}$. $\phi = 360\cdot30\times10^3\cdot3.33\times10^{-6} = 36^\circ$.

**Problem 4.** A 2 µs control period runs a control law of $1.5\ \mu\text{s}$ plus $0.3\ \mu\text{s}$ of interrupt overhead. Find the CPU load and decide whether the design is acceptable.

??? success "Solution"
    Load: $(1.5 + 0.3)/2 = 90\%$.

    Ninety percent leaves little room for telemetry, fault checks, and jitter. Reduce the control law cost, or lower the control rate, before you accept it.

## Checkpoint

Compute the ADC resolution and PWM resolution for a design, estimate the loop delay and its phase lag, and explain how an observer replaces a measured state.
