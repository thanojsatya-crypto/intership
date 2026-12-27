# Weekly Submission Templates (Weeks 2–12) — USR Manufacturing (`INT-26-L4VAVK`)

> **Rules for 9–10/10 every week:**
> - Replace every `[bracketed placeholder]` with what you **actually observed** after clicking through the app.
> - Keep every write-up **400+ characters** (counts toward max **4/4**).
> - Include **2 real Bug/UX reports** each with **20+ character repro steps**, expected result, and actual result (max **2/2**).
> - Always paste your GitHub evidence URL (`https://github.com/thanojsatya-crypto/intership`) for the **1/1** link point.

---

## Week 2 — Screen Checklist, Part 1 (`Opens: 2 Jan 2027`)
**Write-up template (`400+ chars`):**
> I signed into my practice company using Google SSO and reviewed the first group of USR Manufacturing screens: [list exact screens visited, e.g., Dashboard, Master Items, Bill of Materials (BOM), Workstations, and Settings]. I verified that page navigation, form labels, create/edit actions, search boxes, and save confirmations behaved as expected on [X] screens. I tested adding sample fictional records ([item/BOM names]) and captured screenshots documenting the completed setup and UI layout in my public GitHub repository. Overall, the core layout is clean, though I noted [1–2 minor UX observations or unclear labels] for improvement.

## Week 3 — Screen Checklist, Part 2 (`Opens: 9 Jan 2027`)
**Write-up template (`400+ chars`):**
> I completed the second part of the USR Manufacturing screen checklist covering [list screens: Work Orders, Production Planning, Capacity Check, Shop-Floor Tracking, Production Costing, and Reports]. I created fictional sample entries to check field validations, status dropdowns, date pickers, filtering, and export/print options. All tested screens and statuses were logged with screenshot evidence in my public GitHub repository, and I filed two structured bug/UX reports describing issues found with [screen/field names].

## Week 4 — End-to-End Business Flow (`Opens: 16 Jan 2027`)
**Write-up template (`400+ chars`):**
> I executed a complete end-to-end manufacturing workflow using fictional sample data: (1) created raw materials and finished goods, (2) built a Bill of Materials (BOM), (3) created and released a Work Order with BOM explosion, (4) checked capacity/shop-floor progress, and (5) recorded production completion and reviewed costing totals. I verified whether quantities and statuses updated consistently at every stage and uploaded step-by-step screenshots and a short walkthrough recording to GitHub.

## Week 5 — Bug Hunt (`Opens: 23 Jan 2027`)
**Write-up template (`400+ chars`):**
> I conducted focused exploratory testing and edge-case checks across USR Manufacturing, testing blank required fields, negative quantities, duplicate codes, special characters in text fields, date ranges where end date precedes start date, page refreshes mid-form, and narrow/mobile browser widths. I documented [N] reproducible findings and submitted structured bug reports with exact reproduction steps, expected vs. actual behavior, and supporting screenshots on GitHub.

## Week 6 — Help Guide Review (`Opens: 30 Jan 2027`)
**Write-up template (`400+ chars`):**
> I reviewed the official USR Help Centre documentation (`usrinfo.tech/help/`) alongside the live USR Manufacturing screens. I checked whether menu names, button labels, step order, screenshots, and role permissions matched what actually appears in the app. I noted [N] areas where the help guide is clear and [N] gaps or outdated labels that could confuse a first-time user, suggesting concrete wording improvements in my GitHub report.

## Week 7–10 — Second App (`Inventory` or `Purchase`) (`6 Feb – 27 Feb 2027`)
Reuse the same structure above, specifying your chosen companion app (`USR Inventory` or `USR Purchase`):
- **Week 7 (6 Feb):** Screen checklist (items, warehouses/vendors, stock ledger/POs, settings).
- **Week 8 (13 Feb):** Cross-app flow (e.g., `Purchase Order` → `Inventory Receipt` → `Manufacturing BOM / Work Order`).
- **Week 9 (20 Feb):** Edge-case bug hunt (zero stock, over-receiving, duplicate vendor/PO, cancel/reopen, mobile layout).
- **Week 10 (27 Feb):** Help guide accuracy review comparing `usrinfo.tech/help/` against live UI.

## Week 11 — Mini Project (`Opens: 6 Mar 2027`)
- Build a clean fictional scenario (e.g., **Apex Electronics Demo Pvt Ltd** assembling **100 units of LED Desk Lamp** from 4 raw components).
- Document: master items, BOM, supplier PO, inventory check, work order, shop-floor status updates, quality check, and final production cost summary.
- Publish the full mini-project case study + screenshots in GitHub.

## Week 12 — Final Report (`Opens: 13 Mar 2027`)
- Complete [FINAL_REPORT_TEMPLATE.md](FINAL_REPORT_TEMPLATE.md), export to PDF, push to GitHub, paste the link, and verify your score crosses **`96/120` (Distinction!)**.

---

## Reusable Bug Report Template (`2 pts` per week!)

- **Short title:** `[Screen] — [Concise issue summary]`
- **App:** `USR Manufacturing` *(or second app name)*
- **Steps to repeat it (`20+ chars`):**
  > 1. Open [exact screen path]. 2. Enter [exact fictional test input]. 3. Click [exact button]. 4. Observe [behavior].
- **Expected result:** `[Clear statement of what should happen]`
- **Actual result:** `[Exact text/error/layout issue observed]`
