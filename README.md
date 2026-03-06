DEL Gateway: Operational Risk & Escalation Analytics

Most logistics managers see a 48% escalation rate and panic. I saw an opportunity to build a roadmap for intervention.

I recently developed a Logistics Risk & Performance Dashboard to dive deep into why shipments fail to meet expectations. It wasn’t just about counting packages; it was about identifying the "invisible" bottlenecks in the supply chain.

📊 Project Overview

This repository contains a comprehensive data analytics workflow designed to optimize logistics operations at a major gateway. By combining Python-based exploratory data analysis (EDA) with Tableau visualization, this project identifies root causes for shipment escalations and provides a framework for proactive risk management.

🛠️ Tech StackLanguage: Python 3.x (Pandas, NumPy)Visualization: Tableau Desktop, Matplotlib, SeabornEnvironment: Google Colab / Jupyter Notebooks

🚀 Key Features & Analysis

1. Data Transformation & Feature Engineering: Calculated processing_time_hours by measuring the delta between booking and clearance. Engineered a risk_category classifier using a logic-based urgency matrix. Extracted temporal features to monitor monthly KPI trends.

2. Root Cause Analysis (RCA)Through Python-based grouping and aggregation, several critical operational insights were uncovered: Documentation Impact: Shipments with a discrepancy_flag see a 98% increase in escalation probability. Customs Holds: Shipments held by customs have a significantly higher escalation rate (56.1%) compared to those that clear immediately (45.9%).Service Level Analysis: Economy shipments consistently underperform Express shipments due to a 5.7-hour increase in average processing time.
   
4. Risk Management Framework. I established a prioritization matrix based on the Incident/Change Management (Impact-Urgency) model: High Risk: Shipments with both a discrepancy and a delivery delay. Medium Risk: Shipments with data discrepancies but no active delay.Low Risk: Clean shipments on schedule.

📈 Results & Business Recommendations: Targeted Audits: Reducing documentation discrepancies is the most effective lever for lowering the 48.6% escalation rate.Resource Allocation: Focus operational headcount on the "High Risk" segment (33.7% of total volume) to prevent severe business impact.Seasonal Planning: Increase customer communication efforts in September to mitigate the "October Spike" caused by holiday-related data delays.

💡 Key Takeaways from the Data:The Discrepancy Trap: 

Shipments with a "Discrepancy Flag" see an escalation rate of 58.04%—nearly double the rate of clean shipments (29.27%). This proves that front-end data accuracy is the #1 lever for reducing customer friction.The "Economy" Bottleneck: Despite being the higher-volume choice, Economy shipments hit a peak escalation of 56.90% in late 2025.Processing Time vs. Risk: The dashboard highlights a direct link between average processing times ($38.4$ units for Economy vs. $32.7$ for Express) and the overall risk distribution.
