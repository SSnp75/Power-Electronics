# Architecture trade-offs

## Requirements first

An architecture starts from requirements. A typical set for a point-of-load system looks like this:

- Input: $48\ \text{V}$ nominal, with a range of $40$ to $57\ \text{V}$.
- Output: $1\ \text{V}$ at $100\ \text{A}$, with $\pm 3\%$ regulation.
- Efficiency target: at least $85\%$ end to end at full load.
- Ambient: up to $55\ \text{°C}$.
- Reliability: a stated MTBF for the power path.

Each requirement narrows the design space. A $100\ \text{A}$ output at $1\ \text{V}$ is a $100\ \text{W}$ load, but the current means that PCB and busbar resistance matter as much as the converter.

## Cascaded efficiency

**Worked example 595.** Two stages at $96\%$ and $92\%$ give an overall efficiency of $0.96\cdot0.92 = 88.3\%$. Delivering $100\ \text{W}$ to the load therefore needs $100/0.883 = 113.2\ \text{W}$ at the input, and the $13.2\ \text{W}$ of loss is the figure to budget.

For stages in series, the overall efficiency is the product of the stage efficiencies:

$$
\eta_{total} = \eta_1\,\eta_2\,\cdots\,\eta_n
$$

Each stage's loss is its input power minus its output power. Losses in early stages are carried through the whole chain, so the first stage deserves the most scrutiny.

## Worked example 348: two-stage versus one-stage

**Option A: two stages.** A $48\ \text{V}$ to $12\ \text{V}$ intermediate bus converter at $\eta_1 = 0.95$, followed by a $12\ \text{V}$ to $1\ \text{V}$ point-of-load at $\eta_2 = 0.85$.

$$
\eta_{total} = 0.95\cdot0.85 = 0.808
$$

Input power for $100\ \text{W}$ at the load: $100/0.808 = 123.8\ \text{W}$.

**Option B: one stage.** A direct $48\ \text{V}$ to $1\ \text{V}$ converter at $\eta = 0.88$.

$$
P_{in} = 100/0.88 = 113.6\ \text{W}
$$

Option B saves about $10\ \text{W}$ at full load. Option A may still win if the intermediate bus feeds several loads, because one intermediate converter is shared and each point-of-load can be optimized for its own load. Also, a $48\ \text{V}$ to $1\ \text{V}$ converter at a high duty-cycle ratio is hard to design well. These are the trade-offs that the architecture review must record.

## Power budget

A power budget lists each load and each converter with its output power and loss. For a system with three rails:

| Rail | Load | Converter efficiency | Input power | Loss |
|---|---|---|---|---|
| 12 V | 20 A (240 W) | 0.92 | 261 W | 21 W |
| 5 V | 8 A (40 W) | 0.88 | 45 W | 5 W |
| 3.3 V | 5 A (16.5 W) | 0.85 | 19.4 W | 2.9 W |
| Total | | | 325 W | 29 W |

The budget shows that the 12 V rail dominates both input power and loss, so it is the first place to optimize. It also gives the heat the chassis must reject: $29\ \text{W}$ at a given airflow sets the required temperature rise.

## Weighted efficiency

A converter that runs mostly at light load needs an efficiency figure that weights the operating points by time. One common form is

$$
\eta_{w} = \frac{1}{\sum_i w_i / \eta_i}
$$

where $w_i$ is the fraction of time spent at operating point $i$ and $\eta_i$ is the efficiency at that point. A server power supply at 10% load for most of its life needs a light-load design, not only a full-load design.

## Reliability allocation

Assign a system reliability target to its subsystems so that the sum of their failure rates meets the system target. For $n$ subsystems in series, the failure rates add:

$$
\lambda_{sys} = \sum_{i=1}^{n}\lambda_i
$$

Worked example: a system target is 300 FIT with three subsystems. If the input filter and the bus converter each take 100 FIT, the point-of-load gets the remaining 100 FIT. MTBF is then $10^9/300 = 3.3\times10^6\ \text{h}$. Allocation makes the trade explicit: an expensive component with a low failure rate can justify a cheaper component elsewhere.

## Practice problems

**Problem 1.** A 48 V to 12 V converter runs at 94% efficiency and feeds a 12 V to 1.2 V converter at 88%. The load is 50 W at 1.2 V. Find the input power from 48 V and the total loss.

??? success "Solution"
    Overall efficiency: $0.94\cdot0.88 = 0.8272$.

    Input power: $50/0.8272 = 60.4\ \text{W}$.

    Total loss: $60.4 - 50 = 10.4\ \text{W}$.

**Problem 2.** Using the cascaded figures in problem 1, the intermediate stage is the larger loss. Which stage should you optimize first, and why?

??? success "Solution"
    Loss in the first stage: $60.4\cdot(1 - 0.94) = 3.6\ \text{W}$. Loss in the second stage: $(60.4\cdot0.94)\cdot(1 - 0.88) = 56.8\cdot0.12 = 6.8\ \text{W}$.

    The second stage, which is the point-of-load, carries the larger loss. Its losses are also paid at a lower voltage and higher current, so conduction losses in the PCB and busbars add to its own loss. Optimizing it first gives the largest gain. Check the input stage too, because its losses multiply the output-side load.

**Problem 3.** A $100\ \text{W}$ load runs at $20\%$ of its rated load for 80% of the time and at full load for 20% of the time. The converter efficiency is $0.90$ at full load and $0.78$ at $20\%$ load. Find the weighted efficiency.

??? success "Solution"
    $\eta_{w} = 1/(0.8/0.78 + 0.2/0.90) = 1/(1.0256 + 0.2222) = 1/1.2478 = 0.801$.

    The weighted efficiency is about $80\%$, well below the $90\%$ full-load figure. A design judged only at full load would miss the light-load loss that dominates the annual energy use.

**Problem 4.** A system has three series subsystems with failure rates of $50$, $120$, and $80\ \text{FIT}$. Find the system MTBF. Then find how much the rate of the middle subsystem must drop for the system to reach $200\ \text{FIT}$.

??? success "Solution"
    Total: $50 + 120 + 80 = 250\ \text{FIT}$, so MTBF $= 10^9/250 = 4\times10^6\ \text{h}$.

    For $200\ \text{FIT}$ total, the middle subsystem must drop by $50\ \text{FIT}$, from $120$ to $70\ \text{FIT}$.

## Checkpoint

Write a power budget with efficiency and loss for each rail, and compare two architectures on total input power. Allocate a system failure-rate target to its subsystems and explain which allocation you would change first.
