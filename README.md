📌 Problem
The system addresses the issue of frozen capital caused by excessive inventory, production line idleness, and lost sales due to supply delays. It prevents the "bullwhip effect," where minor fluctuations in customer orders lead to massive overproduction or product deficits. Additionally, it synchronizes the sales and production departments, preventing sales plans from being formed without considering material availability.

(Note: The initial target KPIs are to reduce safety stock levels by 15–25% without decreasing shipment reliability and to increase order fulfillment accuracy to over 95%. These are currently target indicators, not guaranteed results, and require validation on real enterprise data).

👥 Users
The system is designed for supply chain professionals:
    Demand Planners: To generate, review, and approve demand forecasts.
    Supply Planners / Logisticians: To calculate optimal safety stocks and generate procurement plans.
    Production Managers & Dispatchers: To create and optimize the master production schedule.
    Supply Chain Operations Directors: To simulate "What-If" scenarios and evaluate risks.

💡 Solution
The proposed solution is a hybrid intelligent system. The core AI component provides an adaptive demand forecast at the granularity of item_id × warehouse_id for a rolling horizon of 1 to 3 months (daily/weekly updates).
The target metric is sales_qty_adj (adjusted sales volume that accounts for lost demand during stockouts). The system uses rule-based logic for data cleaning (handling stockouts and POS anomalies) and Machine Learning (LightGBM quantile regression) for forecasting. To ensure business safety, a Human-in-the-loop approach is implemented: if the model's confidence is low or an anomaly is detected, the forecast is escalated to a human planner for review.

🏗 Architecture
The system architecture follows the flow: Sources → Data Mart → AI Component → Decision Points → Business Modules & UI.

🧠 AI Component
Function: Adaptive demand forecasting at the item_id × warehouse_id × time period level.
    Type: Supervised regression for multi-step time-series forecasting.
    Target Metric: Adjusted sales quantity (sales_qty_adj).
    Output: forecast_qty, confidence_lower, confidence_upper, confidence, and a degraded_flag (indicating low confidence or anomaly).
    Confidence Logic: Calculated dynamically based on the width of the confidence interval: Confidence = 1 - ((upper_quantile - lower_quantile) / median_forecast).

💻 Prototype
The prototype is implemented in Python using Google Colab.
    Libraries: pandas, numpy, lightgbm, scikit-learn.
    Data Cleaning: Rule-based handling of artificial zeros (stockouts) using rolling averages and anomaly capping (Z-score > 3.5).
    Model: LightGBM with Quantile Regression (three models for α=0.1,0.5,0.9).
    Fallback: If a product has less than 90 days of history, the system uses a Seasonal Naive method and flags the result as Degraded=True.

📊 Results
Tested on 10 different scenarios (regular days, promos, holidays, new products, weather drops):
    WAPE (Weighted Absolute Percentage Error): ~13-14% (highly acceptable for daily SKU-level logistics).
    Forecast Accuracy (within tolerance): 70% (7 out of 10 tests).
    Escalation Precision: 100%. The system successfully identified all critical anomalies and low-confidence forecasts.

⚠️ Limitations
    Trained on a synthetic dataset (6,210 records), which lacks the full complexity of real-world market noise.
    The model struggles with extreme, rare weather events (e.g., sudden temperature drops) due to a lack of historical examples.
    The fallback method for new products (Seasonal Naive) is too basic and yields high errors.
    No automated MLOps or real-time REST API integration with actual ERP/WMS systems yet.

🚀 Future Development
    Real Data Training: Retrain the model on 2-3 years of real enterprise historical data.
    Look-alike Modeling: Replace the basic Seasonal Naive fallback with a smarter algorithm that finds similar products for new SKUs.
    External Factors: Integrate additional data sources (competitor prices, snowstorm forecasts, social trends).
    MLOps Integration: Set up automated data drift monitoring and auto-retraining pipelines (e.g., using MLflow).
    Web UI & API: Develop a full web interface for planners and connect the AI module to the main system via REST API.

