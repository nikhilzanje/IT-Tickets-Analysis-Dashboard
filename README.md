# IT-Tickets-Analysis-Dashboard
End-to-end IT Support Ticket Analysis &amp; interactive Excel dashboard evaluating 97,498 tickets across SLA resolution times, quarterly volume trends, severity rates, and CSAT drivers.

## 📌 Problem Statement
IT support operations experienced steady ticket volume growth, mounting backlogs, and resolution delays. This project analyzes historical service desk data to identify core operational bottlenecks, evaluate SLA performance, uncover the primary drivers behind 1-star customer ratings, and deliver actionable recommendations to improve efficiency.

## 🛠️ Tools & Skills Used
* **Microsoft Excel**: Data Cleaning, Pivot Tables, Pivot Charts, Slicers, KPI Cards, and Interactive Dashboard Design.
* **Data Analytics**: Exploratory Data Analysis (EDA), Trend Analysis, Bottleneck Identification, and Business Recommendations.

## 📊 Key Metrics (KPIs)
* **Total Ticket Volume:** 97,498 tickets
* **Average Resolution Time:** 4.55 units
* **Average Satisfaction Rate (CSAT):** 4.10 / 5.0

## 🔍 Key Findings & Insights
* **Quarterly Volume Growth:** Ticket volume rose by **7.6%** from Q1 (23,371) to Q4 (25,150), signaling steadily increasing operational demand.
* **Volume vs. Resolution Time Gap:**
  * **System** issues drove the highest ticket volume (~35,000+ tickets), followed by **Login Access** (~25,000+).
  * **Hardware** (7.53–7.74 units) and **System** (6.58–6.64 units) issues accounted for the longest resolution delays, whereas **Login Access** was resolved in just 0.31–0.32 units.
* **Severity Distribution:** **90.93%** of tickets were classified as *Normal*, **4.96%** as *Major*, **2.32%** as *Minor*, and **1.43%** as *Urgent*.
* **CSAT & Backlog Correlation:** While 52.1% (50,770) of tickets received a 5-star rating, **10.2% (9,907 tickets)** received a 1-star rating—almost identical to the **10.2% (9,904 tickets)** that took **more than 11 units** to resolve.
* **Demographics:** User satisfaction stayed consistent across age groups, averaging 4.16 (>50), 4.13 (<40), and 4.05 (40–50).

## 💡 Recommendations
1. **Automate High-Volume, Low-Complexity Requests:** Implement self-service password resets for **Login Access** tickets to deflect ~25,000+ manual tickets and free up Tier 1 support capacity.
2. **Reallocate L2/L3 Resources:** Shift specialized technical staff toward **Hardware** and **System** categories to lower average resolution times.
3. **Proactive SLA Guardrails:** Set automated alerts for tickets crossing **6 units** of age to prevent them from slipping into the **>11 units** tier and reduce 1-star CSAT ratings.
4. **Root-Cause Audits:** Investigate recurring **System** errors to fix underlying infrastructure issues at the source.

## 📁 Repository Contents
* `IT Tickets.xlsx` — Raw data, cleaned dataset, Pivot Tables, and interactive dashboard.
* `IT_Tickets.pptx` — Executive presentation summarizing findings and recommendations.
* `IT Tickets.docx` — Detailed project documentation and report.
* `Dashboard_Preview.png` — Screenshot of the final interactive dashboard.


