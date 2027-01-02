# Week 2 Report — Screen Checklist, Part 1 (`INT-26-L4VAVK`)

**Intern:** Damisetti Satya Thanoj  
**Track:** USR Manufacturing (12 Weeks, USR Academy)  
**Date:** 2 January 2027  

---

## 1. Evidence Screenshot (Step 2 of 2 Google SSO Blocker)

![Step 2 SSO Gmail Rejection](week2_sso_step2_gmail_blocked.jpg)

---

## 2. Live Onboarding Re-Test (2 Jan 2027)
Following the Week 1 finding, I re-tested `https://apps.usrinfo.tech/signup?utm_source=internship` using **`Continue with Google`** SSO (per the Help Centre documentation).
- **Step 1 of 2 (Google SSO):** Succeeds and passes the personal Gmail address to Step 2.
- **Step 2 of 2 (`About your company`):** Displays *"From your Google, LinkedIn or Microsoft sign-in."* with the Gmail pre-filled, **but submitting STILL fails** with the red **"Not sent"** error:
  > *"Please use your company email, for example you@yourcompany.com. Personal email addresses such as Gmail or Yahoo cannot start a company account. No company email yet? Request access and we will reply within one working day."*

Because Step 2 has no working **Request access** button/link inside the alert and rejects personal Gmail even *after* Google SSO succeeded, students cannot open a live practice company without admin intervention.

---

## 3. Guided Demo Tour & Help Centre Screen Audit (`15` Documented / `8` Tour Slides)
To complete as much of the Week 2 checklist honestly as possible without live tenant access, I audited both:
- **Guided Demo Tour:** `https://usrinfo.tech/apps/manufacturing/demo/` (static 8-slide `.webp` tour)
- **Official Help Centre:** `https://usrinfo.tech/help/manufacturing/` (v1.0, all 15 documented screens)

| # | Screen | In Demo Tour? | In Help Guide? | Notes / Labels Checked |
| :-: | :--- | :---: | :---: | :--- |
| 1 | Dashboard | Yes (slide 1) | Yes (§5.1) | `Get set up` checklist, KPIs, `Load on each work centre`, `Needs you` |
| 2 | Work orders | Yes (slide 2) | Yes (§5.2) | `Open/Completed/All` filters, `Planned → Released → In progress → Completed` |
| 3 | Shop floor | Yes (slide 3) | Yes (§5.3) | Phone/tablet card (`Hours worked`, `Good`, `Rejected`, `Finish operation`) |
| 4 | Bills of materials | Yes (slide 4) | Yes (§5.4) | Product tabs, `New version`, indented sub-assemblies, material cost |
| 5 | Job work | Yes (slide 8) | Yes (§5.5) | Challan, `Receive back`, `ITC-04 summary`, CSV download |
| 6 | Approvals | **No** | Yes (§5.6) | Missing from demo tour (`Waiting`, `Overdue`, reject comment required) |
| 7 | Material planning | Yes (slide 5) | Yes (§5.7) | `What to make`, `Materials`, `Send purchase requests to USR Inventory` |
| 8 | Capacity | Yes (slide 6) | Yes (§5.8) | 10-working-day load per work centre, editable `Hours a day` |
| 9 | Demand and forecast | **No** | Yes (§5.9) | Missing from demo tour (editable 4-week forecast, `Suggest a forecast`) |
| 10 | Production costing | Yes (slide 7) | Yes (§5.10) | Standard vs actual per unit, `Variance %`, `Why` |
| 11 | Quality and rejects | **No** | Yes (§5.11) | Missing from demo tour (`Within limit`, `Raise a deviation in USR Quality`) |
| 12 | Work centres | **No** | Yes (§5.12) | Missing from demo tour (people, hours, rate, `Used by`) |
| 13 | Materials | **No** | Yes (§5.13) | Missing from demo tour (synced from USR Inventory) |
| 14 | Manufacturing settings | **No** | Yes (§5.14) | Missing from demo tour (`Overheads %`, `Reject limit %`, `ITC-04`) |
| 15 | Plan & billing | **No** | Yes (§5.15) | Missing from demo tour (pricing tiers & 14-day trial) |

---

## 4. Structured Bug Reports Submitted (Week 2)
1. **`Step 2 of signup rejects Gmail even after Google SSO succeeds`** (`USR Apps Signup`) — High-severity P1 onboarding blocker preventing students with `utm_source=internship` from completing account creation.
2. **`Guided demo tour covers only 8 static screenshots, omitting 7 of 15 screens`** (`USR Manufacturing Demo`) — UX/docs mismatch between the Help Centre (15 screens) and the static `.webp` tour.
3. **`No clickable Request access link inside the "Not sent" alert`** (`USR Apps Signup`) — Error message tells users to "Request access" but provides no link or button inside the banner.
