# USR Manufacturing & Second App — Screen & QA Checklist

Use this checklist as you click through the practice company (`apps.usrinfo.tech`) starting **Week 2 (2 Jan 2027)**. Never use real personal or company data—use fictional test data only.

---

## Part A — USR Manufacturing Screens (Weeks 2–3)

### Core Setup & Master Data (Week 2)
- [ ] Practice company profile & settings configured
- [ ] Departments / workshops created
- [ ] Users & role permissions reviewed
- [ ] Raw materials / component items created
- [ ] Finished goods items created
- [ ] Bill of Materials (BOM) created & saved
- [ ] Workstations / machines / shifts checked
- [ ] Search, sort, pagination & filter controls tested

### Operations, Shop-Floor & Costing (Week 3)
- [ ] Work Order created from BOM
- [ ] BOM explosion / material requirement check
- [ ] Capacity / scheduling view reviewed
- [ ] Work Order status transitions (Draft → Released → In Progress → Completed)
- [ ] Shop-floor tracking / job entry tested
- [ ] Scrap / wastage / reject entry tested (if available)
- [ ] Production costing summary & totals verified
- [ ] Dashboard KPIs & export/print views tested

---

## Part B — End-to-End Business Flow (Week 4)
1. [ ] Create 3 fictional raw materials (`Component A`, `Component B`, `Packaging Box`).
2. [ ] Create 1 finished product (`Demo Product X`).
3. [ ] Create a BOM tying raw materials to `Demo Product X`.
4. [ ] Create a Work Order for `10` units.
5. [ ] Verify required raw material quantities match `10 × BOM qty`.
6. [ ] Release → Start → Complete the Work Order.
7. [ ] Confirm finished-goods stock & costing report update accurately.
8. [ ] Capture screenshots of start, middle, and final summary screens.

---

## Part C — Exploratory Bug Hunt Checklist (Weeks 5 & 9)
- [ ] Submit required forms completely blank (check clear inline errors)
- [ ] Enter negative numbers (`-5`) or `0` in quantity/cost fields
- [ ] Try duplicate item codes / BOM names
- [ ] Enter very long text (`150+` chars) or symbols (`& < > " '`) in notes/names
- [ ] Pick an end date earlier than start date
- [ ] Refresh browser (`F5`) mid-form — check data loss warning or recovery
- [ ] Test responsive layout at narrow mobile width (`~390px`)
- [ ] Check broken links, typos, or misleading labels (like `Work email *` on internship signup)

---

## Part D — Help Guide Review Checklist (Weeks 6 & 10)
Compare live screens with **`https://usrinfo.tech/help/`**:
- [ ] Do sidebar menu names match the guide word-for-word?
- [ ] Do button labels match?
- [ ] Are any steps skipped or out of order?
- [ ] Are prerequisites (like roles/permissions or SSO for students) clearly explained?
- [ ] Record 3 specific improvements a beginner would appreciate.
