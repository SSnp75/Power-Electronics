# Standards and certification engineering

A product reaches the market only after it meets the standards that apply to it. Those standards depend on the product, its environment, its voltage class, and the target market. This page explains how to identify the applicable standards, how the certification process runs, and how to plan the test strategy.

**Important.** Standards are revised, and each has editions and amendments. The limits, test voltages, and test durations quoted in a standard are not reproduced here. Confirm them in the current edition the certification body uses.

## Standard families

**Worked example 98.** A grid-connected PV inverter typically needs at least three families: product safety (for example IEC 62368-1 or IEC 62109 for PV inverters), emissions (CISPR 32 or CISPR 11), and grid interconnection (for example IEEE 1547 or UL 1741). Each family has its own test plan, and each has editions that the certification body names.

| Area | Family (examples) | Covers |
|---|---|---|
| Product safety | IEC 62368-1, UL 62368-1 | Audio, video, and IT equipment safety |
| Insulation coordination | IEC 60664 series | Creepage, clearance, and insulation levels |
| Harmonic emissions | IEC 61000-3-2, IEC 61000-3-12 | Harmonic current limits |
| Electromagnetic emissions | CISPR 32, CISPR 11, CISPR 25 | Conducted and radiated emissions |
| Electromagnetic immunity | IEC 61000-4 series | Immunity tests |
| Grid-connected inverters | IEC 62109, UL 1741, IEEE 1547 | PV and distributed energy interconnection |
| Harmonics in the grid | IEEE 519 | Harmonic limits at the point of connection |
| EV charging | IEC 61851 | Conductive charging of electric vehicles |
| Automotive functional safety | ISO 26262 | Safety integrity levels for vehicle electronics |
| Avionics environment | RTCA DO-160 | Environmental conditions for airborne equipment |
| Functional safety, general | IEC 61508 | Safety integrity for electrical systems |

Older safety standards such as IEC 60950 were replaced by IEC 62368-1 for many products. Check which one applies to the product and the market.

## Creepage and clearance evaluation

**Worked example 99.** A $230\ \text{V}$ RMS line has a peak of $230\sqrt{2} = 325\ \text{V}$. The creepage evaluation uses the peak and any transient value, not the RMS figure, so the working voltage for the table is at least $325\ \text{V}$, plus the margin the standard requires.

Creepage is the distance along a surface. Clearance is the distance through air. Both depend on the working voltage, the pollution degree, the material group, and the insulation type. Use the table in the applicable insulation standard, with the correct working voltage, which includes peak and transient values.

## Dielectric withstand and leakage-current testing

**Worked example 100.** A dielectric withstand test applies the voltage stated in the standard for the stated time and records the leakage current throughout. The unit passes if the current stays below the limit for the whole test. A unit that breaks down during the test is a failure, and the test record keeps the voltage, the time, and the peak leakage for the file.

A dielectric withstand (hipot) test applies a high test voltage between isolated circuits for a set time, and checks that no breakdown occurs. Leakage-current testing measures the current that flows through insulation or through the filter capacitors to earth. Both tests have a specified voltage, duration, and limit in the standard. Run them at the conditions the standard specifies, and record the results.

## Ground-bond testing

**Worked example 101.** A ground-bond test passes a current through the protective earth and measures the voltage drop. A $25\ \text{A}$ test current with a $0.1\ \text{V}$ drop gives a bond resistance of $0.1/25 = 4\ \text{m}\Omega$. The test current and the limit come from the applicable standard.

A ground-bond test checks that the protective earth connection between the chassis and the earth terminal has low enough resistance to carry a fault current safely. It applies a test current and measures the voltage drop.

## Regulatory compliance documentation

**Worked example 102.** A compliance file lists $12$ requirements and has evidence for $11$. Its completeness is $11/12 = 92\%$. The one missing item blocks the submission, because an auditor needs evidence for every claim, not most of them.

A compliance file records the applicable standards and editions, the test reports, the design and risk analysis, the labels and manuals, and the evidence for each requirement. An auditor needs to trace every claim to the evidence.

## Product qualification planning

**Worked example 103.** A qualification of $6$ tests at $3$ units each needs $18$ units. Adding one spare unit per test raises the count to $6\cdot4 = 24$. The spares cover a unit lost to handling or a test fixture problem, so a single loss does not restart the test.

Plan qualification as a set of tests with pass criteria, sample sizes, and order. Environmental and EMC tests take time, so schedule them early, and repeat the tests that a design change affects.

## Certification test strategy

A typical strategy:

1. Pre-compliance testing during development, as in [EMI measurement and design](../level-6/emi-measurement-and-design.md).
2. Design-verification testing on a representative unit.
3. Accredited testing at a certification laboratory.
4. Production monitoring, to keep the product within the certified configuration.

**Worked example 104.** A product with a $6\ \text{dB}$ EMI margin at pre-compliance has a reasonable chance of passing the accredited test. A margin of $1\ \text{dB}$ carries a high risk, because the setup and production spread at the accredited lab can consume it.

## Aerospace and automotive power quality and functional safety

**Worked example 105.** An aircraft $28\ \text{V}$ bus with a $5\ \text{V}$ transient overshoot has a deviation of $5/28 = 17.9\%$. The specification window sets whether this passes. The test record must show the measured deviation against the window, not only a pass mark.

Aerospace power quality follows the aircraft power specifications and DO-160 environmental tests. Automotive functional safety follows ISO 26262, with its hazard analysis and integrity levels set by the vehicle function. Both require traceability from requirement to test to evidence.

## IEC electrical safety standards

IEC electrical safety work covers shock and fire hazards, insulation coordination (creepage, clearance, and test voltages), and product-specific requirements. IEC 62368-1 classifies energy sources by their ability to cause injury, and it replaces older product standards for many equipment types. Which edition and national adoption apply depends on the product and the market.

The IEC electrical safety series includes product standards such as IEC 62368-1 and the insulation coordination series IEC 60664. Which edition applies depends on the product, its voltage class, and the target market.

## UL product safety requirements

UL product standards are the safety basis for listing in the North American market. Many of them are harmonized with the IEC series, but test setups and marking requirements can differ. A product needs the UL edition that its certifying laboratory applies, so confirm the standard and edition with that laboratory before testing.

UL product standards, such as UL 62368-1, apply to products sold into North America. Many requirements align with the IEC series, but test details can differ, so confirm the edition the certification body uses.

## IEEE power conversion standards

IEEE standards define both requirements and the test methods that prove them. For a grid-connected converter, IEEE 1547 sets the required responses to abnormal voltage and frequency, including trip times and ride-through behavior. IEEE 519 sets harmonic current and voltage limits at the point of connection. The compliance file records each measured value against its requirement, at the operating points the standard specifies.

IEEE standards for converter-connected equipment include IEEE 1547 for interconnecting distributed energy resources and IEEE 519 for harmonic limits at the point of connection.

## CISPR emissions requirements

CISPR publications fix the measurement method before they fix the limit. They specify the detector (quasi-peak or average), the resolution bandwidth (for example $9\ \text{kHz}$ for conducted emissions from $150\ \text{kHz}$ to $30\ \text{MHz}$), the line impedance network, and the antenna distance. The test setup also fixes the cable layout, the operating mode, and the load, because emissions change with each of them.

CISPR publications define conducted and radiated emission limits and their test methods. CISPR 32 covers multimedia equipment. The limit class and the measurement setup depend on the product category.

## Practice problems

**Problem 1.** Name the family of standards that governs safety of IT and audio-video equipment, and the one for EV conductive charging.

??? success "Solution"
    IEC 62368-1 (and its UL counterpart) for IT and audio-video equipment safety. IEC 61851 for conductive EV charging.

**Problem 2.** A product has an EMI margin of $3\ \text{dB}$ at pre-compliance. Should the team proceed to accredited testing?

??? success "Solution"
    A $3\ \text{dB}$ margin is below the $6\ \text{dB}$ target used here, so the risk is elevated. Improve the margin first, or accept the risk with a documented plan.

**Problem 3.** Name the standard that sets the safety integrity levels for automotive electronics.

??? success "Solution"
    ISO 26262, which uses automotive safety integrity levels from ASIL A to ASIL D.

## Checkpoint

List the standard families that apply to a given product, build a certification test plan, and state the evidence that supports each requirement.
