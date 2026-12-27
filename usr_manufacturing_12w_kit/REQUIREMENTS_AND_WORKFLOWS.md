# USR Operations Suite — Requirements & Pre-Work Reference (`INT-26-L4VAVK`)

**Current Verified Score:** `6 / 120` (only Week 1 submitted; Weeks 2–12 locked)  
**Target:** `≥ 96 / 120` (`80%+`, **Distinction**) → need **≥ 8.2 / 10 average** on Weeks 2–12

---

## 1. Real End-to-End USR Operations Suite Workflows

USR Apps (`USR Inventory & Purchase`, `USR Manufacturing`, `USR Quality`) share **one unified database record** (zero re-keying):

```mermaid
flowchart LR
    A["USR Inventory & Purchase<br/>Item → Reorder → PO → GRN → Stock"] --> B["USR Manufacturing<br/>BOM → Work Order → Allocate → Shop-Floor → Output"]
    B --> C["USR Quality<br/>Inspection → Deviation → CAPA → Sign-Off → Audit Trail"]
```

### USR Manufacturing (Weeks 2–6)
1. **BOM Configuration:** Structured Bills of Materials (raw materials + sub-assemblies → finished item).
2. **Work Order Creation:** Schedule production runs from demand/sales orders.
3. **Material Allocation:** Auto-check **USR Inventory** to reserve/issue raw materials to the shop floor.
4. **Job Tracking & Execution:** Monitor work orders, routing steps, labor inputs, and assembly milestones.
5. **Production Output & Hand-off:** Log completed goods into inventory and flag rejects directly to **USR Quality**.

### Second App Options (Weeks 7–10)
- **USR Inventory & Purchase:** Item/warehouse setup → reorder/requisition trigger → Purchase Order (PO) → Goods Receipt & batch capture → ATP stock update.
- **USR Quality:** Inspection/parameter setup → deviation logging → CAPA initiation → approval sign-offs → audit trail generation.

---

## 2. Week-by-Week Requirement Summary (Process Only — Not Pre-Written)

| Week | Opens | What You Must Actually Do | Evidence to Capture |
| :-: | :---: | :--- | :--- |
| **2** | `2 Jan` | Sign in via **Google SSO**; test setup, items, warehouses/workstations & BOM screens | Screenshots of each configured screen + 2 bug/UX reports |
| **3** | `9 Jan` | Test Work Orders, MRP/allocation, shop-floor tracking, costing & exports | Screenshots + status transitions + 2 bug/UX reports |
| **4** | `16 Jan` | Run full flow: **PO/Stock → BOM → Work Order → Complete → Quality hand-off** | Start/mid/end screenshots + short walkthrough video |
| **5** | `23 Jan` | Edge-case bug hunt (blanks, negative qty, duplicates, date order, mobile width) | Screenshots of each error/layout issue + exact repro steps |
| **6** | `30 Jan` | Compare `usrinfo.tech/help/` guides vs. actual Manufacturing labels/steps | Side-by-side list of accurate vs. unclear/outdated doc items |
| **7–10** | `6 Feb – 27 Feb` | Repeat Weeks 2–6 pattern on **Second App** (`USR Inventory & Purchase` or `USR Quality`) | Screenshots, cross-app flow proof, bugs & help-guide audit |
| **11** | `6 Mar` | **Mini Project** (see requirements below) | Full fictional end-to-end demo + GitHub folder + screenshots |
| **12** | `13 Mar` | **Final Report** (compiled PDF/Markdown covering all 12 weeks) | Complete report, score summary, consolidated bug log & recommendations |

---

## 3. Recommended Mini Project Requirements (Week 11)
Define **one realistic fictional manufacturing scenario** (e.g., *Apex Electronics — assemble 100 LED Desk Lamps*):
- **Master Data:** 3–5 raw materials, 1 finished product, 1 vendor, 1 warehouse.
- **Procurement & Inventory:** Reorder trigger → Purchase Order → Goods Receipt with batch/qty.
- **Manufacturing:** Multi-item BOM → Work Order → material allocation → shop-floor milestones → finished goods output.
- **Quality:** Define 2–3 inspection parameters → log 1 simulated defect/reject → initiate a **CAPA** task → approve/close with audit trail.
- **Deliverables:** Screenshots of every stage + cost/quantity reconciliation table + 1 short narrated demo clip pushed to GitHub.

## 4. Recommended Final Report Requirements (Week 12)
1. **Executive Summary:** Track, duration, total screens tested, total bugs logged, overall UX rating.
2. **Coverage Matrix:** Every screen tested across `USR Manufacturing` + Second App.
3. **Consolidated Bug & UX Log:** Title, App, Severity, Repro steps (20+ chars), Expected vs. Actual, Screenshot link.
4. **Help Guide Audit:** Top documentation mismatches and suggested edits.
5. **Mini Project Case Study:** Summary of the Week 11 end-to-end scenario.
6. **Top Recommendations:** Concrete product/onboarding improvements (starting with the Week 1 `Work email *` student signup issue).
