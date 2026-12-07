# Omnichannel Inventory Control Tower

*Multi-echelon allocation and demand unconstraining for a weekly S&OP cycle.*

[![CI](https://github.com/magnumjpg/omnichannel-inventory-control-tower/actions/workflows/tests.yml/badge.svg)](https://github.com/magnumjpg/omnichannel-inventory-control-tower/actions/workflows/tests.yml) ![Python](https://img.shields.io/badge/python-3.11+-1E3A5F?style=flat-square) [![License](https://img.shields.io/badge/license-MIT-64748B?style=flat-square)](LICENSE) [![Data](https://img.shields.io/badge/data-synthetic%20catalog-4A5568?style=flat-square)](#4-synthetic-data-contract)

**English** · [Español](README_ES.md) · [Method](METHOD.md) · [Decisions](DECISIONS.md) · [Diagrams](assets/diagrams/README.md)

**A weekly S&OP engine that decides what true demand is, where stock belongs and what the factory ships, with every constraint auditable.**

*Synthetic 160-SKU catalog · snapshot 2026-10-25 · seed 42 · USD · one 20' GP weekly ocean cycle · 65 tests*

---

## At a glance

- **Question:** what is true demand when stockouts censor sales, how much inventory belongs at FBA versus the 3PL, what should the factory ship, and what should be removed before the aged-inventory cliff?
- **Data:** a deterministic synthetic catalog of 160 child SKUs in six travel-accessory families (`seed=42`), with the 2026 Amazon fee schedule as a policy input.
- **Method:** censoring-aware demand estimation, two-echelon safety stock with a fee shield, SKU MOQ and container reconciliation, and a removal payback audit; six-tab Excel workbook with 8,048 live formulas.
- **Headline:** 11,450 units (147 cartons) move from 3PL to FBA; the factory PO is 38,750 units (461 cartons, 26.910 CBM); the selected 20' GP loads 28.770 of 28.8 CBM (99.9%) with 41,850 units; worst-case 30-day fee exposure is $3,442.
- **Caveat:** every transaction and balance is synthetic; fee schedules are policy inputs that must be checked against current Amazon tariffs; the workbook needs Excel 365 for `LET`, `XLOOKUP` and `CEILING.MATH`.

## Contents

- [1. Executive baseline](#1-executive-baseline)
- [2. System topology and data flow](#2-system-topology-and-data-flow)
- [3. Quick start](#3-quick-start)
- [4. Synthetic data contract](#4-synthetic-data-contract)
- [5. Decision engine overview](#5-decision-engine-overview)
- [6. Unit economics](#6-unit-economics-healthy-fba-vs-penalized-fba-vs-shopify-dtc)
- [7. The Excel sign-off workbook](#7-the-excel-sign-off-workbook)
- [8. Repository layout](#8-repository-layout)
- [9. Reproducibility and testing](#9-reproducibility-and-testing)
- [10. Assumptions and limits](#10-assumptions-and-limits)
- [11. Documentation](#11-documentation)
- [License](#license)
- [Author](#author)

This repository implements a weekly S&OP decision engine that answers four operational questions with auditable arithmetic:

1. **What is true demand?** Sales are right-censored by stockouts, so observed units understate demand. A censoring-aware estimator reconstructs latent velocity and is scored on nine walk-forward cutoffs.
2. **How much belongs at FBA versus the 3PL?** Stochastic safety stock is split across two echelons, with a policy shield that keeps FBA above Amazon's 28-day low-inventory fee threshold.
3. **What should the factory ship this week?** SKU MOQs, the 5,000-unit aggregate PO floor, carton granularity and the 135-day DOS cap are reconciled before a 20' GP is filled.
4. **What must be removed or marked down before the aged-inventory cliff?** Removal payback is compared with the monthly aged-inventory surcharge, and only economically justified removals are recommended.

The output is a **six-tab Excel 365 sign-off workbook driven by the engine, with live arithmetic**, a Markdown executive briefing, processed CSV/JSON artifacts, and a **65-test pytest suite** that locks the mathematics and the workbook structure.

The synthetic catalog models a fictional travel-organization brand, **Northbound Supply Co.**: packing cubes, compression bags, toiletry kits, tech organizers, shoe bags and laundry bags. Every figure below is reproducible without relying on any real company's product data.

## 1. Executive baseline

The committed run is deterministic. These are the KPIs produced by `python main.py --run-all`:

| KPI | Baseline | Interpretation |
| :--- | ---: | :--- |
| Child FNSKUs | 160 | 6 parent families, full size × color × hardware matrix |
| FBA available | 19,980 u | Sellable Amazon inventory at snapshot |
| 3PL on hand | 35,827 u | Domestic upstream buffer |
| Open factory POs | 50,500 u | Already in production / on water |
| FNSKUs with HDoS < 14d | 53 | Operational stockout band; see the scenario note below |
| Non-exempt 14-28d fee band | 8 | 30-day window; the charge model uses max(30d, 90d) |
| Aged-cliff FNSKUs (>270d) | 2 | Stock exposed to the $5.45+ aged tiers |
| 3PL → FBA transfer | 11,450 u / 147 cartons | Age-safe master-carton multiples |
| Factory base PO | 38,750 u / 461 cartons / 26.910 CBM | Before Tier-A top-up |
| Container | FCL 20' GP · 28.770 / 28.8 CBM · 99.9% | 492 cartons / 41,850 units loaded |
| Aggregate PO MOQ | MET | ≥ 5,000 units |
| Worst-case 30-day fee exposure | $3,442.00 | Upper bound: all transferred units ship inside the band |
| Projected monthly AIS | $38.63 | 2026 aged-inventory surcharge |
| Removal recommendations | 2 | Payback ≤ 12 months |

**Scenario note.** The generator deliberately injects **exactly 3 critical (<14d HDoS), 4 penalty (14-28d) and 2 aged-cliff (>270d)** SKUs into `generation_truth.csv`. The operational KPI “FNSKUs with HDoS < 14d = 53” counts every SKU whose simulated snapshot position is below 14 days, including non-scenario long-tail SKUs; it is not the injection count. The injection counts are enforced by `test_scenario_injection_is_exactly_three_four_two`.

## 2. System topology and data flow

Two diagrams describe the same system. The first is the **physical multi-echelon network**: a long, uncertain replenishment lane feeding a domestic decoupling point, which then serves Amazon FBA and Shopify DTC on different lead times and under different fee regimes. The second is the **computational contract**: six raw feeds, one censoring-aware estimator, two planning echelons, and the artifacts an operator signs.

### 2.1 Physical multi-echelon topology

```mermaid
flowchart LR
    subgraph UP["Level 2 - upstream push"]
        direction TB
        F["Factory<br/>Shenzhen / Ningbo<br/>MOQ 300-500 u"]
        O["Ocean FCL 20' GP<br/>28.8 CBM<br/>L2 75 d +/- 10 d"]
        F -->|"carton-exact PO"| O
    end
    subgraph MID["Decoupling point"]
        direction TB
        T["Domestic 3PL<br/>35,827 u on hand"]
    end
    S["Shopify DTC<br/>pick / pack / post"]
    subgraph DOWN["Level 1 - downstream pull"]
        direction TB
        A["Amazon FBA<br/>19,980 u available<br/>L1 14 d +/- 3 d"]
        LF["Low-Inventory fee<br/>HDoS < 28 d"]
        AF["Aged surcharge<br/>cliff at day 271"]
        A -.->|"exposure"| LF
        A -.->|"exposure"| AF
    end
    O -->|"container manifest<br/>+ 3PL ETA"| T
    T -->|"weekly transfer<br/>11,450 u / 147 cartons"| A
    T -->|"DTC allocation"| S
    S -->|"parcel"| DC["DTC customer"]
    A -->|"parcel"| AC["Amazon customer"]

    classDef upstream fill:#1A365D,stroke:#1A365D,color:#FFFFFF
    classDef decouple fill:#4A5568,stroke:#4A5568,color:#FFFFFF
    classDef pull fill:#EBF0F6,stroke:#1A365D,color:#1A365D
    classDef fee fill:#FFFFFF,stroke:#C53030,color:#742A2A
    classDef customer fill:#FFFFFF,stroke:#A0AEC0,color:#2D3748
    class F,O upstream
    class T decouple
    class A,S pull
    class LF,AF fee
    class AC,DC customer
```

*Diagram 1. The physical multi-echelon network: an upstream factory lane measured in months, a domestic 3PL decoupling point, and two pull lanes with different lead times and fee regimes. Static exports: [SVG](assets/diagrams/topology-en.svg) · [PNG](assets/diagrams/topology-en.png) · [Mermaid source](assets/diagrams/topology-en.mmd).*

The two lanes run on deliberately different clocks. The factory lane is a **push** decision made under a 75-day mean lead time and a 10-day standard deviation; it is dominated by MOQs, master-carton granularity and container volume. The FBA lane is a **pull** decision made under a 14-day mean lead time and a 3-day standard deviation; it is dominated by Amazon's 28-day inventory threshold and by the 120-day post-transfer age cap. The 3PL sits between them as the decoupling point: it absorbs factory lumpiness and pools DTC demand, while FBA holds only the inventory that can sell before it becomes a fee liability.

### 2.2 Data and decision flow

```mermaid
flowchart TD
    subgraph RAW["data/raw - six reproducible feeds"]
        direction LR
        C1["catalog_master.csv"]
        C2["amazon_fba_inventory.csv"]
        C3["shopify_sales_report.csv"]
        C4["warehouse_3pl_stock.csv"]
        C5["daily_sales_history.csv"]
        C6["open_purchase_orders.csv"]
    end
    G["Ingestion gates<br/>keys, signs, carton exactness, tau in [0,1]"]
    U["Unconstraining<br/>active days -> widening fallback"]
    M["Two-echelon buffers<br/>SS1 / SS2, shield, ROP / Smax"]
    K["MOQ reconciliation<br/>5,000 u aggregate floor"]
    N["20' GP greedy knapsack<br/>Tier-A velocity, 135-day cap"]
    A["Fee audit<br/>low-inventory, aged, payback"]
    X["Excel 365 workbook<br/>outputs/"]
    B["Executive briefing<br/>outputs/"]

    RAW --> G --> U --> M
    M --> K --> N
    M --> A
    N --> X
    A --> X
    N --> B
    A --> B

    classDef raw fill:#F7FAFC,stroke:#A0AEC0,color:#2D3748
    classDef gate fill:#1A365D,stroke:#1A365D,color:#FFFFFF
    classDef engine fill:#EBF0F6,stroke:#1A365D,color:#1A365D
    classDef pack fill:#4A5568,stroke:#4A5568,color:#FFFFFF
    classDef fee fill:#FFFFFF,stroke:#C53030,color:#742A2A
    classDef output fill:#E6FFFA,stroke:#2C7A7B,color:#234E52
    class C1,C2,C3,C4,C5,C6 raw
    class G gate
    class U,M,K engine
    class N pack
    class A fee
    class X,B output
```

*Diagram 2. The computational contract: six raw feeds pass through ingestion gates, unconstraining and two-echelon buffering, then into MOQ reconciliation, container packing and the fee audit that feed the workbook and the briefing. Static exports: [SVG](assets/diagrams/data-flow-en.svg) · [PNG](assets/diagrams/data-flow-en.png) · [Mermaid source](assets/diagrams/data-flow-en.mmd).*

Every derived number in `outputs/` is reproducible from the six raw feeds plus `src/config.py`. `generation_truth.csv` sits outside this path on purpose: it carries the injected scenario labels for validation only, and no production module reads it.

## 3. Quick start

### Requirements

- Python **3.11+**
- Excel **Microsoft 365** to open the workbook with `LET` / `XLOOKUP` / `CEILING.MATH` recalculation
- No external services, credentials, databases, or `.env` file are required

### Install and run

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Canonical weekly refresh: feeds -> engine -> briefing -> workbook
python main.py --run-all

# Quality gate
python -m pytest -q
```

On macOS/Linux, activate with `source .venv/bin/activate` and run the same commands.

### CLI modes

| Command | What it does |
| :--- | :--- |
| `python main.py --generate-data` | Regenerates the six raw ERP CSVs and `generation_truth.csv` with seed 42 |
| `python main.py --run-pipeline` | Runs unconstraining, two-echelon buffers, factory MOQ reconciliation, knapsack and fee audit; writes `data/processed/` |
| `python main.py --export-excel` | Rebuilds the six-tab workbook from a fresh pipeline run |
| `python main.py --run-all` | All of the above plus the executive briefing |
| `python -m src.diagnostics.estimator_backtest` | Scores four estimators on nine walk-forward cutoffs against latent demand; writes `data/processed/estimator_backtest.csv` |
| `python main.py --help` | Full argument reference |

`--seed` overrides the generator seed (default 42). `--quiet` suppresses the terminal KPI summary while still writing artifacts.

### Outputs

```text
data/raw/                         six reproducible ERP feeds
data/processed/                   demand, FBA plan, factory PO, manifest, fee audit,
                                  generation truth, exec_summary.json, container_plan.json
outputs/
  Weekly_Operations_Replenishment_Model.xlsx   six-tab sign-off workbook (engine decisions + live arithmetic)
  Weekly_Executive_Briefing.md                 one-page Monday briefing
```

## 4. Synthetic data contract

The generator produces a coherent relational star schema. Every feed is deterministic for a given seed and every foreign key resolves to `catalog_master.sku_id`.

| Feed | Grain | Key fields |
| :--- | :--- | :--- |
| `catalog_master.csv` | 1 row per child FNSKU | `sku_id`, `parent_sku_id`, dimensions, `abc_xyz_tier`, carton/MOQ spec, costs, `parent_stationary_share` |
| `amazon_fba_inventory.csv` | 1 row per FNSKU at snapshot | available, FC transfer, inbound, 30/90-day HDoS, five age buckets, 7-day sales |
| `shopify_sales_report.csv` | 1 row per DTC order line | timestamp, SKU, quantity, gross price, discount, fulfillment status |
| `warehouse_3pl_stock.csv` | 1 row per FNSKU at snapshot | on-hand, sealed cartons, loose picks, DTC allocation |
| `daily_sales_history.csv` | 1 row per SKU × channel × day | opening/closing inventory, observed sales, stockout flag, exposure weight τ |
| `open_purchase_orders.csv` | 1 row per open PO line | ordered/open units, status, freight mode, 3PL ETA |
| `generation_truth.csv` | validation-only | true daily mean, latent demand, scenario flags and target days |
| `demand_unconstrained.csv` | 1 row per child SKU | `naive_30d`, `mu_active`, `mu_cs`, `baseline_90d`, `baseline_365d`, shipped `mu_unconstrained`, `sigma_unconstrained`, DTC and global velocities |
| `estimator_backtest.csv` | 1 row per cutoff × estimator | bias, WAPE, median APE and the censored-subset metrics; produced by the diagnostics backtest, never read by the pipeline |

### Design parameters

- **History:** 365 days; snapshot **2026-10-25**.
- **Catalog:** 160 child SKUs across 6 parent families: P01 Aero Packing Cubes (36), P02 Vault Compression Bags (36), P03 Transit Toiletry Kits (36), P04 Grid Tech Organizers (24), P05 Cabin Shoe Bags (16), P06 Mesh Laundry Bags (12).
- **4-D variant matrix:** P01-P03 sizes S/M/L at **12% / 52% / 36%**; P04 Compact/Large at 60/40; P05 Standard/Large at 65/35; P06 S/M/L at 25/45/30. Six colorways at **38% / 24% / 14% / 11% / 8% / 5%** for P01-P04 and four for P05-P06. Hardware: standard zip 68% / water-resistant zip 32% (P01-P04), drawstring 68% / zip 32% (P05), drawstring 100% (P06).
- **Realized-mix note:** ABC-XYZ tiers are assigned by family-weighted stationary share rank, not by re-normalizing the design weights. The realized mix therefore deviates from the design matrix: in the three hero packing families, size S is **6.3%** of volume versus 12% designed, Black is **46.5%** versus 38%, and Terracotta is **1.4%** versus 5%, while the Pareto invariant (top 30 SKUs = **73.5%**) holds exactly. This is a deliberate modeling trade-off. Tier-first allocation is what creates the Pareto skew the engine is meant to manage, so the catalog is not re-stratified and no KPI is regenerated for cosmetic mix alignment.
- **Pareto:** the top 18.8% of SKUs (30) generate **73.5%** of unit volume; AX/AY CV is held in the 0.22-0.45 envelope with 14-48 units/day.
- **Tiers:** AX 18 · AY 12 · BX 30 · BY 20 · CZ 80.
- **Master cartons:** P01/P02/P04 = 100 u; P03/P05/P06 = 50 u.
- **MOQs:** P01/P02/P03/P05 = 300 u; P04/P06 = 500 u. The aggregate PO floor is 5,000 u.
- **Scenario injection:** 3 critical, 4 penalty-band, 2 aged-cliff SKUs, tagged only in `generation_truth.csv`; flags never leak into production-shaped feeds.

The ingestion layer rejects duplicate catalog keys, orphan SKUs, negative inventory, invalid stockout flags, τ outside `[0,1]`, non-carton PO quantities, and missing files. See `src/data/ingestion.py`.

## 5. Decision engine overview

The engine runs four stages in `src/engine/`, with full equations and derivations documented in [`METHOD.md`](METHOD.md):

1. **Demand unconstraining (`unconstraining.py`):** treats observed sales as a thinned Poisson count process weighted by daily in-stock exposure $\tau_{it} \in [0,1]$. When a SKU has zero active days in the trailing 30-day window, the engine widens the window (30d → 90d → 365d) before falling back to cross-sectional sister-SKU imputation.
2. **Two-echelon safety stock and fee shield (`multiechelon.py`):** combines demand and lead-time variance across both lanes (3PL → FBA at 14 ± 3 days; factory → 3PL at 75 ± 10 days). Non-exempt hero SKUs get a 32-day FBA buffer (28-day Amazon fee threshold + 4-day cushion), and transfers round to master cartons without breaching the 120-day post-transfer age cap.
3. **Factory MOQ and 20' GP container knapsack (`container_knapsack.py`):** reconciles per-SKU MOQs (300-500 u), the 5,000-unit aggregate PO floor, and the 135-day DOS cap, then packs remaining container capacity via a greedy integer knapsack over Tier-A profit velocity per CBM (filling the baseline 20' GP to **28.770 / 28.8 CBM, 99.9%**).
4. **Fee-risk and removal payback audit (`fee_audit.py`):** prices 2026 Amazon Low-Inventory-Level Fees ($3,442.00 worst-case 30-day exposure) and Aged Inventory Surcharges ($38.63/month), recommending `EXECUTE REMOVAL` only when removal payback is ≤ 12 months and `DISCOUNT 25% NOW` otherwise.

### Estimator backtest (nine walk-forward cutoffs)

Scored against latent pre-truncation FBA demand (`python -m src.diagnostics.estimator_backtest`):

| Estimator | Mean bias | Mean WAPE | Worst WAPE | Censored-subset WAPE |
| :--- | ---: | ---: | ---: | ---: |
| **Shipped ladder (30d → 90d → 365d → sister)** | **+0.5%** | **1.1%** | **2.4%** | **39.5%** |
| Naive run-rate (sales / 30) | −4.5% | 4.5% | 15.3% | 100.0% |
| κ=7 credibility blend | +5.8% | 7.0% | 13.3% | 318.5% |
| Sister prior only | +6.3% | 10.3% | 25.3% | 318.5% |

The naive rule treats stockout days as zero demand, and the κ=7 blend explodes on fully depleted SKUs when their whole family is dark. Widening the exposure window before extrapolating cuts censored-subset WAPE from 318.5% to 39.5%. Full derivations are in [`METHOD.md`](METHOD.md).

## 6. Unit economics: healthy FBA vs penalized FBA vs Shopify DTC

Inventory policy is only defensible if it is connected to contribution margin. The table below prices one unit of the flagship **P01 Aero Packing Cube** (MSRP \$40.00, FOB \$4.20, landed \$5.15) in three operating states: FBA with healthy days of supply, FBA inside the <14-day penalty band, and Shopify DTC fulfilled from the 3PL.

| Unit P&L line | Healthy FBA | Penalized FBA (<14d) | Shopify DTC |
| :--- | ---: | ---: | ---: |
| Gross retail price (MSRP) | \$40.00 | \$40.00 | \$40.00 |
| Promotional / welcome discount | \$0.00 | \$0.00 | −\$2.00 (5.0%) |
| **Net realized revenue** | **\$40.00** | **\$40.00** | **\$38.00** |
| FOB factory cost | −\$4.20 | −\$4.20 | −\$4.20 |
| Ocean freight, duty, 3PL putaway | −\$0.95 | −\$0.95 | −\$0.95 |
| FBA inbound LTL transfer | -\$0.45 | -\$0.45 | - |
| **Gross margin after landed COGS and FBA inbound** | **\$34.40** | **\$34.40** | **\$32.85** |
| Marketplace referral / payment fee | −\$6.00 (15%) | −\$6.00 (15%) | −\$1.40 (2.9% + \$0.30) |
| Pick, pack and outbound fulfillment | −\$3.15 (FBA small standard) | −\$3.15 (FBA small standard) | −\$6.20 (3PL pick \$1.65 + postage \$4.55) |
| **Low-Inventory-Level fee** | \$0.00 | **−\$0.89** | N/A |
| Monthly storage and aged surcharge | −\$0.02 | −\$0.01 | −\$0.01 |
| Returns processing and shrinkage | −\$1.35 (8.8%) | −\$1.35 (8.8%) | −\$0.95 (6.2%) |
| Paid media / customer acquisition | −\$4.80 (12% TACoS) | −\$4.80 (12% TACoS) | −\$11.50 (paid-social CPA) |
| **Net contribution profit per unit** | **\$19.08** | **\$18.20** | **\$12.79** |
| **Contribution margin** | **47.7%** | **45.5%** | **33.7%** |

**Assumption ledger: what is a policy constant and what is a benchmark.**

- **From `src/config.py`:** Amazon referral **15%** (`AMAZON_REFERRAL_RATE`), low-inventory surcharge **\$0.89** at <14 days (`LOW_INVENTORY_FEE_US`), DTC welcome discount **5%** (`DTC_WELCOME_DISCOUNT`), DTC payment fee **2.9% + \$0.30** (`DTC_PAYMENT_FEE_RATE`, `DTC_PAYMENT_FIXED_FEE`). The fee is zero in the healthy state because effective HDoS is at or above 28 days.
- **From the research dossier, not a config constant:** FBA fulfillment **\$3.15/unit** (small standard, ≤4 oz) and 3PL pick-and-post **\$6.20/unit** (\$1.65 pick + \$4.55 postage). These are the only two fulfillment lines not stored in `src/config.py`; they are held constant across the FBA states so the comparison isolates **platform policy**, not vendor negotiation. The underlying research dossier is kept private and is not part of this repository.
- **Other dossier benchmarks:** storage/aged \$0.02, \$0.01 and \$0.01; returns 8.8%, 8.8% and 6.2%; acquisition 12% TACoS, 12% TACoS and an \$11.50 CPA. They are explicit assumptions, not audited actuals.
- **Scope:** per-unit contribution before fixed overhead, depreciation, FX and corporate payroll. P01 is used because it is the highest-volume family; other families have different retail and landed costs and would move the levels, not the ranking. All percentages are of gross MSRP except the DTC margin, which is stated on net realized revenue of \$38.00.

**Reading the result.** One week inside the <14-day band costs **\$0.88 per unit**, or **4.6% of healthy contribution**, which is exactly why this week's transfer exposure is **\$3,442.00**. That is the economic value of the 32-day policy shield. Shopify DTC earns **\$6.29 less per unit** than healthy FBA, but the gap is not caused by fulfillment alone: paid media is **\$6.70 higher** and 3PL postage is **\$3.05 higher**, partly offset by the absence of the 15% referral fee. DTC is therefore a **margin-mix and customer-ownership decision**, while the FBA shield is **cheap insurance against a known, dated penalty**. The engine optimizes the second; the first belongs to the commercial strategy.

## 7. The Excel sign-off workbook

`outputs/Weekly_Operations_Replenishment_Model.xlsx` contains six tabs, five Excel tables, 21 named policy controls and **8,048 live formulas** (Excel reports 8,070 because four merged ranges inherit their anchor's formula). The Python engine is the single source of truth for policy decisions: unconstrained demand, safety stock, fee shields, ROP/S_max, age-safe carton targets and the container allocation are written as engine outputs. The workbook keeps the arithmetic auditable: units, CBM, fee exposure, alerts, MOQ/DOS checks and every KPI aggregate are live formulas over those decisions.

| Tab | Purpose | Representative live formulas |
| :--- | :--- | :--- |
| `00_Exec_Control_Tower` | KPI cockpit, integrity checks, risk register, approval control | `COUNTA(tbl_Catalog[sku_id])`, `SUM`, `COUNTIF`, `CBM_20GP` |
| `01_Catalog_&_Parameters` | 160-SKU catalog plus policy controls (`B3:B12`, `F3:F12`) | Named ranges drive every other tab |
| `02_Demand_Unconstraining` | Naive vs active-day vs sister vs fallback pool, σ, uplift | Naive and DTC rates in `G5`/`O5`, uplift and exposure checks `T5:X5`; `K5` is the engine's shipped velocity (ladder `H5` → `Y5` → `J5`) |
| `03_FBA_Nivel1_Transfer` | SS₁, shield, ROP/Smax, age-safe carton transfer, fee exposure | Transfer `MIN(R5,Q5) × carton_qty` in `S5`; exposure `Z5`; carton check `AB5` |
| `04_Factory_Nivel2_PO_&_CBM` | SS₂, ROP₂/Smax₂, MOQ reconciliation, top-up, CBM and status | `LET` + `CEILING.MATH` in `P5`; `DOS_Cap` status in `Z5` |
| `05_Fee_Risk_Audit` | Low-inventory and aged fee exposure, removal payback, recommendation | `AIS_Payback` in `S5`; `EXECUTE REMOVAL` / `DISCOUNT 25% NOW` |

Key controls include `L1_Mean`, `L1_Std`, `L2_Mean`, `L2_Std`, `Shield_Days`, `Age_Cap`, `CBM_20GP`, `CBM_40HC`, `DOS_Cap`, `Kappa_Cred`, `Gamma_Cannib`, `Fee_Threshold`, `Removal_Fee`, `AIS_Payback`, `Aggregate_MOQ`, `TopUp_Reserve`, and `Snapshot_Date`.

The workbook is saved with `fullCalcOnLoad = True` and `forceFullCalc = True`. Formula cells have no cached values, so **Excel recalculates them on open**; a non-calculating viewer may show blanks until that happens. Future Excel functions are stored with the required `_xlfn.` prefix, and `LET` parameters additionally carry Excel's `_xlpm.` marker.

Native recalculation is not part of CI because it requires a desktop Excel installation. It was nevertheless verified manually on **Excel 16.0 (build 20527)** via COM: the workbook opens without repair, all 8,048 formulas survive an open/save cycle, the KPI cockpit resolves to the same 53 / 8 / \$3,442 / 147 / 11,450 figures as the engine, and `LET` / `XLOOKUP` / `CEILING.MATH` return values. In CI, all 8,048 formulas are parsed with the `formulas` library after normalizing structured table references; the suite also verifies required functions, table/column integrity, SKU alignment, conditional formatting and approval controls.

## 8. Repository layout

```text
omnichannel-inventory-control-tower/
├── main.py                          CLI entry point
├── METHOD.md                        full mathematical specification and derivations
├── DECISIONS.md                     choice record: alternatives rejected and their cost
├── requirements.txt                 pinned runtime + test dependencies
├── LICENSE                          MIT
├── .gitignore                       Python caches, local env, secrets
├── src/
│   ├── config.py                    policy constants, 2026 fee schedules, lanes
│   ├── data/
│   │   ├── generator.py             deterministic feeds, 4-D matrix, scenarios
│   │   ├── ingestion.py             typed loaders + referential integrity gates
│   │   └── database.py              DuckDB 3NF tables and audit views
│   ├── engine/
│   │   ├── unconstraining.py        τ, sister imputation, widening-window ladder, Tobit
│   │   ├── multiechelon.py          variance, SS₁/SS₂, shield, ROP, cartonization
│   │   ├── container_knapsack.py    MOQ reconciliation, factory PO, FCL knapsack
│   │   ├── fee_audit.py             low-inventory + aged fee audit, payback
│   │   └── pipeline.py              orchestration and summary KPIs
│   └── deliverables/
│       ├── excel_generator.py       six-tab workbook: engine decisions + live arithmetic
│       └── briefing_report.py       Markdown executive briefing
├── tests/                           65 tests across data, engine, ingestion, knapsack, Excel, CLI, regressions
├── data/raw/                        six generated ERP feeds
├── data/processed/                  engine outputs, truth table, JSON summaries
├── outputs/                         workbook + briefing
└── assets/diagrams/                 SVG + PNG exports and their .mmd sources
```

### Library use

The engine is importable without the CLI:

```python
from src.engine.pipeline import run_pipeline
from src.deliverables.excel_generator import build_workbook

result = run_pipeline(persist=True)
build_workbook(result=result)

print(result["summary"]["fee_exposure_usd"])
```

To materialize the relational warehouse:

```python
from src.data.database import build_database
build_database()   # -> data/processed/control_tower.duckdb
```

## 9. Reproducibility and testing

> **Before opening the workbook outside Excel.** The `.xlsx` is saved with `fullCalcOnLoad`, so Excel 365 (desktop) recalculates its 8,048 live formulas on open. Formula cells carry no cached values: Google Sheets, GitHub's file preview, macOS QuickLook or any non-calculating viewer may show blank cells or unresolved `_xlfn.` functions. For a viewer-agnostic read, use `outputs/Weekly_Executive_Briefing.md` and the CSVs/JSON in `data/processed/`; they carry the same KPIs.

- **Seed:** 42 (`config.SEED`); repeated `--generate-data` runs are byte-identical.
- **Snapshot:** fixed at 2026-10-25 so all artifacts and tests are stable.
- **Test isolation:** pytest generates feeds, pipeline outputs and the workbook in a temporary directory; it never mutates the committed `data/` or `outputs/`.
- **Suite:** **65 passed** on Python 3.11.9 with pandas 2.3.2, NumPy 2.3.3, openpyxl 3.1.5, formulas 1.3.4, DuckDB 2.0.0 and pytest 8.4.2.

Coverage highlights:

- deterministic catalog, 4-D shares, Pareto/tier envelopes, exactly 3/4/2 scenarios;
- ingestion identity `opening − sales = closing`, orphan rejection, carton-exact POs;
- unconstraining primitives, critical-scenario recovery, σ floors/caps, reproducibility;
- variance decomposition and lead-time dominance (>0.85 for AX at L1, >0.93 at L2);
- fee schedule bands, aged cliffs and unit floors, fee audit reconciliation;
- SKU MOQ, aggregate PO floor, 135-day cap, carton multiples, ≤28.8 CBM fill, Tier-A greedy ranking;
- workbook tabs, tables, named controls, formula population, formula parseability, approval control;
- all four CLI workflows.

Run a focused slice with, for example:

```powershell
python -m pytest tests/test_engine.py -q
python -m pytest tests/test_excel_workbook.py -q
```

## 10. Assumptions and limits

- **Synthetic telemetry, real arithmetic.** The feeds are generated, not an audited company ledger. The value is in the decision logic, constraints and reproducibility, not in claiming a real P&L.
- **One 3PL, one factory lane, USD, weekly ocean cadence.** Multi-warehouse, multi-currency and air-freight optimization are out of scope.
- **Fee schedules are policy inputs.** The 2026 Amazon fee table is centralized in `src/config.py`; verify current published tariffs before production use.
- **Unit economics are a benchmark, not an audited P&L.** The healthy/penalized/DTC comparison in section 6 combines config policy constants with the research dossier's fulfillment, returns and acquisition-cost assumptions; it excludes fixed overhead, depreciation and FX.
- **The workbook is an Excel 365 artifact.** `LET`, `XLOOKUP` and `CEILING.MATH` require a modern Excel build. Static viewers will not calculate it.
- **No live ERP/Amazon/Shopify connectors.** The CSV contract is intentionally production-shaped so exports can be dropped into `data/raw/`; authentication and API pagination are deliberately excluded.
- **Native Excel recalculation is not executed in CI.** It was validated manually on Excel 16.0 via COM; formula grammar and structure are tested, and the deterministic Python engine is the numerical source of truth.
- **Scenario counts versus operational counts.** Exactly 3/4/2 stress cases are injected and tagged in truth data; the KPI “HDoS < 14d” is a fleet-wide operational count and can be larger.

## 11. Documentation

This README is the operating overview. The full mathematical specification is in [`METHOD.md`](METHOD.md), the choice record is in [`DECISIONS.md`](DECISIONS.md), and static diagram exports are in [`assets/diagrams/`](assets/diagrams/README.md). The engine implementation lives in `src/engine/`, the workbook schema in `src/deliverables/excel_generator.py`, and the policy constants in `src/config.py`.

## License

MIT. See [LICENSE](LICENSE).

## Author

Jaime Pérez · [GitHub](https://github.com/magnumjpg) · [LinkedIn](https://www.linkedin.com/in/jaime-p%C3%A9rez-656919237/) · [jaimeperezgms@gmail.com](mailto:jaimeperezgms@gmail.com)
