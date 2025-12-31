# Arive LOS Data Explorer

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://spuds0588.github.io/Arive-Data-Explorer/)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Client--Side-blue)](https://github.com/Spuds0588/Arive-Data-Explorer)

A secure, browser-based analytics dashboard for Loan Originators and Branch Managers. Drag and drop your **Arive LOS** pipeline exports to visualize performance, identify bottlenecks, and share interactive reports—without ever uploading sensitive data to a server.

🔗 **[Launch the App](https://spuds0588.github.io/Arive-Data-Explorer/)**

---

## 🚀 Key Features

*   **Zero Data Leakage:** All processing happens in your browser using WebAssembly. No PPI/NPI is ever sent to a cloud server.
*   **Instant Visualization:** Drag & Drop CSV ingestion immediately generates:
    *   Volume & Unit KPIs
    *   Funded Volume Trends (Bar Chart)
    *   Loan Purpose Distribution (Pie Chart)
    *   Referral Partner Leaderboard
    *   Pipeline Funnel Analysis
*   **Turn-Time Analytics:** Automatically calculates average days between milestones (e.g., *Submission to Approval*, *Warehouse Dwell Time*).
*   **Portable Reports:** Save the entire dashboard (with data) as a single `.html` file to email to managers or partners.
*   **Geospatial Insights:** Visualizes loan concentration by Zip Code.

## 🛠️ Technology Stack

This project is built to be lightweight, portable, and dependency-free (no Node.js build steps required).

*   **Core:** Vanilla JavaScript (ES6+)
*   **Data Engine:** [DuckDB-Wasm](https://duckdb.org/docs/api/wasm/overview) (In-browser SQL engine)
*   **Visualization:** [Apache ECharts](https://echarts.apache.org/)
*   **Styling:** [Bulma CSS](https://bulma.io/)

## 📋 How to Use

1.  **Export Data:** Log in to Arive LOS and export your pipeline view to **CSV**.
2.  **Open Explorer:** Navigate to the [Live Demo](https://spuds0588.github.io/Arive-Data-Explorer/).
3.  **Drag & Drop:** Drop your CSV file onto the landing zone.
4.  **Analyze:** Click chart segments (e.g., "Purchase") to filter the entire dashboard.
5.  **Share:** Click "Save with Data" to generate a standalone HTML report file.

## 📊 Data Schema

The application automatically scans your CSV for the following columns. It uses "fuzzy matching," so exact headers aren't strictly required, but these are the standard targets:

| Metric | Target Headers |
| :--- | :--- |
| **Loan ID** | `ARIVE Loan Id`, `Loan Id` |
| **Amount** | `Total Loan Amount`, `Loan Amount` |
| **Rate** | `Interest Rate`, `Rate` |
| **Dates** | `App Intake`, `Submit to Underwriting`, `Clear To Close`, `Loan Funded` |
| **Dimensions** | `Loan Purpose`, `Subject Property Zip`, `Referral Source` |

## 📦 Installation (Local)

If you prefer to run this locally:

1.  Clone the repository:
    ```bash
    git clone https://github.com/Spuds0588/Arive-Data-Explorer.git
    ```
2.  Navigate to the folder:
    ```bash
    cd Arive-Data-Explorer
    ```
3.  Serve the files using a simple HTTP server (DuckDB-Wasm requires a secure context or localhost):
    ```bash
    # Python 3
    python -m http.server 8000
    ```
4.  Open `http://localhost:8000` in your browser.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
