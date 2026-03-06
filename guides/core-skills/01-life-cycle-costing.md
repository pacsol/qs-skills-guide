# 01 — Life Cycle Costing

## Overview

Life cycle costing (LCC) — also called whole-life costing — is the assessment of the total cost of a building or asset over its entire life, from inception through operation, maintenance, and eventual disposal. It moves the conversation beyond capital cost to consider the true cost of ownership.

A building that costs less to construct but more to run may represent poor value. The QS who can quantify whole-life cost gives clients a far more powerful basis for decision-making — particularly on public sector projects, PFI/PPP schemes, and owner-occupied buildings where the client bears operational costs long term.

---

## Core Concepts

### Components of Whole-Life Cost

| Component | Timeframe | Examples |
|---|---|---|
| **Capital cost** | Construction period | Construction works, professional fees, land, statutory costs |
| **Operational cost** | Building life | Energy, cleaning, security, management, rates, insurance |
| **Maintenance cost** | Building life | Planned preventive maintenance, reactive repairs |
| **Replacement cost** | Building life | Component replacement at end of service life (roof, M&E, finishes) |
| **Residual value** | End of life | Sale value, demolition cost, site remediation |
| **Disposal cost** | End of life | Demolition, waste disposal, decommissioning |

### The Time Value of Money

Costs incurred in the future are worth less in today's terms. LCC uses discounting to convert future costs to present values:

**Present Value = Future Cost / (1 + r)^n**

Where:
- r = discount rate (typically 3.5% for public sector per HM Treasury Green Book)
- n = number of years until the cost is incurred

**Example:**
- Roof replacement cost in Year 25: £200,000
- Discount rate: 3.5%
- Present value: £200,000 / (1.035)^25 = £84,660

### Study Period

The study period is the timeframe over which LCC is calculated. Common periods:

| Building Type | Typical Study Period |
|---|---|
| Commercial offices | 25–30 years |
| Residential | 30–60 years |
| Schools | 30–60 years |
| Hospitals | 30–60 years |
| Infrastructure | 60–120 years |

The study period should reflect the client's expected period of ownership or occupation, not necessarily the building's physical life.

### Discount Rate

The discount rate significantly affects results:

- **Higher rate**: Future costs are worth less today; favours low capital cost options
- **Lower rate**: Future costs retain more value; favours durable, low-maintenance options
- **HM Treasury**: Recommends 3.5% for years 0–30, declining to 3.0% for years 31–75
- **Private sector**: Often uses a higher rate reflecting the cost of capital (6–10%)

---

## Process & Methodology

### Step 1: Define the Purpose and Scope

Before starting, clarify:

- What decision does the LCC need to support? (Option comparison, budget setting, value assessment)
- What is the study period?
- What discount rate will be used?
- Which cost categories are included? (Capital only, or capital + operational + maintenance + replacement)
- What level of accuracy is required?

### Step 2: Identify the Options

LCC is most useful when comparing alternatives:

| Decision | Options |
|---|---|
| Facade material | Brick vs. composite cladding vs. curtain walling |
| Heating system | Gas boiler vs. heat pump vs. district heating |
| Floor finish | Carpet tile vs. vinyl vs. polished concrete |
| Roof covering | Single-ply membrane vs. standing seam metal vs. green roof |
| Window specification | Aluminium double-glazed vs. timber triple-glazed |

### Step 3: Gather Cost Data

For each option, establish:

**Capital cost:**
- Construction cost from first-principles estimate or supplier quotation

**Operational cost:**
- Energy consumption data (from design calculations, benchmarks, or manufacturer data)
- Cleaning costs (frequency, method, access requirements)
- Management costs (staffing, systems, contracts)

**Maintenance cost:**
- Planned maintenance schedule (what, when, how much)
- Reactive maintenance allowance (based on benchmarks or historical data)
- Access costs (scaffolding, cradles, rope access)

**Replacement cost:**
- Component service life (from manufacturer data, BCIS, CIBSE, or experience)
- Replacement cost at current prices
- Associated disruption cost (decant, temporary provisions)

**Sources of service life data:**
- BCIS Component Life Expectancy Data
- CIBSE Guide M: Maintenance Engineering and Management
- BS ISO 15686: Buildings and Constructed Assets — Service Life Planning
- Manufacturer warranties and guarantees

### Step 4: Build the LCC Model

Structure a spreadsheet model:

| Year | Capital | Energy | Maintenance | Replacement | Total (Nominal) | Discount Factor | Total (PV) |
|---|---|---|---|---|---|---|---|
| 0 | £450,000 | — | — | — | £450,000 | 1.000 | £450,000 |
| 1 | — | £12,000 | £3,500 | — | £15,500 | 0.966 | £14,976 |
| 2 | — | £12,000 | £3,500 | — | £15,500 | 0.934 | £14,470 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 15 | — | £12,000 | £8,000 | £45,000 | £65,000 | 0.597 | £38,805 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 30 | — | £12,000 | £3,500 | — | £15,500 | 0.356 | £5,518 |
| **Total** | **£450,000** | **£360,000** | **£135,000** | **£90,000** | **£1,035,000** | | **£742,000** |

### Step 5: Compare Options

Present the comparison clearly:

| Metric | Option A: Brick | Option B: Composite | Option C: Curtain Wall |
|---|---|---|---|
| Capital cost | £450,000 | £380,000 | £620,000 |
| NPV of operational costs | £185,000 | £210,000 | £145,000 |
| NPV of maintenance costs | £78,000 | £95,000 | £55,000 |
| NPV of replacement costs | £29,000 | £62,000 | £18,000 |
| **Total NPV (30 years)** | **£742,000** | **£747,000** | **£838,000** |
| Annual equivalent cost | £34,200 | £34,400 | £38,600 |

### Step 6: Sensitivity Analysis

Test how sensitive the results are to key assumptions:

- What if energy costs increase at 5% per year instead of 3%?
- What if the discount rate changes?
- What if the component life is shorter or longer than assumed?
- What if maintenance costs are higher than benchmarked?

If the ranking of options changes under reasonable variations in assumptions, flag this to the client.

---

## Tools & Techniques

### Annual Equivalent Cost

Convert NPV to an annual cost for easier comparison between options with different study periods:

**Annual Equivalent = NPV × [r / (1 - (1 + r)^-n)]**

This allows like-for-like comparison when options have different lifespans.

### Simple Payback Period

For quick screening, calculate when the additional capital cost of a more expensive option is recovered through operational savings:

**Payback = Additional capital cost / Annual saving**

Useful but limited — it ignores the time value of money and costs after the payback period.

### Replacement Cycle Scheduling

Map out when each component will need replacement over the study period:

| Component | Service Life | Replacement Years | Cost (Current) |
|---|---|---|---|
| Roof covering | 25 years | Year 25 | £180,000 |
| Boiler plant | 20 years | Year 20 | £120,000 |
| Lift refurbishment | 15 years | Years 15, 30 | £85,000 |
| Internal decoration | 7 years | Years 7, 14, 21, 28 | £45,000 |
| Carpet replacement | 10 years | Years 10, 20, 30 | £65,000 |

### Occupancy Cost Benchmarking

Compare predicted occupancy costs against benchmarks:

- RICS Building Maintenance Information (BMI)
- CIBSE Benchmarks for energy consumption
- BSRIA occupancy cost data
- Client's own historical data from similar buildings

---

## Common Pitfalls

| Pitfall | Consequence | Prevention |
|---|---|---|
| Only considering capital cost | Poor long-term value; high operational burden | Always present whole-life cost for significant decisions |
| Using unrealistic service lives | Replacement costs over- or under-estimated | Use published data; validate with facilities managers |
| Ignoring disruption costs during replacement | True replacement cost understated | Include access, decant, and business interruption costs |
| Wrong discount rate | Results skewed towards or against future costs | Use the rate appropriate to the client (public vs. private sector) |
| Spurious precision | False confidence in results | Present ranges; carry out sensitivity analysis |
| Not inflating future costs | Operational costs understated in nominal terms | Apply appropriate inflation indices for energy, labour, materials |

---

## Progression by Level

### Graduate / Junior QS
- Understand the concept of whole-life costing and why it matters
- Know the components of life cycle cost
- Be able to apply basic discounting calculations
- Assist in gathering maintenance and replacement cost data
- Understand simple payback and annual equivalent cost

### Intermediate QS
- Independently prepare LCC comparisons for building components and systems
- Build LCC spreadsheet models with sensitivity analysis
- Source and apply service life data from published sources
- Present LCC findings to clients and design teams
- Integrate LCC into value engineering exercises

### Senior QS / Commercial Manager
- Lead LCC strategy for major projects and programmes
- Advise on the balance between capital expenditure and whole-life value
- Integrate LCC with sustainability and carbon assessment
- Set LCC methodology and standards for the organisation
- Present LCC analysis to boards, funders, and public sector clients

---

## Further Reading

- BS ISO 15686-5: Buildings and Constructed Assets — Service Life Planning — Life Cycle Costing
- RICS Guidance Note: Life Cycle Costing
- HM Treasury Green Book: Central Government Guidance on Appraisal and Evaluation
- CIBSE Guide M: Maintenance Engineering and Management
- BCIS: Component Life Expectancy Data
- BRE: Life Cycle Assessment and Costing Guidance
