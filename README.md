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

