# Practice projects

The projects build in order of difficulty. Each one applies the competencies from the level shown in the table. Start with low-voltage, current-limited bench work. Mains-connected and high-voltage converter prototypes need appropriate equipment, training, and electrical safety controls.

| Level | Project | Main competencies | Core topics |
|---|---|---|---|
| 1 | Low-voltage linear regulator | Circuit analysis, thermal behavior | [Transients](../level-1/circuit-transients.md), [losses](../level-1/three-phase-and-losses.md) |
| 2 | 12 V to 5 V buck converter | PWM, magnetics, ripple | [Buck design](../level-3/buck-boost-families.md) |
| 3 | 12 V to 24 V boost converter | Switching losses, stability | [Boost design](../level-3/buck-boost-families.md), [devices](../level-2/devices-and-gate-drive.md) |
| 4 | Synchronous buck converter | Gate drivers, efficiency | [Devices and gate drive](../level-2/devices-and-gate-drive.md) |
| 5 | Isolated flyback supply | Transformer design, isolation | [Magnetics](../level-4/magnetics-and-losses.md) |
| 6 | Interleaved DC-DC converter | Current sharing, multiphase control | [Buck-boost families](../level-3/buck-boost-families.md) |
| 7 | Digital buck converter | MCU/DSP, feedback compensation | [Compensation](../level-5/small-signal-and-compensation.md) |
| 8 | LLC resonant converter | Resonance, soft switching | [Isolated DC-DC](../level-3/isolated-dc-dc.md) |
| 9 | Three-phase inverter | PWM, motor control | [DC-AC inverters](../level-3/dc-ac-inverters.md), [modulation](../level-4/modulation-techniques.md) |
| 10 | Bidirectional DC-DC converter | Energy flow, advanced control | [Compensation](../level-5/small-signal-and-compensation.md) |
| 11 | SiC/GaN-based converter | High-speed switching, EMI | [Devices](../level-2/devices-and-gate-drive.md), [EMI](../level-6/thermal-emi-reliability.md) |
| 12 | Complete power platform | Architecture, protection, validation | [Architecture](../level-8/architecture-tradeoffs.md) |

## How to run a project

1. Write the requirements: input and output voltage and current, efficiency, ripple, and ambient temperature.
2. Pick a topology from Level 3 and justify the choice in one paragraph.
3. Calculate the operating point, inductor and capacitor values, device stresses, and the loss budget.
4. Simulate the converter before you build it. A SPICE-class simulator is enough for the first projects.
5. Build it at low voltage and compare measured efficiency, ripple, and temperature against your calculations.
6. Record every mismatch between calculation and measurement, and find its cause before you change the design.
