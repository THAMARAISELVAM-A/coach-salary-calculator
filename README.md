# ♞ ChessKidoo Academy — Coach Salary Calculation & Management System

> **"Building Brilliance — Developing Skills. Building Champions."**  
> An automated, auditable, and responsive payroll management application for **ChessKidoo Chess Academy**, pre-loaded with the official 2026 Batch Handling & Division Directory Report.

---

## 🚀 Key Features

* **12-Coach Directory Pre-loaded:**
  * **Beginner Division:** Gyan Surya (Beginner Head, 3 Batches), Gayathri (1), Aravind (1)
  * **Intermediate Division:** Vishnu (Intermediate Head, 1 Batch), Yogesh (4 Batches - Highest Allocation), Ayush (1), Sivaram (2)
  * **Advanced Division:** Ranjith (Advanced Head, 2 Batches), Arivuselvan (3)
  * **Offline Division:** Ramesh Kumar, Viveka, Sarhan
  * The active directory contains the current coaching and offline staff roster.
* **18 Baseline Online Batches** across the Beginner, Intermediate, and Advanced divisions.
* **Selective 1-on-1 & Group Batch Architecture:**
  * Coaches can be independently assigned 1-on-1 private batches, group classes, or both.
  * Real-time automated formula calculation:
    $$\text{Total} = (B_{1\text{-}1} \times R_{1\text{-}1}) + (B_{\text{grp}} \times R_{\text{grp}}) + \text{Bonuses} - \text{Deductions}$$
* **Full CRUD Operations:**
  * **Add Coach:** Live formula calculation modal with batch selectors.
  * **Edit Coach:** Update rates, allocations, phone numbers, and payment status in real-time.
  * **Delete Coach:** Safe two-step removal that dynamically recalculates all academy KPI stats.
* **Instant Export:** Export current calculations and directory to formatted `.csv` / Excel spreadsheets.
* **Digital Signature & Authorization Module:**
  * Drag-and-drop signature upload (PNG, JPG, SVG).
  * One-click demo signature loader.
  * Signatory credentials and SHA-256 verification seal.
  * Cycle lock & certified sign-off workflow.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Modern Vanilla JavaScript (Reactive State Engine)
* **Styling:** Tailwind CSS, Plus Jakarta Sans, JetBrains Mono
* **Deployment Ready:** Vercel (`vercel.json`), Netlify, or static web host.

---

## 📦 Local Development

```bash
# Clone the repository
git clone https://github.com/THAMARAISELVAM-A/coach-salary-calculator.git
cd coach-salary-calculator

# Start local server
python -m http.server 3000
# or
npx serve .
```

Open `http://localhost:3000` in your web browser.
