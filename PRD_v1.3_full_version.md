
# Project Requirements Document (PRD) — v1.3
**Bakery Costing & Pricing App**  
**Updated:** Feb 23, 2026 (Atlantic)

---

## 1. Executive Summary
This application provides a complete costing & pricing system for small bakeries, replicating (and improving) the logic, inputs, and outputs of the Excel workbook `Planilha de precificação_NOVA.xlsx`. It computes ingredient costs, labor, overheads, packaging, sales & marketing, profit, taxes, scaling by pan size, and unit-level pricing for retail/wholesale. citeturn2search1

Key product decisions:
- **Overheads source:** Global default (5% heuristic **or** Overheads Module **or** Blend) **with per‑recipe override**. citeturn2search1
- **Pan‑size scaling:** Built‑in **size presets** (e.g., 20 cm = 1.56×; 10 cm = 0.39×) **plus** custom scaling. citeturn2search1
- **Sales & Marketing %:** Treated as a **cost** added **before profit** (industry‑standard cost‑plus), not as a markup after profit. (Decision for this PRD.)
- **Wholesale/Retail heuristics:** **Tenant‑level defaults** with **recipe‑level overrides**. (Workbook notes such as “coffee shop ≈3×; we sell at ≈1/3”.) citeturn2search1

---

## 2. Goals & Non‑Goals
### 2.1 Goals
- Accurately calculate **Materials**, **Labor**, **Overheads**, **Sales & Marketing**, **Profit**, **Tax**, and **final charge price** for bakery products. citeturn2search1
- Centralize **ingredient catalog** management with unit conversions and vendor tracking. citeturn2search1
- Provide **recipe scaling** (presets & custom) while preserving cost accuracy. citeturn2search1
- Offer templates for common products (cakes, brigadeiros, cookies). citeturn2search1
- Support **unit/wholesale & retail per‑unit pricing** scenarios used in select recipes. citeturn2search1

### 2.2 Non‑Goals (Phase 1)
- Inventory depletion & purchase orders.
- POS integrations, payments, invoicing.
- Multi‑warehouse stock.

---

## 3. Users & Personas
- **Owner/Baker** — inputs costs, creates recipes, sets prices, uses unit/wholesale guidance. citeturn2search1
- **Kitchen Staff** — consume scaled recipes; read‑only cost view. citeturn2search1
- **Sales/Account** — exports quotes with “You charge,” tax breakdown, unit pricing. citeturn2search1

---

## 4. Scope of Work
- **Ingredient Catalog** (from **Stock_price**): price, size, unit, conversion to grams, vendor, status; computed price per unit. citeturn2search1
- **Recipe Builder** (from **Template Page** & recipe sheets): sections *Massa*, *Recheio*, *Calda*, *Others*, **Packaging**; scaling. citeturn2search1
- **Cost Engine**: labor, overhead mode (global default + per‑recipe override), **sales & marketing as cost**, profit, tax; with/without‑tax views. citeturn2search1
- **Overheads Module**: monthly inputs → per‑cake allocation. citeturn2search1
- **Scaling**: pan‑size presets + custom. citeturn2search1
- **Unit/Wholesale & Retail**: tenant defaults with recipe overrides. citeturn2search1

---

## 5. Functional Requirements

### 5.1 Ingredient Catalog (Stock)
**Inputs**
- Name; **Price**; **Size (units)**; **Unit** (G, KG, ML, L, UND, etc.); **Conversion to grams**; **Vendor**; **Status** (OK / DOUBLE CHECK / MISSING PRICE); Notes. citeturn2search1
- Optional **density (g/mL)** for volume‑based items to aid mL→g conversions (workbook header links a converter). citeturn2search1

**Processing/Rules**
- Compute **price per base unit** (g/mL/each) = *Price ÷ Size*. Flag MISSING PRICE; warn on DOUBLE CHECK. citeturn2search1

**Outputs**
- Searchable ingredient list with **price per unit**, vendor, status; validation report for missing/ambiguous data. citeturn2search1

---

### 5.2 Recipe Builder & Template
**Inputs (per recipe)**
- **Recipe name**, **Category** (cake/brigadeiro/cookie). citeturn2search1
- **Hourly rate**, **Time (H)** (include meetings, shopping, baking, cleaning, packing). citeturn2search1
- **Ingredients** by section: *Massa*, *Recheio*, *Calda*, *Others*, **Packaging** — pick from catalog; enter **Amount** and **Obs/Notes**. citeturn2search1
- **Profit multiplier** (e.g., 1.3=30%; 1.0=no profit). citeturn2search1
- **Tax rate** (tenant default 15%; editable). Many sheets show 15% and provide a “without taxes” number. citeturn2search1
- **Overhead mode** (global default with override): **5% heuristic**, **Per‑cake**, **Blend**. citeturn2search1
- **Sales & Marketing %** (tenant default; override per recipe). *(New decision: treated as a cost before profit).* 
- **Scaling**: choose **Pan‑size preset** (e.g., 20 cm 1.56×; 10 cm 0.39×) or use **Custom** (base qty → target qty). citeturn2search1

**Processing / Calculation Order (Canonical)**
1. **Material Costs** = Σ(amount × price_per_unit). citeturn2search1
2. **Labor** = hourly_rate × time_hours. citeturn2search1
3. **Overheads** (mode chosen):
   - *Heuristic*: **0.05 × (Labor + Material Costs)** (as in sheet comments). citeturn2search1
   - *Per‑cake*: from Overheads Module. citeturn2search1
   - *Blend*: Per‑cake + contingency% × (Labor + Materials).
4. **Sales & Marketing Cost** *(NEW)*:  
   `SalesMarketingCost = SalesMarketing% × (Labor + Material Costs + Overheads)`  
   (SG&A modeled as cost before profit.)
5. **Subtotal** *(NEW definition)* = Materials + Labor + Overheads + SalesMarketingCost.
6. **Price_before_tax** = Subtotal × Profit_multiplier. citeturn2search1
7. **Price_with_tax** = Price_before_tax × (1 + tax_rate). (Show **with** and **without tax**.) citeturn2search1
8. **Scaling** applies to all ingredient amounts (and optionally to labor if user selects *Scale labor proportionally*). Output **Cost for New Quantity**.

**Outputs**
- **Material Costs**, **Labor**, **Overheads**, **Sales & Marketing Cost**, **Subtotal**, **Price (before tax)**, **Price (with tax)**, **You charge (with/without tax)**, **Cost for New Quantity** (if scaled). Mirrors workbook sections and labels. citeturn2search1

---

### 5.3 Overheads Module
**Inputs**
- Monthly line items (Electricity, Phone, Rent/Mortgage, Insurance, Advertising, Supplies, etc.) and **Average total cakes/orders per month**. citeturn2search1

**Processing/Rules**
- **Total per year** and **Total per month**.  
- **Per‑cake overhead** = Total per month ÷ Avg cakes/month (workbook currently shows Avg=1 → inflated per‑cake; app warns). citeturn2search1

**Outputs**
- Dashboard exposing **Per‑cake overhead** for Recipe Builder; warnings when average volume is too low. citeturn2search1

---

### 5.4 Unit • Wholesale • Retail Pricing
**Inputs**
- **Units produced (yield)**.  
- **Tenant defaults**: Retail multiplier, Wholesale multiplier, Sales & Marketing % (already applied as cost), Tax default.  
- **Recipe-level overrides** permitted. citeturn2search1

**Processing**
- After **Price_before_tax** is known:  
  - `UnitCost_preTax = Price_before_tax / UnitsProduced`  
  - `UnitPrice_retail_preTax = UnitCost_preTax × RetailMultiplier`  
  - `UnitPrice_wholesale_preTax = UnitCost_preTax × WholesaleMultiplier`  
  - If toggled, compute **with tax**: `UnitPrice_with_tax = UnitPrice_preTax × (1 + tax_rate)`

**Outputs**
- **Unit cost (pre‑tax)**, **Unit retail price (pre‑tax & with tax)**, **Unit wholesale price (pre‑tax & with tax)**, **Unit margin**. (Workbook notes include examples like coffee‑shop ≈3×, sell at ≈1/3.) citeturn2search1

---

### 5.5 Presets: Time, Complexity & Sizes
**Inputs**
- **Complexity presets** (Simple/Medium/Hard) with hour‑rate, hours, and task checklist (replying, consultation, baking, decorating, boxing, delivery). citeturn2search1
- **Pan‑size presets** 5–30 cm with multipliers (e.g., **20 cm 1.56×; 10 cm 0.39×**). Also available as manual custom scaling. citeturn2search1

**Outputs**
- One‑click application of complexity/time and pan‑size scaling to the recipe. citeturn2search1

---

## 6. Data Model (High‑Level)

### Ingredient
```
{id, name, unit, size_in_unit, price, price_per_base_unit, conversion_to_grams,
 vendor, status, density_g_per_ml?, notes}
```
(Fields derived from **Stock_price**.) citeturn2search1

### Recipe
```
{id, name, category, hourly_rate, time_hours,
 overhead_mode (heuristic|per_cake|blend), overhead_override_value?,
 sales_marketing_pct, sales_marketing_cost (derived),
 profit_multiplier, tax_rate,
 scaling_base_qty, scaling_target_qty, size_preset_id?,
 subtotal (derived), price_before_tax (derived), price_with_tax (derived),
 notes}
```
(Structure mirrors workbook recipe sheets and decision to include S&M as a cost.) citeturn2search1

### RecipeLineItem
```
{id, recipe_id, section (Massa|Recheio|Calda|Others|Packaging),
 ingredient_id, amount_used, unit, obs, computed_cost}
```
(Sections mirror workbook; packaging treated as ingredients.) citeturn2search1

### Overheads
```
{id, month, line_items[], total_per_year, total_per_month,
 avg_cakes_per_month, total_per_cake}
```
(Matches OVERHEADS sheet outputs.) citeturn2search1

### PricingPolicy (Tenant Defaults)
```
{tenant_id, retail_multiplier_default, wholesale_multiplier_default,
 sales_marketing_pct_default, unit_basis (before/after profit), tax_default}
```
(Heuristics come from workbook notes.) citeturn2search1

### PricingScenario (Recipe Overrides)
```
{recipe_id, units_output,
 retail_multiplier, wholesale_multiplier,
 per_unit_cost_pre_tax, per_unit_price_retail_pre_tax,
 per_unit_price_wholesale_pre_tax, per_unit_price_retail_with_tax?,
 per_unit_price_wholesale_with_tax?}
```
(Enables per‑recipe deviation from tenant policy.) citeturn2search1

### SizePreset
```
{id, name (e.g., "20 cm"), multiplier (e.g., 1.56), notes}
```
(Based on workbook guidance.) citeturn2search1

---

## 7. Calculation Specification (Canonical)
```
1) Material Costs = Σ(amount × price_per_unit)
2) Labor = hourly_rate × time_hours
3) Overheads =
   a) Heuristic: 0.05 × (Labor + Materials)
   b) Per‑cake: from Overheads Module
   c) Blend: Per‑cake + contingency% × (Labor + Materials)
4) SalesMarketingCost = SalesMarketing% × (Labor + Materials + Overheads)
5) Subtotal = Materials + Labor + Overheads + SalesMarketingCost
6) Price_before_tax = Subtotal × Profit_multiplier (≥ 1.0)
7) Price_with_tax = Price_before_tax × (1 + tax_rate)
8) Unit prices (optional): computed from Price_before_tax
9) Scaling: apply size preset or (target/base) to ingredient amounts; compute **Cost for New Quantity**
```
(Heuristic formula & scaling box mirror workbook notes and sheets.) citeturn2search1

---

## 8. UX Requirements
- **Dashboard:** KPIs (avg margin, top cost drivers), alerts for **MISSING PRICE** and **inflated per‑cake overhead** when Avg cakes/month is 1. citeturn2search1
- **Ingredients:** CRUD with converter helper; status badges; vendor; density input for mL→g. citeturn2search1
- **New Recipe Wizard:** choose template; select **Complexity** (loads hour rate & hours) and **Pan‑size preset** (loads multiplier); add ingredients; set **Profit**, **Tax**, **Overhead Mode**; enter **Sales & Marketing %** (defaulted). citeturn2search1
- **Recipe View:** cards for Materials, Labor, Overheads, **Sales & Marketing**, Subtotal, **You charge** (with/without tax). citeturn2search1
- **Overheads:** monthly grid; shows **Per‑cake** value selectable in recipes. citeturn2search1
- **Wholesale/Retail:** show tenant defaults and allow overrides; output per‑unit prices & margins. citeturn2search1
- **Internationalization:** EN/PT labels (e.g., *Massa, Recheio, Calda, Tamanho da Forma*). citeturn2search1
- **Print/Export:** PDF/CSV of recipe cards, quotes, and breakdowns. citeturn2search1

---

## 9. Non‑Functional Requirements
- **Performance:** recipe calc < 200 ms for 200 line items.
- **Security:** role‑based access; protect cost data.
- **Reliability:** autosave + versioning of recipes/ingredients.
- **Auditability:** price & recipe change history.
- **Localization:** currency = CAD default; configurable tax; EN/PT UI. citeturn2search1
- **Accessibility:** WCAG AA.
- **Data Portability:** CSV/XLSX import for **Stock_price** & recipes; export quotes. citeturn2search1

---

## 10. Validation & Business Rules
- **MISSING PRICE → hard block** recipe finalization; **DOUBLE CHECK → soft warning**. citeturn2search1
- Warn on unit mismatches (e.g., mL vs g without density). Provide converter hint mirroring workbook reference. citeturn2search1
- If **Avg cakes/month = 1**, warn that per‑cake overhead is inflated. citeturn2search1
- **Profit_multiplier ≥ 1.0**; **Tax** must be defined; must have **Material > 0 OR Labor > 0** to compute a price. citeturn2search1

---

## 11. Reporting & Analytics
- Ingredient price variance over time. citeturn2search1
- Margin by product (pre‑tax) and comparisons of **You charge**. citeturn2search1
- Overhead contribution analysis (Heuristic vs Per‑cake vs Blend) across recipes. citeturn2search1

---

## 12. Acceptance Criteria (Key)
1. **Overhead Mode (Global & Override)**  
   Tenant sets default mode (Heuristic/Per‑cake/Blend); recipe override works; totals change accordingly. Heuristic uses **5% × (Labor + Materials)**. citeturn2search1
2. **Pan‑size Presets + Custom**  
   Selecting **20 cm** applies **1.56×**; **10 cm** applies **0.39×**; ingredient amounts & totals update. Custom scaling via base→target also updates totals; show **Cost for New Quantity**. citeturn2search1
3. **Unit/Wholesale & Retail (Tenant Defaults + Overrides)**  
   Tenant sets **retail multiplier** (e.g., ≈3×), **wholesale** (e.g., ≈1/3), **S&M %**. Recipe overrides allowed; per‑unit outputs reflect overrides. citeturn2search1
4. **Workbook Parity Samples**  
   **Vanilla 15 cm**: Hourly rate 30; Time 1.5 → **Material ≈ 6.18**, **You charge ≈ 80.34**, **without taxes ≈ 69.86** (± rounding). **Chocolate BRIG**: replicate materials; show with/without tax; confirm unit‑pricing blocks. citeturn2search1

---

## 13. Assumptions
- Water‑like liquids ~1 g/mL unless conversion given; workbook includes **Conversion to G** column and a reference link. citeturn2search1
- Users will keep **Stock_price** up to date with receipts. citeturn2search1
- Tax regimes differ; tenant config controls tax rate. citeturn2search1

---

## 14. Risks & Mitigations
- **Unit conversion errors** → converter helper, canonical base units, validations. citeturn2search1
- **Overstated overheads** (low avg volume) → prominent Overheads nudge. citeturn2search1
- **Formula drift vs workbook** → golden sample tests (Vanilla, BRIG, etc.). citeturn2search1
- **Inconsistent pricing policy** → tenant defaults + per‑recipe overrides. citeturn2search1

---

## 15. Roadmap
**Phase 1 (MVP)** — Ingredient Catalog; Recipe Builder; Overhead Mode (global + override); Pan‑size presets + Custom scaling; S&M as cost; Profit/Tax; EN/PT; Exports. citeturn2search1  
**Phase 2** — Wholesale/Retail module; dashboards & analytics; density hints; change logs. citeturn2search1  
**Phase 3** — Advanced reporting; multi‑user roles; price history charts; optional API. citeturn2search1

---

## 16. Appendix A — Excel → App Mapping (Representative)
```
Excel: Stock_price → App: Ingredient { name, price, size_in_unit, unit, conversion_to_grams, vendor, status, density?, notes }
Excel: Template/Recipe sheets → App: Recipe { hourly_rate, time_hours, sections[], tax_rate, profit_multiplier, overhead_mode, sales_marketing_pct, totals, scaling, size_preset_id }
Excel: OVERHEADS → App: Overheads { monthly_items[], total_per_year, total_per_month, avg_cakes_per_month, total_per_cake }
Excel: List (Time/Complexity & Sizes) → App: Presets { complexity, hour_rate, hours, tasks[], sizes[] }
Excel: Chocolate BRIG (retail/unit notes) → App: PricingPolicy (tenant) + PricingScenario (recipe override)
```
(Fields & labels mirror workbook content and comments.) citeturn2search1

---

## 17. Appendix B — i18n Labels (EN ↔ PT)
- Batter **(Massa)**; Filling **(Recheio)**; Syrup **(Calda)**; Pan Size **(Tamanho da Forma)**; Notes **(Observações)**; Yield/Units **(Rendimento/Unidades)**; Unit cost **(Custo por unidade)**; Unit price **(Preço por unidade)**; With tax **(Com imposto)**; Without tax **(Sem imposto)**. citeturn2search1

---

*End of PRD v1.3.*
