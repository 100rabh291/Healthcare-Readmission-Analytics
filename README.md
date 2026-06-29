# Healthcare-Readmission-Analytics
Python + Power BI analysis of 100K+ diabetes patient records to identify readmission risk factors across age groups, medical specialties and treatment patterns
# Diabetes Patient Readmission Analysis
## Python + Power BI | Healthcare Analytics

---

## 📊 Overview
An end-to-end healthcare analytics project analysing 100,000+ diabetes patient records from 130 US hospitals to identify key risk factors driving 30-day patient readmissions. This project demonstrates a real-world analytics workflow — raw data cleaning in Python, statistical analysis, and interactive dashboard visualisation in Power BI.

---

## 📁 Dataset
**Source:** Diabetes 130-US Hospitals Dataset (UCI Machine Learning Repository)
**Scope:** 101,766 patient records from 130 US hospitals (1999–2008)
**Features:** 50 columns including patient demographics, diagnoses, medications, lab results and readmission status

---

## 🎯 Business Problem
Hospital readmissions within 30 days are costly for healthcare systems and dangerous for patients. This project identifies which patient groups, medical specialties and treatment patterns are associated with highest readmission risk — enabling hospitals to target interventions more effectively.

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|---|---|
| **Python (Pandas, NumPy)** | Data cleaning, missing value treatment, statistical analysis |
| **Google Colab** | Cloud-based Python environment |
| **Power BI** | Interactive dashboard and visualisation |

---

## 🔧 Data Cleaning Steps
- Replaced all `?` values with `np.nan` for proper missing value handling
- Dropped 4 columns with >80% missing data: `weight`, `max_glu_serum`, `A1Cresult`, `payer_code`
- Filled `race` and `medical_specialty` missing values with `'Unknown'`
- Dropped rows with missing diagnosis values (`diag_1`, `diag_2`, `diag_3`)
- Verified zero duplicate rows
- **Final clean dataset: 100,244 rows × 46 columns**

---

## 🔍 Key Findings

### 1. Overall Readmission Rate
- **11.22%** of patients were readmitted within 30 days
- 35.09% readmitted after 30 days
- 53.69% not readmitted

### 2. Age Group Analysis
- **20-30 age group has highest readmission rate at 14.32%** — counterintuitive finding
- Elderly patients (80-90) are second highest at 12.05%
- Children (0-10) have lowest rate at just 1.54%

### 3. Hospital Stay vs Readmission
- Readmitted patients had **longest average stay (4.87 days)** yet still returned
- Longer hospital stay alone does NOT prevent readmission
- Focus should be on post-discharge care, not extended stays

### 4. Medical Specialty Analysis
- **Allergy & Immunology: 42.86% readmission rate** — nearly 1 in 2 patients!
- Hematology: 26.42%
- Pediatrics-Hematology-Oncology: 25.00%
- These specialties need urgent protocol review

### 5. Gender Impact
- Female: 11.40% vs Male: 11.27% — **minimal difference**
- Gender is NOT a significant readmission risk factor
- Gender-neutral treatment protocols are appropriate

### 6. Medication Count
- Readmitted patients on average **16.80 medications** vs 15.67 for non-readmitted
- Higher medication count = more complex cases = higher readmission risk
- These patients need closer post-discharge monitoring

---

## 💡 Recommendations
1. **Focus post-discharge care on 20-30 age group** — highest risk, often overlooked
2. **Allergy & Immunology department needs immediate protocol review** — 42.86% rate is alarming
3. **High medication count patients need structured follow-up plans** after discharge
4. **Invest in discharge planning and follow-up care** rather than extending hospital stays
5. **Gender-neutral treatment protocols are appropriate** — no significant gender difference found

---

## 📈 Dashboard
The Power BI dashboard includes:
- 3 KPI Cards: Total Patients, Readmitted <30 Days, Readmission Rate %
- Readmission Rate by Age Group (Bar Chart)
- Hospital Stay vs Readmission Status (Bar Chart)
- Top 10 Medical Specialties by Readmission Rate (Bar Chart)
- Gender vs Readmission Rate (Donut Chart)
- Average Medications by Readmission Status (Column Chart)
- Interactive Gender Slicer

---

## 📂 Repository Structure
```
Healthcare-Readmission-Analytics/
│
├── Diabetes_Readmission_Analysis.ipynb  ← Python cleaning & analysis
├── age_readmission.csv                  ← Age group analysis results
├── stay_readmission.csv                 ← Hospital stay analysis results
├── specialty_readmission.csv            ← Medical specialty results
├── gender_readmission.csv               ← Gender analysis results
├── medication_readmission.csv           ← Medication count results
├── dashboard_screenshot.png             ← Power BI dashboard preview
└── README.md                            ← This file
```

---

## 👤 Author
**Saurabh Shrivastava** — Aspiring Data Analyst
- 📧 saurabh.ns10@gmail.com
- 📱 +91 9717832891
- 🔗 GitHub: [github.com/100rabh291](https://github.com/100rabh291)
