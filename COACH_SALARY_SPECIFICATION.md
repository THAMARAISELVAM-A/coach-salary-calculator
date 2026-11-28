# ChessKidoo Academy — Coach Salary Calculation Specification
**Module:** Payroll, Batch Handling & Coach Compensation  
**Target Platform:** Web (Desktop-first, Responsive Tablet & Mobile)  
**Version:** 4.0 (Secretary Authorization & Certified Payslip Design)  
**Status:** Approved for Implementation  

---

## 1. Executive Summary & Academy Credentials

This specification defines the functional architecture, UI/UX design, data structures, and mathematical computation engine for the **Coach Salary Calculation** system of **ChessKidoo Academy**.

* **Academy Motto:** *"Building Champions, One Move at a Time — Developing Skills. Building Champions."*
* **Official Contact:** `+91 88257 31470` | `Chesskidoo37@gmail.com`
* **Institution Reg. No.:** `TN-07-01127105`
* **Authorized Signatory:** **Ranjith (Secretary of Chesskidoo)**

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
| **11**| **Ranjith** | Advanced | **Advanced Head & Secretary** | +91 90258 46663 | 2 | 1 (1-on-1) + 1 (Group) |
| **12**| **Arivuselvan** | Advanced | Advanced Coach | +91 75501 51974 | 3 | 1 (1-on-1) + 2 (Group) |
| **13**| **Ramesh Kumar** | Offline | Offline Coach | +91 97906 69333 | — | Configurable |
| **14**| **Viveka** | Offline | Offline Coach | +91 81227 70437 | — | Configurable |
| **15**| **Sarhan** | Offline | Offline Coach | — | — | Configurable |
| **16**| **Sujith** | Additional Contact| Academy Coach | +91 73958 92155 | — | Configurable |

*Total Baseline Online Batches:* **23 Batches**  
*Authorized Signatory:* **Ranjith (Secretary of Chesskidoo)**  
*Highest Allocation:* **Yogesh** (4 Batches)

---

## 3. Mathematical Calculation Engine

$$\text{Subtotal}_{1\text{-}1} = \text{Count}_{1\text{-}1} \times \text{Rate}_{1\text{-}1}$$
$$\text{Subtotal}_{\text{grp}} = \text{Count}_{\text{grp}} \times \text{Rate}_{\text{grp}}$$
$$\text{Base Subtotal} = \text{Subtotal}_{1\text{-}1} + \text{Subtotal}_{\text{grp}}$$
$$\text{Total Net Salary} = \max\left(0, \text{Base Subtotal} + \sum \text{Bonuses} - \sum \text{Deductions}\right)$$

---

## 4. Upgraded Payslip Model (Salary Credit Receipt)

The individual payslip incorporates the certified ChessKidoo model:

1. **Header Banner:**
   * Emerald Gradient (`#065f46` to `#059669`) with white typography.
   * Academy Name: `CHESSKIDOO ACADEMY`
   * Motto: *"Building Champions, One Move at a Time"*
   * Contact details: `📞 +91 88257 31470` | `✉️ Chesskidoo37@gmail.com`
2. **Metadata Header:**
   * Reference Number: `TXN-CK-[COACH_ID]-NOV26`
   * Credit Date: `28 / 11 / 2026`
   * Institution Registration Number: `TN-07-01127105`
3. **Employee Details:**
   * Coach Name (Uppercase)
   * Role & Division
   * Designation: *Chess Academy Mentor*
   * Diagonal Watermark: Green bordered `CREDITED` stamp
4. **Salary Breakdown Table:**
   * Dark Navy header (`#1E3A8A`) with white text: `SALARY BREAKDOWN`
   * Three columns: `Component` | `Details` | `Amount (₹)`
   * Row 1: `1-on-1 Batches` (e.g., `1 batches × ₹3,500/batch` $\rightarrow$ `₹3,500`)
   * Row 2: `Group Batches` (e.g., `2 batches × ₹2,500/batch` $\rightarrow$ `₹5,000`)
   * Row 3: `Base Subtotal` (Sum of all batch earnings)
   * Row 4: `Bonus / Allowances` (Performance & head allowance)
   * Row 5: `Deductions` (Tax / misc. deductions)
   * Highlight Row: `TOTAL NET SALARY` (Bold white on dark blue background)
5. **Amount in Words Banner:**
   * Mint green banner displaying `Total Amount Disbursed` and the spelled-out amount (e.g., *Eleven Thousand Rupees Only*).
6. **Authorized Digital Sign-off:**
   * Official signature of **Ranjith (Secretary of Chesskidoo)**.
   * Stamped seal: `✓ SUCCESS (CREDITED)` & `✓ VERIFIED BY SECRETARY`.

---

## 5. Overall Payroll Report Download (Print / PDF View)

The full payroll report reflects the executive report layout:

* **Title:** `ChessKidoo Academy - Coach Salary Payroll Report`
* **Metadata:** Generated: `28/11/2026` | Cycle: `November 2026`
* **Authorized Signatory:** `Ranjith (Secretary of Chesskidoo)`
* **Data Columns:**
  `#` | `ID` | `Coach Name` | `Division` | `Role` | `Emp. Type` | `Mobile` | `1-on-1` | `Rate` | `Group` | `Rate` | `1-on-1 Sub` | `Group Sub` | `Bonus` | `Ded.` | `Total` | `Status`
* **Footer:** Summary totals + Official Secretary certification seal.
