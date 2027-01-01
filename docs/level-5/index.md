# Level 5: Modeling, feedback, and digital control

Level 5 gives you the tools to predict how a converter responds to a change in its control input, and to design a loop that stays stable.

## Topics

- [Converter modeling and stability](modeling-and-stability.md): state-space averaging, small-signal linearization, duty-to-output and line-to-output functions, input and output impedance, right-half-plane zeros, sampled-data effects, and impedance-based stability.
- [Small-signal models and compensation](small-signal-and-compensation.md): control-to-output transfer functions, loop gain, phase margin, compensation, and the delay introduced by digital control.
- [Feedback control methods](feedback-control-methods.md): voltage-mode, peak, average, and valley current-mode control, hysteretic control, PID, Type I to III compensators, feedforward, and cascaded loops.
- [Digital power control](digital-power-control.md): ADC and PWM resolution, fixed-point arithmetic, digital compensators, interrupt timing, MPC, observers, and firmware validation.

## Mastery checkpoint

- Develop a small-signal converter model from the averaged equations.
- Design a compensation network for a target crossover frequency and phase margin.
- Apply slope compensation to a peak current-mode loop.
- Verify stability by simulation and measurement of the loop.
