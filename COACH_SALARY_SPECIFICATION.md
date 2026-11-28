# ChessKidoo Academy — Coach Salary Calculation Specification
**Module:** Payroll, Batch Handling & Coach Compensation  
**Target Platform:** Web (Desktop-first, Responsive Tablet & Mobile)  
**Version:** 3.0 (Official Directory & Full CRUD Specification)  
**Status:** Approved for Implementation  

---

## 1. Executive Summary & Domain Context

This specification defines the functional architecture, UI/UX design, data structures, and mathematical computation engine for the **Coach Salary Calculation** system of **ChessKidoo Academy** (*"Building Brilliance — Developing Skills. Building Champions."*).

The system integrates directly with the official **Coaches – Batch Handling & Division Directory Report (2026)**, managing 16 listed coaches across 5 academy divisions with 23 recorded batch allocations.

### Core Capabilities:
1. **Division-Wise Multi-Tier Payroll:** Tailored compensation rates across Beginner, Intermediate, Advanced, Offline, and Academy Coach divisions.
2. **Selective Dual Batch Structure:** Each coach can independently have **1-on-1 Private Mentorship Batches** and **Group Batches**, each with unique rates and batch counts.
3. **Full CRUD Lifecycle:** Real-time adding of new coaches, inline and modal editing of assignments/rates/adjustments, and safe deletion with recalculation of all KPIs.
4. **Authorized Sign-Off & Verification:** Digital signature upload at the bottom of the payroll cycle to certify disbursements and stamp exported PDF payslips.

---

## 2. Official Academy Directory & Baseline Dataset

The system is pre-populated with the 16 coaches from the official 2026 Batch Handling Report:

| S.No | Coach Name | Division | Designation / Role | Mobile Number | Recorded Batches | Default 1-on-1 / Group Split |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **1** | **Gyan Surya** | Beginner | **Beginner Head** | +91 79047 76060 | 3 | 1 (1-on-1) + 2 (Group) |
| **2** | **Shripathy** | Beginner | Beginner Coach | +91 73588 81906 | 1 | 0 (1-on-1) + 1 (Group) |
| **3** | **Kirubhakaran**| Beginner | Beginner Coach | +91 90034 19713 | 1 | 0 (1-on-1) + 1 (Group) |
| **4** | **Sudhin Bharathi**| Beginner | Beginner Coach | +91 63798 09220 | 3 | 1 (1-on-1) + 2 (Group) |
| **5** | **Gayathri** | Beginner | Beginner Coach | +91 7639 859 997 | 1 | 0 (1-on-1) + 1 (Group) |
| **6** | **Aravind** | Beginner | Beginner Coach | +91 63828 88597 | 1 | 0 (1-on-1) + 1 (Group) |
| **7** | **Vishnu** | Intermediate | **Intermediate Head** | +91 63791 75193 | 1 | 1 (1-on-1) + 0 (Group) |
| **8** | **Yogesh** | Intermediate | Intermediate Coach | +91 80567 35058 | 4 | 2 (1-on-1) + 2 (Group) |
| **9** | **Ayush** | Intermediate | Intermediate Coach | +91 88899 45324 | 1 | 0 (1-on-1) + 1 (Group) |
| **10**| **Sivaram** | Intermediate | Intermediate Coach | +91 96291 59456 | 2 | 1 (1-on-1) + 1 (Group) |
| **11**| **Ranjith** | Advanced | **Advanced Head** | +91 90258 46663 | 2 | 1 (1-on-1) + 1 (Group) |
| **12**| **Arivuselvan** | Advanced | Advanced Coach | +91 75501 51974 | 3 | 1 (1-on-1) + 2 (Group) |
| **13**| **Ramesh Kumar** | Offline | Offline Coach | +91 97906 69333 | — (0 active) | Customizable |
| **14**| **Viveka** | Offline | Offline Coach | +91 81227 70437 | — (0 active) | Customizable |
| **15**| **Sarhan** | Offline | Offline Coach | — | — (0 active) | Customizable |
| **16**| **Sujith** | Additional Contact| Academy Coach | +91 73958 92155 | — (0 active) | Customizable |

*Total Baseline Online Batches:* **23 Batches**  
*Division Heads:* **Gyan Surya** (Beginner), **Vishnu** (Intermediate), **Ranjith** (Advanced)  
*Highest Allocation:* **Yogesh** (4 Batches)

---

## 3. Mathematical Calculation Engine

Compensation is calculated using selective batch allocations and audit adjustments:

$$\text{Subtotal}_{1\text{-}1} = \text{Count}_{1\text{-}1} \times \text{Rate}_{1\text{-}1}$$

$$\text{Subtotal}_{\text{grp}} = \text{Count}_{\text{grp}} \times \text{Rate}_{\text{grp}}$$

$$\text{Base Salary} = \text{Subtotal}_{1\text{-}1} + \text{Subtotal}_{\text{grp}}$$

$$\text{Total Net Salary} = \max\left(0, \text{Base Salary} + \sum \text{Bonuses} - \sum \text{Deductions}\right)$$

### Division Default Benchmark Rates (Configurable per Coach)

| Division | Role Type | 1-on-1 Rate / Batch | Group Rate / Batch | Head Allowance / Bonus |
| :--- | :--- | :---: | :---: | :---: |
| **Beginner Division** | Coach | ₹3,000 / $80 | ₹2,000 / $55 | — |
| **Beginner Division** | Division Head | ₹3,500 / $95 | ₹2,500 / $70 | +₹2,500 / $75 Head Allowance |
| **Intermediate Division**| Coach | ₹3,800 / $100 | ₹2,600 / $75 | — |
| **Intermediate Division**| Division Head | ₹4,200 / $115 | ₹3,000 / $85 | +₹3,000 / $90 Head Allowance |
| **Advanced Division** | Coach | ₹5,000 / $135 | ₹3,500 / $95 | — |
| **Advanced Division** | Division Head | ₹5,500 / $150 | ₹4,000 / $110 | +₹3,500 / $100 Head Allowance |
| **Offline Division** | Offline Coach | ₹2,500 / $70 | ₹2,000 / $55 | — |

---

## 4. Full CRUD Workflow Specification

### 4.1 Create (Add New Coach)
* **Trigger:** Click `[ ➕ Add New Coach ]` in the page header.
* **Fields:** Full Name, Division, Role/Designation, Mobile Number, 1-on-1 batch toggle + count + rate, Group batch toggle + count + rate, initial bonus, deductions, and payment status.
* **Validation:** Full Name required; Mobile number formatted (`+91 XXXXX XXXXX`); positive batch counts and rates.
* **Reactivity:** On submit, inserts coach record into active state, re-sorts table, and updates all KPI summary metric cards immediately.

### 4.2 Read & Filter (Directory Search & Slicing)
* **Search Input:** Real-time search across Coach Name, Mobile Number, and Role.
* **Division Filter:** Filter specifically by `Beginner Division`, `Intermediate Division`, `Advanced Division`, `Offline Division`, or `All Divisions`.
* **Batch Mix Filter:** Filter by `Has 1-on-1 Batches`, `Has Group Batches`, or `All Batches`.
* **Status Filter:** Filter by `Paid`, `Approved`, or `Pending Review`.

### 4.3 Update (Edit Coach Details)
* **Trigger:** Click `[ Edit ]` in the table actions column.
* **Modal Population:** Opens the edit drawer pre-populated with current coach details, rates, batches, and adjustments.
* **Live Dynamic Recalculation:** As inputs are modified, the modal shows the live formula:
  $$\text{Preview: } (C_{1\text{-}1} \times R_{1\text{-}1}) + (C_{\text{grp}} \times R_{\text{grp}}) + \text{Bonus} - \text{Deduction} = \text{New Total}$$
* **Commit:** Updates table row, badge styling, and aggregate dashboard metrics.

### 4.4 Delete (Remove Coach)
* **Trigger:** Click `[ Delete / 🗑️ ]` in the table actions column.
* **Safety Mechanism:** Displays a two-step confirmation modal with the coach's name and total compensation to prevent accidental deletion.
* **Reactivity:** Upon confirmation, removes the record from memory and recalculates total payroll and batch counts.

### 4.5 Inspect & Payslip Generation
* **Details Modal:** Itemized breakdown of 1-on-1 batches, group classes, phone contact, student retention status, and adjustment log.
* **Print Payslip (PDF):** Generates an official, print-ready ChessKidoo payslip including the official authorized signature stamp.

---

## 5. Bottom Digital Signature & Authorization Panel

Positioned at the base of the page, this section acts as the official financial sign-off checkpoint:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ✍️ Payroll Authorization & Digital Sign-Off               [ Status: Signed & Verified ]│
├──────────────────────────────────────────────┬─────────────────────────────────────────┤
│ Signatory Details:                           │ Official Document Verification:         │
│ • Signatory:     [ Dr. Marcus Vance        ] │ ┌─────────────────────────────────────┐ │
│ • Designation:   [ Chief Academy Director  ] │ │   [ Uploaded Signature PNG ]        │ │
│ • Date:          [ 2026-11-28              ] │ │   [ ✓ VERIFIED & STAMPED ]          │ │
│ • Audit Hash:    [ SHA256: 8f2a...c941     ] │ └─────────────────────────────────────┘ │
│                                              │ Dr. Marcus Vance                        │
│ [ 📤 Upload Signature (PNG/JPG/SVG) ]        │ Chief Academy Director & CFO            │
│ [ Use Saved Demo Signature ]   [ Clear ]     │ [ 🔒 Lock Cycle & Finalize Payroll ]    │
└──────────────────────────────────────────────┴─────────────────────────────────────────┘
```

* **Integrity Lock:** Once locked, coaches and batches cannot be modified without an explicit "Unlock Cycle" administrator override.
* **Audit Trail:** Attaches signatory name, timestamp, and SHA-256 hash to exported Excel and PDF records.
