# Plan-to-Produce: Manufacturing Order Cycle
### SAP PP Capstone Project — Ritick Pandey (23053293)

**Program:** B.Tech CSE | **Course:** SAP BTP Developer | **Semester:** 6th  
**Institution:** Kalinga Institute of Industrial Technology (KIIT)

---

## Overview

This project implements the complete **Plan-to-Produce (P2P)** cycle using SAP Production Planning (PP) — from demand forecasting and MRP through production order execution, goods movements, and cost settlement. It replicates manufacturing workflows used by leading industrial enterprises, integrated with SAP MM, SAP FICO, and SAP SD.

---

## Problem Statement

Manufacturing enterprises without integrated ERP face:

- **Demand-Supply Mismatch** — Manual forecasting causes overproduction and stock-outs simultaneously
- **Material Shortages** — Disconnected procurement leads to unplanned production stoppages
- **No Real-Time Visibility** — Planners cannot track live order status or react to delays
- **Inaccurate Product Costing** — Actual material, machine, and labour costs go uncaptured
- **Manual Capacity Planning** — Scheduling without system data creates bottlenecks
- **No Variance Analysis** — Management cannot identify waste or improvement opportunities

---

## Process Flow

| Stage | Transaction | Description |
|---|---|---|
| Demand Planning | `MD61` | Planned Independent Requirements from forecast |
| MRP Execution | `MD01` / `MD04` | Net requirements calculation; planned orders generated |
| Production Order | `CO01` / `CO40` | Order created with BOM + Routing; released to shop floor |
| Goods Issue | `MIGO (261)` | Raw materials issued; stock reduced; cost posted to order |
| Confirmation | `CO11N` | Actual qty, machine time, labour time recorded |
| FG Receipt | `MIGO (101)` | Produced qty received into FG store at standard cost |
| Order Settlement | `KO88` | Actual vs standard cost compared; variances posted to CO |

---

## Key Transactions

### MD61 — Demand Planning
Monthly Planned Independent Requirements (PIRs) entered per material and plant, consumed automatically by customer orders from SD to prevent double-counting.

### MD04 — MRP Output
Stock/Requirements List showing PIRs, planned orders, purchase requisitions, and ATP quantities after MRP run.

### CO01 — Production Order
BOM-exploded production order with component availability check, routing attachment, and integrated capacity verification.

### MIGO (261) — Goods Issue
Raw materials withdrawn from warehouse, inventory reduced, and actual material cost posted to the production order in FI.

### CO11N — Production Confirmation
Actual yield, scrap, machine time, and labour time recorded per routing operation; triggers automatic finished goods receipt.

### KO88 — Order Settlement (Sample — Order 1000432)

| Cost Element | Std Cost (INR) | Actual Cost (INR) | Variance | Var % |
|---|---|---|---|---|
| Material Consumption | 8,50,000 | 8,62,400 | +12,400 | 1.46% |
| Labour (Direct) | 1,20,000 | 1,28,000 | +8,000 | 6.67% |
| Machine Overhead | 75,000 | 71,500 | -3,500 | -4.67% |
| Admin Overhead | 30,000 | 30,000 | 0 | 0.00% |
| **TOTAL** | **10,75,000** | **10,91,900** | **+16,900** | **1.57%** |

---

## Tech Stack

| Component | Technology |
|---|---|
| ERP Platform | SAP ECC 6.0 / S/4HANA |
| Production Planning | SAP PP |
| Materials Management | SAP MM |
| Finance & Controlling | SAP FICO |
| Master Data | BOM, Routing, Work Centre |
| Programming | ABAP |
| Database | SAP HANA / MaxDB |
| Dev Tool | SAP GUI / ABAP Workbench |
| Transport | SAP TMS (SE09) |

---

## Highlights

- **End-to-End Financial Traceability** — Every production event traced to its accounting document
- **Master Data Completeness** — BOM, Routing, and Work Centre configuration included
- **Variance Analysis Depth** — Cost category breakdown (price, usage, efficiency) in settlement
- **Cross-Module Integration** — PP linked with MM (inventory) and FICO (costing)

---

## Future Improvements

- **SAP S/4HANA & MRP Live** — Real-time MRP without batch planning runs
- **SAP Fiori Shop-Floor Apps** — Tablet-based confirmation for shop-floor operators
- **ML Demand Forecasting (SAP IBP)** — Replace manual PIR entry with statistical demand plans
- **IoT Production Monitoring** — Auto-capture machine cycle times via SCADA/IoT sensors
- **Digital Twin Integration** — Virtual scenario testing before live BOM or schedule changes
- **SAP Analytics Cloud Dashboard** — Interactive KO88 variance reporting with automated alerts

---

## Author

**Ritick Pandey** | Roll No. 23053293  
B.Tech CSE, 6th Semester  
Kalinga Institute of Industrial Technology (KIIT)
