# Converter optimization

Every converter design trades efficiency, density, cost, thermal margin, EMI, and reliability against one another. Optimization makes those trades explicit and reproducible. This page covers multiobjective optimization, Pareto fronts, design of experiments, sensitivity and Monte Carlo analysis, robust design, and surrogate models.

## Multiobjective optimization

**Worked example 545.** Design A at $98.0\%$ efficiency and cost $15$ is better than design B at $97.5\%$ and cost $18$ in both objectives. A therefore dominates B, and B is removed from the Pareto front. Only non-dominated designs are compared further, which keeps the search focused on real trade-offs.

A weighted sum combines several objectives into one:

$$
J = w_1 f_1 + w_2 f_2 + \dots, \qquad \sum w_i = 1
$$

The weights express the priority, and the result depends on them. A weighted sum cannot find designs on a concave part of the trade-off curve, which is why Pareto methods are also used.

## Pareto-front analysis

A design dominates another when it is at least as good in every objective and strictly better in one. The Pareto front is the set of designs that no other design dominates.

**Worked example 33.** Design A has $95\%$ efficiency and cost $10$. Design B has $93\%$ efficiency and cost $8$. Neither dominates the other: A is more efficient, and B is cheaper. Both belong on the front, and the choice depends on how the customer values the trade.

## Design of experiments

A factorial design runs every combination of factor levels. Three factors at two levels each need $2^3 = 8$ runs. The main effect of a factor is the mean response at its high level minus the mean at its low level.

**Worked example 34.** Efficiency averages $92\%$ at the high switching frequency level and $88\%$ at the low level. The main effect of frequency on efficiency is $+4\%$ in this experiment, over the tested range only.

## Sensitivity analysis

The normalized sensitivity of an output $y$ to an input $x$ is

$$
S = \frac{\partial y}{\partial x}\cdot\frac{x}{y}
$$

A sensitivity of $-0.5$ means a $1\%$ increase in $x$ produces a $0.5\%$ decrease in $y$.

**Worked example 35.** The conduction loss is proportional to $R_{DS(on)}$, so its sensitivity to $R_{DS(on)}$ is $1$. A $10\%$ increase in $R_{DS(on)}$ raises the conduction loss by $10\%$.

## Monte Carlo analysis

Monte Carlo analysis samples the component tolerances at random and records the output distribution. The standard error of the estimated mean falls as $1/\sqrt{N}$:

$$
SE = \frac{\sigma}{\sqrt{N}}
$$

**Worked example 36.** A Monte Carlo run with $N = 1000$ samples and output standard deviation $\sigma = 1\%$ has a standard error of $1/\sqrt{1000} = 0.032\%$ in the estimated mean. The sample count sets how precisely the mean is known.

## Robust optimization and worst-case analysis

Robust design chooses the design that performs acceptably under the worst combination of tolerances, not only on average. Worst-case analysis adds the tolerances linearly, and Monte Carlo combines them statistically. Use worst-case for safety-critical outputs.

**Worked example 37.** Three tolerances of $\pm5\%$, $\pm3\%$, and $\pm2\%$ give a worst-case stack of $10\%$ and a root-sum-square stack of $\sqrt{25+9+4} = 6.2\%$. A specification that must hold at worst case needs the $10\%$ value.

## Surrogate modeling

**Worked example 38.** Two simulation runs give efficiency $90\%$ at a frequency of $1$ (normalized) and $94\%$ at $3$. A linear surrogate fits the line through these points with slope $(94 - 90)/(3 - 1) = 2\%$ per unit. It predicts $92\%$ at $2$. Run one more simulation at $2$ to test the prediction before trusting the surrogate beyond the two points.

A surrogate model approximates an expensive simulation with a cheap fit, such as a polynomial or a neural network. It is valid only inside the range of its training data, so check its error at new points before using it for a decision.

## Efficiency, power-density, thermal, and EMI optimization

**Worked example 39.** Two designs are compared with weights $0.7$ on efficiency and $0.3$ on density, each normalized to the best value. Design A has $96\%$ efficiency and $4\ \text{W/cm}^3$; design B has $95\%$ and $5\ \text{W/cm}^3$. Normalized, A scores $0.7\cdot1 + 0.3\cdot0.8 = 0.94$ and B scores $0.7\cdot0.99 + 0.3\cdot1 = 0.99$. B wins, but only because density carries weight. A different weighting can reverse the result.

Each objective has its own model:

- **Efficiency:** the loss budget in [Magnetics and loss budgets](../level-4/magnetics-and-losses.md).
- **Power density:** output power over volume, with the thermal limit.
- **Thermal:** the thermal chain in [Thermal, EMI, and reliability](../level-6/thermal-emi-reliability.md).
- **EMI:** the filter and layout rules in [EMI measurement and design](../level-6/emi-measurement-and-design.md).

Optimization over all of these needs one model that links them, such as an electrothermal simulation, rather than four separate ones.

## Magnetic component, semiconductor, reliability, and cost optimization

**Worked example 40.** A design costs $12.50$ in parts and $3.20$ in assembly, so $15.70$ per unit. A second design at $14.00$ total fails the ten-year lifetime constraint at its operating junction temperature. The cheaper design is excluded regardless of its cost, because the constraint is applied before the cost is compared.

Magnetic optimization chooses the core, turns, and wire to minimize loss at the operating flux. Semiconductor selection compares devices by their figure of merit at the operating point, not by datasheet values alone. Reliability-constrained optimization adds a minimum lifetime as a constraint. Cost optimization adds the bill of materials and the assembly cost, as in [Cross-disciplinary topics](cross-disciplinary.md).

## Automated design-space exploration

**Worked example 41.** A full grid of $5$ levels for each of $4$ variables is $5^4 = 625$ evaluations. If each evaluation takes a minute, the grid takes about $10$ hours. A random sample of $100$ points covers the space more cheaply, and a surrogate fit to those points can then narrow the region for a finer search.

A script sweeps the design variables, evaluates each candidate with the models, filters by the constraints, and reports the Pareto front. Log each run with its inputs, so that a result can be traced back to its assumptions.

## Thermal optimization

Parallel heat paths lower the total thermal resistance. **Worked example 519.** Two identical paths of $10\ \text{K/W}$ in parallel give $5\ \text{K/W}$, which halves the temperature rise for the same loss. A sink that is shared by several devices is optimized the same way, by adding heat paths before adding airflow.

The junction temperature rise is $\Delta T = P\,R_{\theta}$, so the thermal resistance needed for a limit is $R_{\theta} \le \Delta T_{max}/P$.

**Worked example 477.** A device dissipating $8\ \text{W}$ with $40\ \text{K}$ of allowed rise needs $R_{\theta} \le 40/8 = 5\ \text{K/W}$.

## EMI-aware optimization

**Worked example 578.** A slower edge that adds $0.3\ \text{W}$ of switching loss on a $60\ \text{W}$ output costs $0.3/60 = 0.5\%$ of efficiency. If it brings a $1\ \text{dB}$ EMI margin up to the target, the trade is usually worth it, but the efficiency cost is confirmed against the loss budget before the change is made.

Slowing an edge reduces the common-mode current $C_{par}\,dv/dt$ and adds switching loss, so the optimum is found with both in the objective.

**Worked example 478.** Slowing an edge from $5\ \text{ns}$ to $10\ \text{ns}$ on a $400\ \text{V}$ bus halves $dv/dt$ from $80$ to $40\ \text{V/ns}$. With $C_{par} = 10\ \text{pF}$, the common-mode current falls from $0.8\ \text{A}$ to $0.4\ \text{A}$.

## Magnetic component optimization

**Worked example 517.** For a typical ferrite, core loss follows $P \propto B^{2.6} f^{1.4}$. Halving the flux density reduces the core loss by $2^{2.6} = 6.1$, a reduction of about $84\%$. A modest increase in core area that halves $B$ therefore cuts the core loss far more than its cost in size, as long as the copper loss stays acceptable.

The flux swing in a winding falls with core area: $\Delta B \propto 1/(NA)$.

**Worked example 479.** Doubling the core area at the same turns halves $\Delta B$, which lets the design meet its loss target at a lower flux density.

## Cost modeling

Volume production lowers unit cost along a learning curve. **Worked example 518.** With a learning rate of $20\%$ per doubling, a unit that costs $\$100$ at first drops to $100\cdot0.8^4 = \$41$ after four doublings. A forecast must state the learning rate, because a wrong rate shifts the break-even volume by a large factor.

Unit cost is the sum of its parts.

**Worked example 480.** A unit with $\$12.50$ of parts, $\$3.20$ of assembly, and $\$1.10$ of test costs $\$16.80$ before overhead. The model adds overhead and volume effects on top of this sum.

## Practice problems

**Problem 1.** Design C has $96\%$ efficiency at cost $12$. Design D has $94\%$ efficiency at cost $9$. Is C dominated by D?

??? success "Solution"
    No. D is cheaper but less efficient, so neither dominates the other. Both can sit on the Pareto front.

**Problem 2.** A $2^4$ factorial experiment has how many runs, and how many main effects does it estimate?

??? success "Solution"
    $2^4 = 16$ runs, and four main effects, each estimated from the high-minus-low means.

**Problem 3.** A Monte Carlo run with $N = 400$ samples and $\sigma = 2\%$. Find the standard error of the mean.

??? success "Solution"
    $SE = 2/\sqrt{400} = 0.1\%$.

## Checkpoint

Find the Pareto front of two conflicting objectives, compute a worst-case and a statistical tolerance stack, and estimate the sample size needed for a stated error.
