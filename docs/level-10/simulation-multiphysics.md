# Advanced simulation and multiphysics modeling

A converter involves electrical, thermal, magnetic, mechanical, and electromagnetic behavior, and each needs a model at the right level of detail. This page covers the choice between switching and averaged simulation, behavioral and compact device models, finite-element and field simulation, thermal and mechanical simulation, real-time and hardware-in-the-loop testing, and the correlation of models with hardware.

## SPICE modeling and switching versus averaged simulation

A switching simulation resolves every edge, so it shows ringing, loss, and EMI, but it must take time steps small enough to resolve the fastest edge. An averaged simulation replaces each switching period with its mean, so it runs far faster but cannot show switching detail.

**Worked example 87.** A switching simulation with a $40\ \text{ns}$ step over $50\ \text{ms}$ needs $50\times10^{-3}/40\times10^{-9} = 1.25$ million steps. An averaged model with a $10\ \mu\text{s}$ step over the same $50\ \text{ms}$ needs $5000$ steps. Use the averaged model for loop design and the switching model for loss and EMI.

## Behavioral modeling

**Worked example 88.** A behavioral model of a current sensor is $y = 0.998\,x + 0.02$, fitted over $\pm50\ \text{A}$. At $60\ \text{A}$ the model lies outside its fitted range, so a simulation that uses it at that current gives an untested result and must be flagged.

A behavioral model represents a component's input-output behavior with equations or tables, without its internal physics. It suits a controller, a sensor, or a source, and it runs fast. Its validity is limited to the range it was fitted in.

## Semiconductor compact models

**Worked example 89.** A device model gives $R_{DS(on)} = 20\ \text{m}\Omega$ at $25\ \text{°C}$ and $36\ \text{m}\Omega$ at $125\ \text{°C}$. Linear interpolation at $75\ \text{°C}$ gives $20 + (36 - 20)\cdot(50/100) = 28\ \text{m}\Omega$. Check the model against a measured point at that temperature before relying on the interpolated value.

A compact model is a physics-based device model that a circuit simulator can run. It includes the threshold voltage, the channel mobility, the capacitances, and their temperature dependence. Use the vendor's model for the specific device, and check its fit to the datasheet curves for the conditions you will use.

## Magnetic finite-element analysis

Finite-element analysis (FEA) solves the field equations over a mesh of the magnetic component. It shows flux distribution, saturation, fringing, and the eddy-current and proximity loss that a lumped model misses. The energy stored in a field is

$$
W = \int \frac{B^2}{2\mu}\,dV
$$

**Worked example 90.** A flux density of $0.3\ \text{T}$ in air gives an energy density of $B^2/(2\mu_0) = 0.09/(2.513\times10^{-6}) = 35.8\ \text{kJ/m}^3$. A gap of $1\ \text{cm}^2\times1\ \text{mm}$ (volume $10^{-4}\cdot10^{-3} = 10^{-7}\ \text{m}^3$) holds $35.8\times10^{3}\cdot10^{-7} = 3.6\ \text{mJ}$.

## Electromagnetic field simulation and parasitic extraction

**Worked example 91.** A field solver extracts a loop inductance of $4.2\ \text{nH}$ from a layout. At $di/dt = 3\ \text{A/ns}$ the predicted overshoot is $4.2\times10^{-9}\cdot3\times10^{9} = 12.6\ \text{V}$. Compare this prediction with a measurement of the same loop before using the extraction for layout decisions.

A field solver extracts the inductance and capacitance of a layout, which a circuit simulator then uses. Parasitic extraction of a power loop gives the loop inductance that sets the overshoot in [PCB design](../level-6/pcb-design.md). Power-integrity simulation does the same for the plane network.

## Thermal CFD and mechanical stress simulation

**Worked example 92.** A CFD model predicts a sink-to-air resistance of $4.0\ \text{K/W}$. The measured value is $4.4\ \text{K/W}$. The model is low by $(4.4 - 4.0)/4.4 = 9\%$. Adjust the model's boundary conditions, such as the inlet flow or the fin geometry, until the error is within the project's tolerance.

Computational fluid dynamics (CFD) models airflow and heat transfer over a heat sink or enclosure. Mechanical stress simulation models the thermal expansion mismatch in solder joints and bond wires, which drives the fatigue in [Reliability testing](../level-6/reliability-testing.md).

## Electrothermal co-simulation

**Worked example 93.** A device dissipates $P = P_0[1 + \alpha(T - 25)]$ with $P_0 = 10\ \text{W}$ at $25\ \text{°C}$ and $\alpha = 0.004\ \text{/K}$. Its thermal resistance is $5\ \text{K/W}$ and the ambient is $40\ \text{°C}$. Iterating $T = 40 + 5P$ gives $P = 10.6$ W, then $T = 93$ °C, $P = 12.7$ W, $T = 103.6$ °C, and so on, converging near $T \approx 106\ \text{°C}$ and $P \approx 13.2\ \text{W}$. A design check at the first estimate of $93\ \text{°C}$ would miss about $13\ \text{K}$ of rise.

Losses depend on temperature, and temperature depends on losses. An electrothermal co-simulation couples the circuit simulator to a thermal network and iterates until both settle. A design that converges only with a fixed loss assumption may run away in reality.

## Hardware-in-the-loop and controller-in-the-loop simulation

**Worked example 94.** A hardware-in-the-loop plant model runs at a $1\ \mu\text{s}$ step. The controller's PWM period at $500\ \text{kHz}$ is $2\ \mu\text{s}$, so the plant updates twice per PWM period. That is enough to resolve the control timing, but not the switching edges themselves.

Hardware-in-the-loop (HIL) simulation runs the real controller against a real-time model of the power stage. Controller-in-the-loop runs the controller code against a model on a host. HIL catches timing and integration faults that an offline simulation cannot, and the real-time step must be small enough to resolve the control timing.

## Real-time digital simulation

**Worked example 95.** A real-time simulator with a $10\ \mu\text{s}$ step cannot represent a $40\ \text{ns}$ edge, since the step is $250$ times longer. Either reduce the step, which the real-time budget may not allow, or model the switching as averaged and accept that the edge is not resolved.

A real-time simulator solves the model at a fixed time step that matches the controller. The step must be short compared with the fastest dynamics it reproduces. Real-time step choice is a trade between accuracy and the computing budget.

## Model correlation with hardware

Correlation compares simulated and measured results under the same conditions and reports the error:

$$
\varepsilon = \frac{y_{sim} - y_{meas}}{y_{meas}}
$$

**Worked example 96.** A simulated efficiency of $96.5\%$ against a measured $96.0\%$ gives $\varepsilon = 0.5/96 = 0.5\%$ in the efficiency figure. Correlate several operating points, and check the error at each, because a model can match one point and fail at another.

## Digital twin development

**Worked example 97.** A digital twin is correlated to within $3\%$ at $20$ operating points. A $30\%$ higher load lies outside that range. The twin's predictions there are unverified, so its output is flagged as an extrapolation until new measurements extend the range.

A digital twin runs the model alongside the hardware, using measured inputs, and compares the predicted and measured outputs. The comparison flags a fault or a drifting parameter. The model must be correlated first, or its flags are noise.

## PCB power-integrity simulation

**Worked example 546.** A simulated network impedance of $8\ \text{m}\Omega$ at $50\ \text{MHz}$ against a $10\ \text{m}\Omega$ target has a margin of $1 - 8/10 = 20\%$. The margin must hold across the whole band the load excites, not only at the frequency that was simulated.

A power-integrity simulation extracts the impedance of the plane and decoupling network and compares it with the target $Z = \Delta V/\Delta I$.

**Worked example 481.** A $50\ \text{mV}$ limit with a $5\ \text{A}$ transient needs $Z \le 10\ \text{m}\Omega$. The simulated impedance must stay below that value across the load's frequency band.

## Practice problems

**Problem 1.** A switching simulation uses a $20\ \text{ns}$ step. How many steps for $10\ \text{ms}$?

??? success "Solution"
    $10\times10^{-3}/20\times10^{-9} = 500{,}000$ steps.

**Problem 2.** The field energy density at $0.2\ \text{T}$ in air. Compute it.

??? success "Solution"
    $0.04/(2.513\times10^{-6}) = 15.9\ \text{kJ/m}^3$.

**Problem 3.** A simulated output voltage of $12.05\ \text{V}$ against a measured $12.00\ \text{V}$. Find the correlation error.

??? success "Solution"
    $\varepsilon = 0.05/12.00 = 0.42\%$.

## Checkpoint

Choose the right model level for a question, estimate the steps a simulation needs, and compute the correlation error between a simulation and a measurement.
