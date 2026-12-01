# Cross-Enclave Executable Governance Benchmark: HTRC vs. FSRDC vs. OpenDP

**Research Question:** *How do three distinct legal-to-technical regimes—judicial Fair Use (HTRC), statutory confidentiality (U.S. Census FSRDC), and mathematical differential privacy (OpenDP / Tumult Analytics)—trade off technical enforcement rigor, researcher friction, and human gatekeeping?*

## Comparative Summary (18 Canonical Research Operations, 54 Verified Cells, 33 Primary Sources)

| Infrastructure | Legal / Formal Mandate | Mean Rigor (0–5) | Mean Friction (1–5) | Efficiency Ratio | Automated Tech Coverage | Human Review Burden | Policy-Only Gaps |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **[HTRC Data Capsules](https://github.com/htrc/HTRC-DataCapsules)** | *Authors Guild* Fair Use | `2.89` | `2.67` | `1.08` | `22.2%` | `55.6%` | `4` |
| **[U.S. Census FSRDC](https://www.census.gov/about/adrm/fsrdc/about/secure_rdc.html)** | Title 13 / Title 26 Statutory | `4.17` | `4.50` | `0.93` | `11.1%` | `83.3%` | `1` |
| **[OpenDP](https://github.com/opendp/opendp) / [Tumult Analytics](https://github.com/opendp/tumult-analytics)** | Formal `(ε, δ)` Privacy | **`4.67`** | `3.11` | **`1.50`** | **`94.4%`** | **`0.0%`** | `1` |

Grounded in [`HTRC-DataCapsules`](https://github.com/htrc/HTRC-DataCapsules), the [2026 FSRDC Disclosure Avoidance Methods Handbook](https://www2.census.gov/adrm/FSRDC/Resources/FSRDC-Disclosure-Avoidance-Methods-Handbook.pdf) & [Procedures Handbook](https://www2.census.gov/adrm/FSRDC/Resources/FSRDC-Disclosure-Avoidance-Procedures-Handbook.pdf), and [OpenDP](https://docs.opendp.org/en/stable/api/user-guide/combinators/privacy-filters.html) / [Tumult Analytics](https://docs.tmlt.dev/analytics/latest/topic-guides/privacy-budgets.html).

![Rigor Friction and Automation](charts/01_rigor_friction_and_automation.png)
![Efficiency and Policy Gaps](charts/02_efficiency_and_policy_gaps.png)
