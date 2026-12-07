# Mathematical Specification

Full derivation of the four engine stages implemented in src/engine/. For the executive overview, KPIs, and quick start, see [README.md](README.md).

## 5. Mathematical specification

All formulas below are implemented in `src/engine/`. The workbook presents the engine's decisions and keeps the arithmetic (units, CBM, fee exposure, checks and aggregates) live.

### 5.1 Demand unconstraining

For each channel independently (Amazon FBA and Shopify DTC), over a trailing 30-day window. Let $`D_i`$ be the latent daily demand rate of child SKU $`i`$, and let $`\tau_{it}\in[0,1]`$ be the fraction of day $`t`$ on which the SKU was genuinely available to buy. Observed sales are a thinned count process,

$$
S_{it}\mid D_i \sim \mathrm{Poisson}(\tau_{it}D_i).
$$

**Tier 1: active-day extrapolation.** Over a window $`W`$, the log-likelihood is

$$
\ell(D_i)=\sum_{t\in W}\Big[S_{it}\log(\tau_{it}D_i)-\tau_{it}D_i-\log(S_{it}!)\Big],
$$

and the first-order condition $`\partial\ell/\partial D_i=0`$ yields

$$
\;\hat D_i^{\text{act}}=\frac{\sum_{t\in W}S_{it}}{\sum_{t\in W}\tau_{it}}\;
$$

This is the maximum-likelihood demand rate for a thinned Poisson process. A full stockout contributes zero to both numerator and denominator, so it is excluded from the rate instead of being misread as zero demand. Each SKU-day carries an exposure weight

$$
\tau_{it}=
\begin{cases}
1, & I_{it}^{\text{open}}>0,\; I_{it}^{\text{close}}>0,\\
0, & I_{it}^{\text{open}}\le 0,\\
\min\!\left(1,\;\dfrac{S_{it}}{\max\!\big(S_{it},\hat D_{i,t-1}\big)+\tfrac12\hat\sigma_{i,t-1}}\right), & I_{it}^{\text{open}}>0,\; I_{it}^{\text{close}}=0.
\end{cases}
$$

The partial-day branch is a bounded survival proxy: the denominator is prior expected demand plus half a standard deviation, so the weight falls as the stockout arrives earlier in the day and can never exceed one.

**Tier 2: cross-sectional sister imputation.** When SKU $`i`$ is censored, in-stock siblings in the same parent family reveal the missing traffic. Define the active sibling share and inactive complement

$$
\Omega_A=\sum_{j\in P\setminus\{i\}}\omega_{j\mid P}\,\mathbf{1}[j\text{ active}],
\qquad
\Omega_I=1-\Omega_A,
$$

where $`\omega_{j\mid P}`$ is the stationary parent share. With cannibalisation/spillover parameter $`\gamma_P=0.10`$,

$$
\hat D_{it}^{\text{cs}}
=\omega_{i\mid P}\;
\frac{\sum_{j\in P\setminus\{i\}}\mathbf{1}[j\text{ active}]\,S_{jt}}
{\Omega_A+\gamma_P\,\Omega_I}.
$$

The term $`\gamma_P\Omega_I`$ recognizes that part of the observed sister volume is **substitution** from unavailable siblings, not incremental parent demand. Including it in the denominator prevents the estimator from over-crediting the focal SKU. Daily estimates are averaged over the censored days $`C_i`$ in the window:

$$
\hat D_i^{\text{cs}}=\frac{1}{|C_i|}\sum_{t\in C_i}\hat D_{it}^{\text{cs}}.
$$

**Fallback ladder: widen the window before you extrapolate.** A fully depleted SKU contributes nothing to $`\hat D_i^{\text{act}}`$: numerator and denominator are both zero, so the rate is undefined rather than zero. The engine widens the exposure window in a fixed order instead of extrapolating from a month with no information:

$$
\hat D_i=
\begin{cases}
\hat D_i^{\text{act}}(30\text{d}), & \tau_{i,30}>0,\\
\hat D_i^{\text{act}}(90\text{d}), & \tau_{i,30}=0,\ \tau_{i,90}>0,\\
\hat D_i^{\text{act}}(365\text{d}), & \tau_{i,90}=0,\ \tau_{i,365}>0,\\
\hat D_i^{\text{cs}}, & \text{otherwise}.
\end{cases}
$$

This is the same maximum-likelihood estimator applied to the widest window in which the SKU was genuinely on sale. The sister prior is the last resort because its denominator $`\Omega_A+\gamma_P\Omega_I`$ collapses to $`\gamma_P=0.10`$ when an entire family is out of stock, which multiplies the estimate by roughly ten.

**Rejected: empirical-Bayes credibility blend.** The first shipped version shrank the active-day estimate toward the sister prior,

$$
\hat D_i=\frac{n_i}{n_i+\kappa}\,\hat D_i^{\text{act}}+\frac{\kappa}{n_i+\kappa}\,\hat D_i^{\text{cs}},\qquad n_i=\sum_{t\in W}\tau_{it},\quad \kappa=7,
$$

the posterior mean of a Gamma-Poisson model with prior strength $`\kappa`$ pseudo-days. It is still computed as a diagnostic column, but it is not the shipped rule.

### 5.1.1 Estimator backtest

Four candidates were scored on nine monthly cutoffs between 2026-02 and the live snapshot. Each cutoff sees only the history available on that date; the target is the latent FBA demand the generator drew *before* inventory truncated it.

| Estimator | Mean bias | Mean WAPE | Worst WAPE | Censored-subset WAPE |
| :--- | ---: | ---: | ---: | ---: |
| **Shipped ladder** | **+0.5%** | **1.1%** | **2.4%** | **39.5%** |
| Naive run-rate (sales / 30) | −4.5% | 4.5% | 15.3% | 100.0% |
| κ=7 credibility blend | +5.8% | 7.0% | 13.3% | 318.5% |
| Sister prior only | +6.3% | 10.3% | 25.3% | 318.5% |

Three things this table settles. The naive benchmark is not competitive: it counts a stockout day as a zero-sales day, and the damage scales with censoring, from 1.1% against 1.2% WAPE at the least-censored cutoff to 15.3% against 2.4% at the snapshot. The κ=7 blend also loses, and loses badly on the SKUs that motivate the whole module: 318% WAPE on the censored subset, because it hands a fully depleted SKU entirely to a sister prior that multiplies by ten when its family is dark. The fallback ladder is what fixes that subset, from 318% to 39%.

Reproduce with `python -m src.diagnostics.estimator_backtest`; the per-cutoff table is `data/processed/estimator_backtest.csv` and the note is `outputs/estimator_backtest.md`.

**Read this as a best case.** The target carries no sampling error, because it is the simulator's own latent draw. This is a recovery test against a known data-generating process, not an out-of-sample forecast test; a live deployment would see a noisier target and a wider gap between all four candidates. The ranking is what transfers, not the absolute WAPE.

Volatility is estimated from active, uncensored days only, then clipped to the tier's published CV envelope $`(\ell_t,u_t)`$:

$$
\hat\sigma_i=\min\!\Big[\max\!\big(s_i,\;\mathrm{clip}(\mathrm{CV}_i^{\text{prior}},\ell_t,u_t)\,\hat D_i\big),\;\;u_t\,\hat D_i\Big],
$$

where $`s_i`$ is the sample standard deviation of active-day sales. Censored zeros are excluded on purpose: a stockout is a lower bound on demand, not evidence of demand collapse. Global velocity and variance combine the channels under an independence assumption:

$$
\hat D_i^{\text{global}}=\hat D_i^{\text{FBA}}+\hat D_i^{\text{DTC}},
\qquad
\hat\sigma_i^{\text{global}}=\sqrt{\big(\hat\sigma_i^{\text{FBA}}\big)^2+\big(\hat\sigma_i^{\text{DTC}}\big)^2}.
$$

The module also exposes the Type-I Tobit expectation and inverse Mills ratio for audit/research use:

$$
\mathbb{E}[D^\star\mid D^\star\ge I]=\mu+\sigma\,\lambda\!\left(\frac{I-\mu}{\sigma}\right),
\qquad
\lambda(z)=\frac{\phi(z)}{1-\Phi(z)}.
$$

### 5.2 Two-echelon buffers and policy shield

**Variance convolution.** Let daily demand $`D_t`$ be i.i.d. with mean $`\bar D`$ and variance $`\sigma_D^2`$, and let lead time $`L`$ be independent with mean $`\bar L`$ and variance $`\sigma_L^2`$. Lead-time demand is

$$
X=\sum_{t=1}^{L}D_t .
$$

Conditional on $`L`$, $`\mathbb{E}[X\mid L]=\bar D L`$ and $`\mathrm{Var}(X\mid L)=L\sigma_D^2`$. The law of total variance gives

$$
\mathrm{Var}(X)
=\underbrace{\mathbb{E}\big[\mathrm{Var}(X\mid L)\big]}_{\text{demand noise}}
+\underbrace{\mathrm{Var}\big(\mathbb{E}[X\mid L]\big)}_{\text{lead-time noise}}
=\bar L\,\sigma_D^2+\bar D^2\,\sigma_L^2 .
$$

Therefore

$$
\;\sigma_{DL,k}^2=\bar L_k\,\sigma_D^2+\bar D^2\,\sigma_{L,k}^2,\qquad SS_k=z_\alpha\,\sigma_{DL,k}\;
$$

with $`L_1=14`$ d / $`\sigma_{L_1}=3`$ d (3PL → FBA) and $`L_2=75`$ d / $`\sigma_{L_2}=10`$ d (factory → 3PL). Service levels are AX 98% ($`z=2.054`$), AY 97% (1.881), BX/BY 95% (1.645), CZ 90% (1.282). The share of variance attributable to lead time is

$$
\rho_k=\frac{\bar D^2\sigma_{L,k}^2}{\bar L_k\sigma_D^2+\bar D^2\sigma_{L,k}^2},
$$

which is the quantity the test suite asserts is $`>0.85`$ for AX at L1 and $`>0.93`$ at L2. That dominance is the mathematical reason the engine invests in **lead-time control** rather than only in larger buffers.

**Policy shield.** Amazon assesses the 2026 Low-Inventory-Level Fee when effective HDoS falls below 28 days. For non-exempt hero SKUs (at least 20 units in the trailing week), the FBA buffer is lifted to

$$
\;B_{\text{FBA}}=\max\!\big(SS_1,\;32\,\bar D_{\text{FBA}}\big)\;
$$

The 32 days are the 28-day fee threshold plus a 4-day operating cushion, so a normal Monday-to-Monday demand shock cannot push the SKU into the penalty band before the next transfer lands. For exempt or low-volume SKUs, $`B_{\text{FBA}}=SS_1`$.

**Replenishment policies.**

$$
\begin{aligned}
ROP_1 &= \bar D_{\text{FBA}}\,\bar L_1 + B_{\text{FBA}},\\
Smax_1 &= \bar D_{\text{FBA}}\,(\bar L_1 + 21) + B_{\text{FBA}},\\
ROP_2 &= \bar D_{\text{global}}\,\bar L_2 + SS_2 + B_{\text{FBA}},\\
Smax_2 &= \bar D_{\text{global}}\,(\bar L_2 + 45) + SS_2 + B_{\text{FBA}}.
\end{aligned}
$$

**Age-safe master-carton rounding.** A transfer of $`q`$ master cartons changes FBA stock from $`IP_{\text{FBA}}`$ to $`IP_{\text{FBA}}+qM`$. The rounded target is

$$
q^\star=
\begin{cases}
M\left\lceil\dfrac{\max(0,\,Smax_1-IP_{\text{FBA}})}{M}\right\rceil, & IP_{\text{FBA}}+M\left\lceil\dfrac{\max(0,\,Smax_1-IP_{\text{FBA}})}{M}\right\rceil \le 120\,\bar D_{\text{FBA}},\\
M\left\lfloor\dfrac{120\,\bar D_{\text{FBA}}-IP_{\text{FBA}}}{M}\right\rfloor, & \text{otherwise},
\end{cases}
$$

and the executable order is additionally clipped by what the 3PL physically holds:

$$
q^{\text{exec}}=\min\!\left(q^\star,\;\left\lfloor\frac{OH_{\text{3PL}}}{M}\right\rfloor\right).
$$

Rounding **up** captures the service benefit of a full carton; rounding **down** is the fallback that guarantees the 120-day post-transfer age cap is never breached. This is why the transfer plan is carton-exact and age-safe at the same time.

### 5.3 Factory MOQ and container knapsack

**Per-SKU MOQ reconciliation.** For each triggered SKU, let $`M_i`$ be master-carton units and $`IP_i^{sys}=IP_{\text{FBA}}+OH_{\text{3PL}}-Allocated_{\text{DTC}}`$. The raw deficit and the unconstrained carton count are

$$
\Delta_i=\max\!\big(0,\;Smax_{2,i}-IP_i^{sys}\big),
\qquad
q_i^{\text{raw}}=\left\lceil\frac{\Delta_i}{M_i}\right\rceil .
$$

The supplier floor is $`q_i^{MOQ}=\lceil MOQ_i/M_i\rceil`$, and the 135-day cap implies

$$
q_i^{\text{cap}}=\left\lfloor\frac{135\,\bar D_i-IP_i^{sys}}{M_i}\right\rfloor .
$$

The ordered carton count is therefore

$$
q_i=
\begin{cases}
\max\!\big(q_i^{MOQ},\;\min(q_i^{\text{raw}},q_i^{\text{cap}})\big), & q_i^{\text{cap}}\ge q_i^{MOQ},\\
q_i^{MOQ}\quad (\text{MOQ OVERRIDE}), & q_i^{\text{cap}} \lt q_i^{MOQ}.
\end{cases}
$$

The override branch is deliberate. A supplier MOQ is a **physical** constraint; a DOS cap is a **planning** constraint. When they conflict, the physical constraint wins, but the violation is surfaced rather than hidden.

**Aggregate PO floor.** The order is then lifted to the 5,000-unit aggregate MOQ,

$$
\sum_i q_i M_i\ \ge\ 5{,}000,
$$

by pulling forward the nearest-to-breach SKUs in exact SKU-MOQ increments. If the raw weekly volume exceeds 28.8 CBM, the most urgent cartons (lowest days-to-breach, then highest velocity) are loaded first and the remainder is explicitly deferred to the next Monday cycle.

**Container selection.** `<15 CBM` → LCL, `15–28.8 CBM` → one 20' GP, `28.8–70 CBM` → one 40' HC, above 70 CBM → multiple 40' HC. For a 20' GP the baseline is trimmed to leave 1.8 CBM of reserve, then the remaining capacity is allocated by a **greedy integer knapsack over Tier-A SKUs**.

**Objective.** For each Tier-A candidate $`i`$, define unit gross margin before Amazon referral and per-carton profit velocity

$$
GM_i=P_i^{\text{retail}}-c_i^{\text{landed}}-0.15\,P_i^{\text{retail}},
\qquad
\pi_i=\frac{\bar D_i\,GM_i}{v_i^{\text{carton}}}.
$$

The top-up solves

$$
\begin{aligned}
\max_{x_i}\quad & \sum_{i\in A}\pi_i\,x_i\\
\text{s.t.}\quad
& \sum_{i\in A} x_i\,v_i^{\text{carton}} \le C-\sum_j q_j\,v_j^{\text{carton}},\\
& IP_i^{sys}+(q_i+x_i)M_i \le 135\,\bar D_i,\\
& x_i\in\mathbb{Z}_{\ge 0},\\
& x_i=0\ \text{or}\ x_i\ge \left\lceil MOQ_i/M_i\right\rceil \quad\text{for new lines,}
\end{aligned}
$$

where $`C\in\{28.8,70.0\}`$ CBM. Because every carton of a given SKU has identical volume and identical profit, $`x_i`$ is allocated greedily in descending $`\pi_i`$ until capacity or the DOS cap binds. The greedy rule is exact for the **fractional** relaxation; on integers it is a bounded heuristic whose worst-case gap is one carton per SKU. No fractional cartons and no over-capacity loads are ever emitted. The baseline run fills the 20' GP to **28.770 / 28.8 CBM (99.9%)** with 492 cartons and 41,850 units.

### 5.4 Fee-risk audit

**Low-Inventory-Level Fee (2026).** Effective HDoS is the worse of the two published windows,

$$
h_i^{\text{eff}}=\max\!\big(h_i^{30},h_i^{90}\big),
$$

and the per-unit surcharge is piecewise in that effective HDoS:

$$
f_i=
\begin{cases}
0.89, & h_i^{\text{eff}} \lt 14,\\
0.63, & 14\le h_i^{\text{eff}} \lt 21,\\
0.32, & 21\le h_i^{\text{eff}} \lt 28,\\
0.00, & h_i^{\text{eff}}\ge 28,
\end{cases}
\qquad
f_i=0\ \text{if exempt or }w_i \lt 20.
$$

The 30-day fee exposure booked by the engine is

$$
E=\sum_i f_i\,q_i^{\text{exec}}M_i,
$$

which is **$3,442.00** in the baseline. It is an exposure on the units being transferred, not a forecast of the actual invoice; Amazon bills the Seller Central ledger at the FNSKU level.

**Aged Inventory Surcharge (2026).** Nine monthly tiers: $0 through 180 days; $0.50 / $1.00 / $1.50 for 181-270 days; **$5.45 at the 271-300 day cliff**; $5.70 / $5.90 through 365 days; $6.90 with a $0.30/unit floor for 366-455 days; $7.90 with a $0.35/unit floor for 456+ days. For an FNSKU with age-bucket units $`u_{ib}`$ and unit volume $`\nu_i`$,

$$
AIS_i=\sum_b u_{ib}\,\nu_i\,r_b
\quad\text{with}\quad
AIS_{i,b}=\max\!\big(u_{ib}\nu_i r_b,\;u_{ib}\phi_b\big)\ \text{for floor tiers,}
$$

where $`r_b`$ is the volumetric monthly rate and $`\phi_b`$ the per-unit floor. The baseline projects **$38.63/month**.

**Removal decision.** Removal costs $0.84/unit, so the payback against the projected surcharge is

$$
\tau_i^{\text{payback}}=\frac{0.84\,u_i}{\widehat{AIS}_i}.
$$

`EXECUTE REMOVAL` when $`\tau_i^{\text{payback}}\le 12`$ months; otherwise the line is labeled `DISCOUNT 25% NOW` so aged stock is cleared before the next 15th-of-month snapshot rather than paying an uneconomic removal. The baseline produces **2 removal recommendations**.

