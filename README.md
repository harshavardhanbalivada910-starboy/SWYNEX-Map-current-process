# Order Fulfillment Process — As-Is Process Map (Task 01)

## 1. Project Overview
This project maps the current (**As-Is**) order fulfillment workflow for a simulated business process improvement engagement using the supplied synthetic dataset (`practice-data-1.csv`, 160 records). The objective is to identify process stages, team handoffs, cycle times, and exception bottlenecks.

## 2. Tools & Folder Structure
* **Tools Used:** Microsoft Excel (Pivot Tables & data validation checks), Microsoft PowerPoint (As-Is swimlane & exception mapping).
* **Deliverables Structure:**
  * `input/practice-data-1.csv` — Original unmodified input dataset (160 records, 5 fields).
  * `input/data-dictionary-2.csv` — Original field definitions and constraints.
  * `output/working-analysis.xlsx` — Working spreadsheet containing raw data copy and stage/team summary Pivot Tables.
  * `output/as-is-process-map.pdf` — Visual As-Is process diagram showing sequential stages, shared team ownership/handoffs, and exception loops.
  * `validation/validation-template-1.csv` — Completed validation test log (`T01`, `T02`, `T03`).
  * `validation/*.png` — Visual evidence screenshots for all three test cases.

## 3. Workflow Steps & Key Findings
1. **Data Inspection & Setup:** Preserved original input files untouched in `input/` and created a separate working workbook (`working-analysis.xlsx`) in `output/`.
2. **Quantitative Summary:** Summarized order volume, average `elapsed_hours`, team ownership, and exception rates:
   * **Stage 1 — Received:** 36 orders | Avg: 11.42 hrs
   * **Stage 2 — Processing:** 38 orders | Avg: 11.16 hrs
   * **Stage 3 — Shipped:** 46 orders | Avg: 11.09 hrs
   * **Stage 4 — Complete:** 40 orders | Avg: 10.33 hrs
   * **Team Handoffs:** Orders move across a shared queue model across **Team A** (51 orders), **Team B** (61 orders), and **Team C** (48 orders), with every team handling orders across all four stages.
   * **Exception Bottleneck:** Only **34.4%** (55 orders) complete without exceptions (`none`), while **65.6%** experience either `missing detail` (54 orders / 33.8%) or `delayed` (51 orders / 31.9%).
3. **Process Mapping:** Built the As-Is process diagram (`as-is-process-map.pdf`) illustrating forward stage progression, cross-team handoffs, and rework loops triggered by exceptions.
4. **Validation Testing:** Executed and captured screenshot evidence for normal data (`T01`), missing/empty stage input (`T02`), and negative `elapsed_hours` constraint violation (`T03`).

## 4. Assumptions
* **Snapshot Data Model:** Each row represents a single snapshot of an order's current stage at the time of capture rather than a longitudinal event log tracking the same order across multiple timestamps.
* **Elapsed Hours Definition:** `elapsed_hours` reflects cumulative hours spent in the recorded stage at the time of snapshot capture.
* **Shared Queue Handoffs:** Because all three teams appear in every stage, teams operate on a shared or dynamic handoff model rather than strict stage-locked silos.
* **Sequential Flow:** Orders follow a standard linear progression (`received` -> `processing` -> `shipped` -> `complete`) with rework loops when exceptions occur.

## 5. Limitations
* **No Stage-to-Stage Timestamps:** Because individual start and end timestamps are absent, exact queue wait times during team-to-team handoffs cannot be isolated.
* **No Root-Cause Granularity:** The `exception` column categorizes issues broadly (`missing detail`, `delayed`) without capturing underlying reasons (e.g., carrier delay vs. incomplete customer address).
* **Synthetic Sample Size:** Analysis is based on 160 fictional records and requires production event logs before implementing automation or SLA changes.
*This is final report
