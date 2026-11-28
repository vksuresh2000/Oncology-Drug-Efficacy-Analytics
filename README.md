# 🧬 Oncology Drug Efficacy & Sensitivity Analytics (GDSC2)

## 📌 Project Overview
An end-to-end Healthcare & Life Sciences Data Analytics dashboard built in **Power BI** analyzing **286 anti-cancer compounds** across **31 tumor types** using the **Genomics of Drug Sensitivity in Cancer (GDSC2)** dataset. This project identifies high-potency cancer drugs and evaluates biological pathway effectiveness to support precision oncology research.

## 🛠️ Tools & Techniques Used
* **Power Query (M Language):** Filtered GDSC2 records, handled null values, mapped 31 TCGA tumor codes to readable cancer names, and engineered conditional drug sensitivity categories.
* **DAX (Data Analysis Expressions):** Created custom measures for `Total Drugs`, `Total Cancer Types`, `Avg Potency (IC50)`, and `High Sensitivity %`.
* **Data Visualization & UI/UX:** Designed a custom JSON 3D Clinical Theme with semantic color coding and interactive cross-filtering.

## 📊 Key Analytical Insights
1. **High Resistance Rate (69.88%):** Nearly 70% of drug-cell line screenings showed resistance, while only **13.56%** achieved high sensitivity (`LN_IC50 < 0`), emphasizing the importance of targeted precision medicine.
2. **Top Potent Compounds:** Drugs such as **Romidepsin**, **Bortezomib**, **Sepantronium**, and **Dactinomycin** demonstrated the strongest potency (lowest average `LN_IC50` values).
3. **Pathway Effectiveness:** Compounds targeting **Cell Cycle**, **DNA Replication**, and **Apoptosis Regulation** pathways exhibited significantly higher sensitivity rates compared to other pathways.

## 📁 Repository Files
* `Oncology_Drug_Efficacy_Dashboard.pbix` – Interactive Power BI report file
* `Oncology_Pro_Theme.json` – Custom Power BI 3D clinical theme
* `Dashboard_Preview.png` – High-resolution dashboard snapshot
