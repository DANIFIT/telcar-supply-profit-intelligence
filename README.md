# Telcar Supply & Profit Intelligence (Cocoa, Cameroon)

> **Synthetic data, not Telcar internal data.** 500 simulated cocoa batches (January–July 2026) built for this portfolio project. Thresholds, prices and costs are model assumptions. Company context comes from published sources (below).

**Author:** Daniel Elombi · Data Analytics for Business Decision Making, Durham College (Oshawa, ON)  
**Tools:** Microsoft Excel (named ranges, SUMIFS/COUNTIFS, INDEX/MATCH, QA checks, charts) · Power BI (star schema, 44 DAX measures, 5 report pages)

![Quality & Risk page](images/quality.png)

## Business problem
Telcar Cocoa is Cameroon's largest cocoa exporter again in 2025/26 (40,631 t, 32.4% of national exports). In September 2025 it paused processing over bean quality (low fat, high acidity, debris). Management asks:

> **Where are quality and operational problems costing money between the farm and the export contract, and where should we act first?**

The model follows each batch from intake → quality tests → risk score → status → penalty, discount, sorting loss and rehandling → storage and shipment → sale → contribution margin → priority list.

## Key findings
1. **Poor quality cuts the margin on a tonne:** approved cocoa earns FCFA 495,120 per shipped tonne, high-risk 376,533 (−24%), rejected 252,029 (−49%).
2. **The South West drives the problem, worst in the rainy season:** 36.2% of intake but 65.5% of the cost of poor quality; its rejection rate rose from 5.4% (Jan–Apr) to 36.6% (May–Jul). Tombel Depot rejects 28.8% of batches.
3. **Farmers carry most of the cost:** poor quality cost FCFA 468.2m; penalties deducted from cooperatives recovered 77.1% of it.
4. **Traceability gaps are largest where quality is worst (South West):** GPS coverage 84.8% vs a 95% target (South West 71.4%); 2,373.81 MT need record remediation.
5. **One warehouse holds cocoa too long:** 2,946.97 MT stayed more than 14 days; Loum Hub averages 25.7 days.

**Overall:** intake 8,298.58 MT (91.0% of contracts) · sales FCFA 25.74bn · contribution margin FCFA 3.49bn (13.6%) · rejection rate 8.0%.

## Recommendation
Fix drying and intake checks at Tombel Depot, Kumba Central and Mamfe Hub before the next rainy season, map the missing farms, and clear the Loum Hub storage backlog. Those three centres (all in the South West) hold 65.5% of the cost of poor quality.

## What I built
- **Excel model:** 55-column fact table (21 inputs, 34 formulas), parameters with named cells, 5 dimension tables, 9 analysis sheets, an executive dashboard with formula-written key messages, an intervention tracker and **22 automated QA checks (all PASS)**.
- **Power BI:** star schema (1 fact, 5 dimensions), 44 DAX measures in display folders, helper tables for a COPQ build-up, a cost waterfall and a scenario chart, and a priority score per buying centre.
- **Checks:** every Power BI card reconciles to an Excel value; all 500 rows were recalculated independently.

| Supply & Procurement | Operations & Traceability |
|---|---|
| ![Supply](images/supply.png) | ![Operations](images/operations.png) |
| **Financial & Commercial** | **Action Priorities** |
| ![Financial](images/financial.png) | ![Priorities](images/priorities.png) |

![Excel dashboard](images/excel%20dashboard.png)

## Repository contents
| Folder | Contents |
|---|---|
| `workbook/` | Excel model (V3) |
| `powerbi/` | Power BI report (.pbix) and DAX measures (.txt) |
| `report/` | Portfolio report (PDF) |
| `images/` | Dashboard screenshots |

## Sources and boundaries
- Telcar exports 2025/26 and 2024/25: ONCC figures reported by [EcoMatin, 6 Aug 2026](https://ecomatin.net/cameroun-telcar-cocoa-redevient-leader-des-exportations-de-cacao-un-an-apres-sa-rupture-avec-cargill).
- Telcar quality pause, September 2025: [Food Business MEA](https://www.foodbusinessmea.com/telcar-cocoa-halts-processing-amid-cameroon-bean-quality-crisis/).
- **South West context:** the region is also affected by the Anglophone crisis (since 2017), with reports of abandoned farms, disrupted transport and levies on cocoa traders ([VOA Africa, Jun 2024](https://voaafrica.com/a/7642257.html); [MimiMefoInfos, Aug 2020](https://mimimefoinfos.com/amba-boys-force-kupe-muanenguba-cocoa-traders-storekeepers-to-make-financial-contributions-before-commencing-sales)). The synthetic data does not separate conflict effects from rainy-season weather.
- All batch-level data is synthetic. Quality thresholds are model parameters, GPS coverage is not proof of regulatory compliance, and the 25% quality-improvement scenario is illustrative, not a forecast.
