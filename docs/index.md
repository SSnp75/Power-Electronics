# Power Electronics Mastery

This site teaches power electronics from circuit fundamentals to system architecture. Each topic explains the physics, derives the key equations, works a numerical example, and ends with practice problems. Every practice problem has a worked solution in a collapsed block.

## How to use the site

1. Work the levels in order. Each level assumes the previous one.
2. Read the derivation, then work the example with pencil and paper before you read the solution.
3. Check the mastery checkpoint at the end of each level. If you cannot complete it, return to the topics it names.
4. Build the matching hardware project from the [projects page](projects/index.md) once you reach the level. Start with low-voltage, current-limited bench work.

## Level map

| Level | Name | Focus |
|---|---|---|
| 1 | Fundamentals | Circuit analysis, AC and three-phase power, losses at the physical level |
| 2 | Power devices | Diodes, MOSFETs, IGBTs, SiC, GaN, passives, gate drive |
| 3 | Converter topologies | Buck, boost, buck-boost, and the operating modes that govern them |
| 4 | Advanced design | Magnetics, loss budgets, snubbers, and modulation |
| 5 | Modeling and control | Small-signal models, compensation, digital control |
| 6 | Hardware, EMI, and reliability | PCB layout, thermal design, EMC, protection, lifetime |
| 7 | Applications | Solar, grid-tied inverters, EV power, motor drives |
| 8 | Architecture | System power budgets, topology trade studies, reliability allocation |

The full 30-domain curriculum and its status are on the [roadmap](roadmap.md).

## Conventions

- SI units throughout. Frequencies in hertz, times in seconds, temperatures in degrees Celsius unless a formula needs kelvin.
- Examples use typical values, not the ratings of any specific part. Always confirm numbers against a datasheet before you design with them.
- Examples ignore losses in the first pass. Loss terms are added later, and each page states when it does so.

## Safety

Mains-connected and high-voltage converters can kill. Do not build or test them until you have the training, isolation equipment, and supervision that the work requires. Use current-limited bench supplies and isolated oscilloscope probes for the early projects.
