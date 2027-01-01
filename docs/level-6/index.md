# Level 6: Hardware, EMI, and reliability

Level 6 covers what a converter needs in hardware to survive: a board layout that keeps loops short, heat removal, noise control, protection, and a lifetime estimate.

## Topics

- [Thermal, EMI, and reliability](thermal-emi-reliability.md): thermal resistance chains, heat-sink and liquid cooling, common-mode noise, filters, Arrhenius acceleration, and series reliability.
- [EMI measurement and design](emi-measurement-and-design.md): conducted and radiated emissions, LISN and detectors, dBµV, filter design and damping, and EMC troubleshooting.
- [PCB design](pcb-design.md): switching loops, Kelvin connections, trace resistance, thermal vias, grounding, busbars, and creepage.
- [Protection and functional safety](protection-and-safety.md): overcurrent, desaturation, UVLO, precharge, dead time, reverse polarity, isolation monitoring, FMEA, and fault-tree analysis.
- [Reliability testing](reliability-testing.md): HALT and HASS, accelerated life testing, power and thermal cycling, semiconductor stress tests, Weibull lifetime, and root-cause analysis.

## Mastery checkpoint

- Validate a converter's thermal margin from its loss and thermal path.
- Estimate common-mode noise, size a filter corner, and check the margin to a limit.
- Estimate parasitic voltage overshoot and trace heating from layout dimensions.
- Design a protection chain and estimate the reliability of its hazard paths.
- Predict the lifetime of a part from its stress model and test data.
