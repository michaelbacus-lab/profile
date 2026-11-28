# Hi, I'm Michael 👋

**Aspiring Data Engineer** · I build data pipelines that turn messy, real-world records into clean, tested, analysis-ready data.

I work on membership and public-sector data in the Philippines, and I'm a builder in the [Data Engineering Pilipinas](https://github.com/dataengineeringpilipinas) Open Track.

📍 Philippines · 💼 Open to Data Engineer / Analytics Engineer roles

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Languages | Python, SQL (T-SQL) |
| Data processing | Pandas, Jupyter |
| Warehousing & modeling | PostgreSQL, BigQuery, SQL Server, Medallion architecture (Bronze → Silver → Gold), dimensional modeling (facts and dimensions) |
| Data quality | Validation rules, cleaning logs, row-count reconciliation |
| Ingestion | Kaggle API, CSV / Excel sources |
| Delivery | GitHub Actions, GitHub Pages dashboards |

---

## 🚀 Featured projects

### BL Foundation: Access → Web App → Cloud Analytics *(private client project)*
Rebuilt a housing foundation's MS Access system as a secure web app (Admin / Staff / Member roles), then built a **Bronze → Silver → Gold** pipeline from its PostgreSQL database into **BigQuery** for Looker Studio dashboards.
- Incremental extract with watermarks; Silver de-duplication and data-quality results stored by severity
- Gold star schema with no personal data; a synthetic data generator for demos
- Migration reconciled figure by figure to the old Access reports; deployed with Docker and Caddy (HTTPS)

`Python` `PostgreSQL` `BigQuery` `Looker Studio` `Node.js` `Docker`

### [BL Foundation Membership System (MS Access, updated)](https://github.com/michaelbacus-lab/bl-microsoft-access-management-system)
The desktop system behind the BL Foundation projects: a monthly report dashboard with KPIs and a chart, sign-in with an admin panel and login history, HOA lot maps, and amortization tracking. Shown with blurred screenshots because it holds live data.

`MS Access` `SQL queries` `Forms & reports`

### [DPWH Flood Control Projects: Public Data Patterns (2022–2025)](https://github.com/michaelbacus-lab/dep-data-engineering-open-track)
End-to-end pipeline on **9,855 public project records**: Kaggle API ingestion → cleaning and validation → analysis-ready table → KPIs → interactive dashboard deployed with GitHub Actions.
- Regional z-score and time-adjusted outlier flags for audit prioritisation
- SQL business questions, documented cleaning log and data dictionary
- **[Live dashboard →](https://michaelbacus-lab.github.io/dep-data-engineering-open-track/)**

`Python` `Pandas` `SQL` `GitHub Actions` `GitHub Pages`

### [BL Foundation Data Warehouse](https://github.com/michaelbacus-lab/BL-Foundation-dw-project)
SQL Server data warehouse for a membership management system, built on a **Bronze → Silver → Gold** architecture with ETL scripts, dimensional modeling, tests and business-ready views. Based on a real-world system, published with anonymized synthetic data.

`SQL Server` `T-SQL` `ETL` `Dimensional modeling` `Medallion`

### [Member Data Quality Pipeline](https://github.com/michaelbacus-lab/member-data-quality-pipeline)
Cross-platform Python pipeline that standardizes, validates, cleans and aggregates membership, amortization and fee data, producing processed CSVs, Excel aggregates and data-quality reports.

`Python` `Pandas` `Data quality` `ETL`

---

## 📈 What I care about

- **Trustworthy data:** every cleaning decision is logged and every row is accounted for.
- **Privacy first:** portfolio work uses public or synthetic data only.
- **Data that gets used:** pipelines end in something a stakeholder can act on.

---

## 📫 Contact

Open an issue or reach me through my GitHub profile.
