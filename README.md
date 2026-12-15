# Marine Winch Workshop — Supply Chain, Procurement & Capacity Analytics (Aug–Nov 2026)

**Tools:** Microsoft Excel (Relational Data Modeling, `SUMIFS`, `AVERAGEIFS`, `COUNTIF`, Dynamic KPI Cards, Executive Charting)  
**Domain:** Manufacturing Operations, Inventory Control, Procurement & Finite Capacity Scheduling  
**Currency Standard:** Canadian Dollar (`CAD`, converted at `1 CAD = 18,500 VND`)

---

## 1. Business Context & Project Scope

This case study models real operational and purchasing data from **DIEP GIA CM Co., Ltd.**, a family-owned marine winch manufacturing workshop in Vietnam (`500 m²` total floor area: `240 m²` machining/steel prep zone and `260 m²` assembly bay). 

Having previously worked on-site in purchasing and shop-floor operations before relocating to Halifax, NS, I continue supporting the workshop remotely with purchase order tracking, bill-of-materials (BOM) standardization, and operational documentation. To benchmark workshop performance for North American supply chain roles, I consolidated August–November 2026 production records into an **8-table relational Excel model** and standardized all unit costs into **CAD**.

---

## 2. Executive Dashboard & Summary Views

### Executive Operations Dashboard

<img width="2814" height="998" alt="dashboard" src="https://github.com/user-attachments/assets/93adfcb6-9889-4430-8156-248d89a5a2fa" />

### Operational & Financial Summary Tables

<img width="2738" height="1076" alt="summary" src="https://github.com/user-attachments/assets/c1c0f44f-7735-43fb-aa1c-5ace60b0705f" />
![Uploading summary.png…]()

---

## 3. Relational Workbook Architecture (10 Tabs)

The workbook separates reporting views from normalized operational logs to maintain single-source-of-truth integrity:

| Tab Name | Layer | Records | Purpose |
| :--- | :--- | :---: | :--- |
| **`Dashboard`** | Reporting | 4 KPIs, 3 Charts | Executive view of spend, on-time delivery, bay load, and scrap recovery |
| **`Summary`** | Reporting | 3 Aggregated Tables | Formula-driven rollups by work order batch and supplier tier |
| **`Item_Master`** | Master Data | 18 SKUs | Standardized material catalog (structural steel, OEM drivetrains, hardware) |
| **`Vendor_Master`** | Master Data | 4 Entities | External suppliers (`VND-01` to `VND-03`) and internal machining center |
| **`Product_BOM`** | Engineering | 18 Lines | Per-unit material requirements including ~15% steel cutting allowance |
| **`Work_Orders`** | Production | 3 Batches | Production schedule across `WO-2026-08`, `WO-2026-10`, and `WO-2026-11` |
| **`Purchase_Orders`** | Procurement | 29 POs | Order dates, quoted vs. actual lead times, and spend (`$83,426.29 CAD`) |
| **`Receiving_NCR_Log`** | Quality / QC | 9 Inspections | Goods receipt checks, non-conformance tracking, and rework costs |
| **`Steel_Scrap_Log`** | Yield / Cost | 15 Entries | Gross vs. net steel consumption and off-cut salvage recovery (`~1/3` cost) |
| **`ShopFloor_Weekly_Log`** | Capacity | 10 Weeks | Weekly bay occupancy tracking active builds vs. customer-held units |

---

## 4. Key Analytical Findings & Operational Decisions

### A. Finite Capacity & 2-Wave Rolling Schedule (`500 m²` Floor Constraint)
* **Effective Capacity Bottleneck:** While the assembly bay holds a maximum of **6 winches**, **2 completed customer-held units** (`4.5T` and `5.2T` winches awaiting narrow slipway transport) occupied 2 bays throughout the period, reducing available build capacity to **4 bays**.
* **Rolling Wave Execution:** Rather than overloading the floor with a 7-unit (`3.5T` winch) contract simultaneously, production was split into two synchronized waves—running **`WO-2026-10` at 83.3% utilization (`5/6` units)** and **`WO-2026-11` at 100.0% (`6/6` units)**—with material deliveries phased to prevent yard congestion.

### B. ABC Supplier Concentration & Buffer Management
* **High-Spend Drivetrain Risk (`VND-01`):** Across **29 Purchase Orders (`$83,426.29 CAD`)**, the OEM Gearbox & Brake Distributor accounted for **61.6% of total spend (`$51,351.34 CAD`)** across 9 POs, with lead times averaging **11.9 days** (swinging from 7 days stocked to 22 days during market shortages).
* **NCR Containment Without Late Delivery:** Maintaining a **7–9 day pre-delivery buffer** achieved an **86.2% On-Time Delivery rate (`25/29` POs)** and absorbed a **3-day in-house rework (`NCR-2026-01`, `$243.24 CAD` internal cost, `$0` vendor penalty)** when 4 gearboxes arrived with reversed input-shaft orientation.
* **Tier B & C Stability:** Structural Steel (`VND-02`, 14 POs, `35.5%` spend) averaged **3.4 lead days**, while Local Hardware (`VND-03`, 6 POs, `3.0%` spend) was replenished spot-on in **1.0 day** to avoid shop-floor pilferage.

### C. Structural Steel Off-Cut Yield & Working Capital Recovery
* **Gross vs. Net Planning:** Ordering ~15% gross cutting allowance across 5 structural steel SKUs prevented mid-batch stockouts across **23,500 kg** of net fabricated steel.
* **Bulk Scrap Salvage:** Selling **4,150 kg** of off-cut steel (`đề-xê`) at approximately one-third of original purchase price recovered **`$1,506.85 CAD`** in cash, kept the `240 m²` machining zone clear, and improved net scrap loss efficiency from **68.5%** (`WO-2026-08`) to **65.4%** (`WO-2026-11`) through larger batch consolidation.
