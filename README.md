# 📦 Supply Chain Planning System with AI Demand Forecasting

## 📌 Problem
The system addresses the issue of frozen capital caused by excessive inventory, production line idleness, and lost sales due to supply delays. It prevents the "bullwhip effect," where minor fluctuations in customer orders lead to massive overproduction or product deficits. Additionally, it synchronizes the sales and production departments, preventing sales plans from being formed without considering material availability.

> **Note on KPIs:** The initial target indicators are to reduce safety stock levels by 15–25% without decreasing shipment reliability, and to increase order fulfillment accuracy (OTIF) to over 95%. These are currently **target goals**, not guaranteed results, and require validation on real enterprise data.

## 👥 Users
The system is designed for supply chain professionals:
*   **Demand Planners:** To generate, review, and approve demand forecasts.
*   **Supply Planners / Logisticians:** To calculate optimal safety stocks and generate procurement plans.
*   **Production Managers & Dispatchers:** To create and optimize the master production schedule.
*   **Supply Chain Operations Directors:** To simulate "What-If" scenarios and evaluate risks.

## 💡 Solution
The proposed solution is a hybrid intelligent system. The core AI component provides an adaptive demand forecast at the granularity of `item_id × warehouse_id` for a rolling horizon of **1 to 3 months** (daily/weekly updates). 
The target metric is **`sales_qty_adj`** (adjusted sales volume that accounts for lost demand during stockouts). The system uses rule-based logic for data cleaning (handling stockouts and POS anomalies) and Machine Learning (LightGBM quantile regression) for forecasting. To ensure business safety, a Human-in-the-loop approach is implemented: if the model's confidence is low or an anomaly is detected, the forecast is escalated to a human planner for review.

## 🏗 Architecture
The system architecture follows the flow: **Sources → Data Mart → AI Component → Decision Points → Business Modules & UI**.

```mermaid
flowchart TD
    %% Styles
    classDef source fill:#D35400,stroke:#E67E22,stroke-width:2px,color:#FFF;
    classDef gateway fill:#2C3E50,stroke:#1ABC9C,stroke-width:2px,color:#FFF;
    classDef ai fill:#27AE60,stroke:#2ECC71,stroke-width:2px,color:#FFF,stroke-dasharray: 5 5;
    classDef module fill:#2C3E50,stroke:#BDC3C7,stroke-width:2px,color:#FFF;
    classDef dp fill:#8E44AD,stroke:#9B59B6,stroke-width:2px,color:#FFF;
    classDef ui fill:#1565C0,stroke:#3498DB,stroke-width:2px,color:#FFF;
    classDef user fill:#1565C0,stroke:#64B5F6,stroke-width:2px,color:#FFF;

    %% SOURCES
    subgraph SRC ["External Data Sources (PR-2)"]
        S1["POS / EDI<br/>(Sales)"]:::source
        S2["ERP<br/>(Orders, BOM, MOQ)"]:::source
        S3["Weather / Calendar"]:::source
        S4["Marketing<br/>(Promo, Prices)"]:::source
        S5["WMS<br/>(Stock, Shortages)"]:::source
    end

    %% USERS
    subgraph USERS ["Users (Actors)"]
        U1["Operations Director"]:::user
        U2["Demand Planner"]:::user
        U3["Supply Planner / Logistician"]:::user
        U4["Production Manager"]:::user
    end

    %% SYSTEM
    subgraph SYS ["Supply Chain Planning System"]
        GW["Data Integration & Validation Gateway<br/>(DP-01, DP-02, DP-03)"]:::gateway
        DM["Analytical Data Mart"]:::gateway
        
        DP05{"DP-05:<br/>History < 90 days?"}:::dp
        FALLBACK["Fallback Method<br/>(Seasonal Naive)"]:::ai
        AI["AI Demand Forecasting Module<br/>(LightGBM + Rules, PR-5/PR-6)"]:::ai
        
        DP04{"DP-04:<br/>Degraded = False?<br/>(Conf = 1 - (hi-lo)/md >= 0.80<br/>and jump < 25%)"}:::dp
        
        M_INV["Inventory Optimization Module<br/>(UC-03, DP-06)"]:::module
        
        M_PROD["Production Planning Module<br/>(UC-04, DP-07)<br/>Net Need = max(0, Forecast - Orders + Safety Stock - On Hand)"]:::module
        
        M_LOG["Logistics Module<br/>(UC-06, DP-09)"]:::module
        M_PROC["Procurement / MRP Module<br/>(UC-05, DP-08)"]:::module
        M_WHATIF["What-If Simulation Module<br/>(UC-07, DP-10)"]:::module
        MLOPS["MLOps & Drift Monitoring<br/>(UC-08, DP-11)"]:::gateway
    end

    UI["User Interface (UI)<br/>Role-based dashboards"]:::ui

    %% CONNECTIONS
    S1 & S2 & S3 & S4 & S5 --> GW
    GW --> DM
    DM --> DP05
    DP05 -- "Yes" --> FALLBACK
    DP05 -- "No (Enough data)" --> AI
    FALLBACK --> DP04
    AI -->|"forecast_qty, CI, Degraded"| DP04

    DP04 -- "Yes (Auto-Approve)" --> DM
    
    DM --> M_INV
    DM --> M_PROD
    DM --> M_WHATIF

    M_INV -->|"Stock Norms"| M_PROD
    M_INV -->|"Stock Status"| M_LOG
    M_PROD -->|"Production Schedule"| M_PROC

    DP04 -- "No (Escalation)" --> UI

    M_INV -->|"Inventory Reports"| UI
    M_LOG -->|"Transfer Plans"| UI
    M_PROD -->|"Gantt Chart"| UI
    M_PROC -->|"Purchase Projects"| UI
    M_WHATIF -->|"Scenario Comparison"| UI
    MLOPS -->|"Drift Report"| UI

    U1 & U2 & U3 & U4 --> UI
    UI -.->|"Manual Override & Approve"| DM
    
    AI -.->|"Metrics"| MLOPS
    MLOPS -.->|"New Version / Alerts"| AI
```

## 🧠 AI Component

*   **Function:** Adaptive demand forecasting at the `item_id × warehouse_id × time period` level.
*   **Type:** Supervised regression for multi-step time-series forecasting.
*   **Target Metric:** Adjusted sales quantity (`sales_qty_adj`).
*   **Output:** `forecast_qty`, `confidence_lower`, `confidence_upper`, `confidence`, and a `degraded_flag` (indicating low confidence or anomaly). 
*   **Confidence Logic:** Calculated dynamically based on the width of the confidence interval: `Confidence = 1 - ((upper_quantile - lower_quantile) / median_forecast)`.

## 💻 Prototype

The prototype is implemented in Python using **Google Colab**.

*   **Libraries:** `pandas`, `numpy`, `lightgbm`, `scikit-learn`.
*   **Data Cleaning:** Rule-based handling of artificial zeros (stockouts) using rolling averages and anomaly capping (Z-score > 3.5).
*   **Model:** LightGBM with **Quantile Regression** (three models for α=0.1, 0.5, 0.9).
*   **Fallback:** If a product has less than 90 days of history, the system uses a Seasonal Naive method and flags the result as `Degraded=True`.

## 📊 Results

Tested on 10 different scenarios (regular days, promos, holidays, new products, weather drops):

*   **WAPE (Weighted Absolute Percentage Error):** ~13-14% (highly acceptable for daily SKU-level logistics).
*   **Forecast Accuracy (within tolerance):** 70% (7 out of 10 tests).
*   **Escalation Precision:** 100%. The system successfully identified all critical anomalies and low-confidence forecasts, setting `Degraded=True` and preventing automatic implementation of faulty plans.

## ⚠️ Limitations

*   Trained on a synthetic dataset (6,210 records), which lacks the full complexity of real-world market noise.
*   The model struggles with extreme, rare weather events (e.g., sudden temperature drops) due to a lack of historical examples.
*   The fallback method for new products (Seasonal Naive) is too basic and yields high errors.
*   No automated MLOps or real-time REST API integration with actual ERP/WMS systems yet.

## 🚀 Future Development

1.  **Real Data Training:** Retrain the model on 2-3 years of real enterprise historical data.
2.  **Look-alike Modeling:** Replace the basic Seasonal Naive fallback with a smarter algorithm that finds similar products for new SKUs.
3.  **External Factors:** Integrate additional data sources (competitor prices, snowstorm forecasts, social trends).
4.  **MLOps Integration:** Set up automated data drift monitoring and auto-retraining pipelines (e.g., using MLflow).
5.  **Web UI & API:** Develop a full web interface for planners and connect the AI module to the main system via REST API.
