# Measurement and metrology

A converter's specifications are only as good as the measurement that verifies them. This page covers how to measure current, voltage, switching energy, gate charge, reverse recovery, and loss accurately, and how to state the uncertainty of the result.

## Voltage measurement

A differential or isolated probe measures a voltage that floats above ground, such as a high-side switch node. A single-ended probe measuring a floating node picks up the common-mode voltage and gives a wrong reading.

**Probe loading.** The probe's input capacitance $C_p$ forms a low-pass filter with the source resistance $R_s$ of the circuit under test:

$$
f_{3dB} = \frac{1}{2\pi R_s C_p}
$$

**Worked example 407.** A node with $R_s = 1\ \text{k}\Omega$ measured with a probe of $C_p = 15\ \text{pF}$ has $f_{3dB} = 1/(2\pi\cdot10^3\cdot15\times10^{-12}) = 10.6\ \text{MHz}$. A fast edge with content above this frequency will be rounded by the probe itself. Use a low-capacitance probe or a lower-impedance point when the edge matters.

## Current measurement

**Shunt.** A precision shunt gives $V = IR$. Its error comes from its tolerance, its temperature coefficient, and its inductance at high frequency.

**Worked example 408.** A $10\ \text{m}\Omega$ shunt carries $10\ \text{A}$, giving $100\ \text{mV}$. A $0.1\%$ tolerance on $R$ gives $\pm0.1\%$ on the current, and a $50\ \text{ppm/°C}$ tempco adds $0.05\%$ per $10\ \text{°C}$. The inductance of a shunt, in the tens of nanohenries, adds a reading error at the switching frequency.

**Rogowski coil.** A Rogowski coil is an air-core coil that outputs a voltage proportional to the rate of change of current:

$$
v_{out} = M\frac{di}{dt}
$$

Its output needs an integrator to recover the current. **Worked example 409.** With $M = 50\ \text{nH}$ and $di/dt = 1\ \text{A/ns}$, the output is $50\times10^{-9}\cdot10^{9} = 50\ \text{V}$.

**Hall-effect and fluxgate sensors.** A Hall sensor measures field strength and works at DC, with limited bandwidth and accuracy. A fluxgate sensor measures DC and low-frequency current with high accuracy. Each has an offset that must be calibrated.

## Switching-energy measurement (double-pulse test)

The double-pulse test switches a device twice: a first pulse charges the inductor to the test current, and the second pulse measures the switching event. The switching energy is the integral of the product of voltage and current over the transition:

$$
E_{on} = \int v_{DS}(t)\, i_D(t)\, dt
$$

**Worked example 410.** A turn-on with $V_{DS}$ falling linearly from $400\ \text{V}$ to zero over $20\ \text{ns}$, while $i_D$ rises linearly to $10\ \text{A}$, gives $E \approx \tfrac{1}{2}\cdot400\cdot10\cdot20\times10^{-9} = 40\ \mu\text{J}$. The real waveforms overlap differently, so integrate the measured waveform, not the ideal ramp.

## Dynamic RDS(on)

A GaN or SiC device's $R_{DS(on)}$ can rise after it has been held in the off state at high voltage, because traps in the device fill and empty. The dynamic value can exceed the static datasheet value. Measure it after a defined off-state stress, and compare the ratio to the static value.

**Worked example 411.** A device rated at $50\ \text{m}\Omega$ measures $65\ \text{m}\Omega$ after a $400\ \text{V}$ off-state stress. The dynamic factor is $65/50 = 1.3$. Size the conduction loss with the dynamic value in the design.

## Gate-charge characterization

**Worked example 590.** A constant gate current of $1\ \text{A}$ maintained for $40\ \text{ns}$ delivers $Q_g = 40\ \text{nC}$. The measurement is taken at the drain voltage and current the application uses, because the gate charge changes with both.

Gate charge is the integral of the gate current over the drive interval:

$$
Q_g = \int i_g(t)\, dt
$$

**Worked example 412.** A constant gate current of $0.5\ \text{A}$ that lasts $60\ \text{ns}$ delivers $Q_g = 0.5\cdot60\times10^{-9} = 30\ \text{nC}$. Measure it at the gate voltage used in the application, because $Q_g$ depends on drain voltage and current.

## Reverse-recovery characterization

**Worked example 598.** A reverse-recovery current with a $5\ \text{A}$ peak that decays over $120\ \text{ns}$ in a triangular shape stores $Q_{rr} = \tfrac{1}{2}\cdot5\cdot120\times10^{-9} = 300\ \text{nC}$. The integral is taken over the full recovery, from the start of the reverse current until it returns to zero, not only the peak.

The reverse-recovery charge $Q_{rr}$ is the area under the reverse current. For a triangular recovery waveform with peak $I_{rr}$ and duration $t_{rr}$:

$$
Q_{rr} \approx \tfrac{1}{2}I_{rr}\, t_{rr}
$$

**Worked example 413.** With $I_{rr} = 5\ \text{A}$ and $t_{rr} = 100\ \text{ns}$, $Q_{rr} = 0.5\cdot5\cdot100\times10^{-9} = 250\ \text{nC}$.

## Wide-bandgap device characterization

Wide-bandgap devices switch at edges so fast that the measurement path dominates the result. Characterize them with a short probe loop, a current sensor sized for the edge, and a fixed gate resistor. Record the gate resistor, bus voltage, load current, and junction temperature with each switching-energy result, because changing any of them changes the energy.

WBG devices switch at high $dv/dt$ and $di/dt$, so the measurement system adds error. Keep the probe loop small, use a current probe with enough bandwidth, and deskew the channels. Compare measurements at the same gate resistor, bus voltage, and temperature, because each changes the result.

## Oscilloscope deskew and uncertainty

A two-channel measurement of power needs the voltage and current aligned in time. A timing skew $\Delta t$ between channels gives a power error at each edge. Deskew the channels with a fixture of known timing before a measurement.

Combine independent uncertainties as a root-sum-square:

$$
u_{total} = \sqrt{\sum u_i^2}
$$

**Worked example 414.** A voltage reading with $0.5\%$ uncertainty and a current reading with $1\%$ uncertainty give a power uncertainty of about $\sqrt{0.5^2+1^2}$ before the correlation term, about $1.1\%$ for the product.

## Power analyzer accuracy

**Worked example 415.** An analyzer specified at $\pm0.1\%$ of reading plus $\pm0.05\%$ of range, measuring $100\ \text{W}$ on a $1000\ \text{W}$ range, has an error of $0.1\%\cdot100 + 0.05\%\cdot1000 = 0.1 + 0.5 = 0.6\ \text{W}$. That is $0.6\%$ of the reading. A smaller range would cut the error at this reading.

A power analyzer's accuracy is typically stated as a percentage of reading plus a percentage of range. Check which of these applies at the operating point, because a small reading on a large range has a large relative error.

## Calorimetric loss measurement

The accuracy of a calorimetric measurement depends on how well the temperature rise is resolved. **Worked example 510.** A temperature rise of $0.5\ \text{K}$ read with a $0.01\ \text{K}$ resolution carries a $2\%$ uncertainty, since $0.01/0.5 = 2\%$. A longer flow, which raises the rise, or a better sensor reduces that uncertainty. Calibrate the calorimeter with a known heater before trusting its losses.

A calorimeter measures the heat a converter produces. For a liquid loop, the heat is $P = \dot m c_p \Delta T$.

**Worked example 416.** Water at $0.1\ \text{kg/s}$ with an outlet-inlet rise of $0.5\ \text{K}$ carries $P = 0.1\cdot4186\cdot0.5 = 209\ \text{W}$ of heat. A calorimeter measures total loss directly, without the error of summing individual loss terms.

## Frequency-response analyzers

A frequency-response analyzer sweeps its injection frequency on a logarithmic grid. **Worked example 509.** A sweep from $10\ \text{Hz}$ to $1\ \text{MHz}$ covers five decades. At $100$ points per decade it takes $500$ points, and each point needs enough cycles at its frequency to settle, so low frequencies take the longest.

A frequency-response analyzer injects a small sinusoid into the loop and measures the response at each frequency, giving the loop gain $T(j\omega)$ directly. Inject at a point where the loop is closed, keep the amplitude small enough to stay linear, and choose the injection point so that the measured loop is the true loop.

## Control-loop injection measurements

A small perturbation is injected at the control input, and the loop gain is the ratio of the returned signal to the injected one. **Worked example 508.** An injection of $10\ \text{mV}$ that returns as $50\ \text{mV}$ at the error node gives $|T| = 5$, or $20\log_{10}5 = 14\ \text{dB}$ of loop gain at that frequency. Repeat the measurement across the band to obtain crossover and phase margin.

Inject a perturbation at the control input, measure the output, and compute $T = -v_{meas}/v_{inj}$ for a voltage-mode loop. Check the measured phase margin against a model before you trust either one.

## Automated converter characterization

**Worked example 417.** A sweep of $5$ input voltages, $4$ load points, and $3$ temperatures is $5\cdot4\cdot3 = 60$ operating points. At $2$ minutes per point the sweep takes two hours, and every point is logged with its setup so that a later comparison is valid.

An automated test bench sweeps input voltage, load, and temperature, logs each operating point, and compares the result with the model. Automation removes operator error, but each run must record its setup, because a sweep with a changed probe or fixture is not comparable with one without it.

## Probe loading and measurement artifacts

**Worked example 565.** A $50\ \text{nH}$ probe ground lead with $10\ \text{pF}$ of probe capacitance rings at $f = 1/(2\pi\sqrt{50\times10^{-9}\cdot10\times10^{-12}}) = 225\ \text{MHz}$. A short ground spring moves the ring well above the frequencies of the edges being measured, which is why long ground leads distort fast measurements.

Three common artifacts:

- **Ground-lead inductance:** a long probe ground lead adds an inductance that rings with the probe capacitance. Use a short ground spring.
- **Probe loading:** the probe changes the circuit it measures, as in worked example 407.
- **Sampling and bandwidth:** a scope with a low bandwidth or slow sampling rate distorts fast edges.

## Differential and isolated voltage measurement

A differential probe reads the difference between two nodes. Its common-mode rejection ratio (CMRR) sets how much of the shared voltage leaks into the reading.

**Worked example 464.** A probe with a CMRR of $60\ \text{dB}$ (a ratio of $1000$) on a floating node with a $400\ \text{V}$ common-mode voltage shows an error of $400/1000 = 0.4\ \text{V}$. An isolated probe removes the common-mode path altogether.

## High-bandwidth current probes

A probe also adds a propagation delay and a skew relative to the voltage probe. The delay does not change the amplitude, but it shifts the current waveform in time, which changes the computed power at each edge. Measure the skew with a known fixture and correct it before computing switching energy.

A current probe's bandwidth sets the fastest edge it can resolve. The rule of thumb is $f_{BW} \approx 0.35/t_{rise}$.

**Worked example 465.** A current probe must resolve a $5\ \text{ns}$ rise, so it needs about $0.35/5\ \text{ns} = 70\ \text{MHz}$ of bandwidth.

## Rogowski coils

The integrator that recovers the current has a time constant $\tau = RC$. For the output to track a pulse of duration $t_p$ without drooping, $\tau$ must be much longer than $t_p$. **Worked example 506.** An integrator with $\tau = 10\ \text{ms}$ tracking a $20\ \mu\text{s}$ pulse loses only about $t_p/\tau = 0.2\%$ of the reading to droop, which is acceptable for a pulse measurement.

A Rogowski coil outputs $v = M\,di/dt$, so the current is recovered by integration: $i(t) = \frac{1}{M}\int v\,dt$. Its open core makes it suitable for high currents, and its output needs an integrator with a stable reference.

## Precision shunt measurement

At high frequency a shunt's own inductance adds an impedance that can exceed its resistance. **Worked example 507.** A $2\ \text{m}\Omega$ shunt with $10\ \text{nH}$ of self-inductance at $1\ \text{MHz}$ has reactance $X = 2\pi\cdot10^{6}\cdot10\times10^{-9} = 0.063\ \Omega$, about $31$ times its resistance. The shunt then measures the impedance of the path, not the current alone, so use a current sensor with a bandwidth suited to the frequency.

A shunt measures current as $V = IR$. Its accuracy depends on its tolerance, tempco, and inductance.

**Worked example 466.** A $2\ \text{m}\Omega$ shunt at $50\ \text{A}$ reads $100\ \text{mV}$. A $0.05\%$ tolerance on the resistance adds $0.05\%\cdot100\ \text{mV} = 0.05\ \text{mV}$ of reading error, before the temperature effect.

## Double-pulse testing

The test runs in four steps: the first pulse charges the inductor to the target current, the gate turns off and the freewheel path carries that current, the second pulse turns the device on while the current is measured, and the voltage and current are logged together. Deskew the channels first, and hold the gate resistor, bus voltage, and temperature fixed across runs, because each one changes $E_{on}$ and $E_{off}$.

Double-pulse testing applies two pulses. The first charges the inductor to the test current, and the second is the measured switching event.

**Worked example 467.** With $L = 100\ \mu\text{H}$ and $V = 400\ \text{V}$, the first pulse must last $t = LI/V = 100\times10^{-6}\cdot10/400 = 2.5\ \mu\text{s}$ to reach $10\ \text{A}$.

## Practice problems

**Problem 1.** A probe of $12\ \text{pF}$ measures a node with $2\ \text{k}\Omega$ source resistance. Find the $3\ \text{dB}$ frequency.

??? success "Solution"
    $f = 1/(2\pi\cdot2000\cdot12\times10^{-12}) = 6.6\ \text{MHz}$.

**Problem 2.** A Rogowski coil has $M = 20\ \text{nH}$ and sees $di/dt = 2\ \text{A/ns}$. Find the output voltage.

??? success "Solution"
    $v = 20\times10^{-9}\cdot2\times10^{9} = 40\ \text{V}$.

**Problem 3.** Energy is measured with a double-pulse test: $V_{DS}$ falls linearly from $600\ \text{V}$ to zero over $25\ \text{ns}$ while $i_D$ rises to $8\ \text{A}$. Estimate $E_{on}$.

??? success "Solution"
    $E \approx \tfrac{1}{2}\cdot600\cdot8\cdot25\times10^{-9} = 60\ \mu\text{J}$.

## Checkpoint

Choose a current sensor for a stated bandwidth and accuracy, compute the probe-loading corner for a measurement point, and combine the uncertainties of a power measurement.
