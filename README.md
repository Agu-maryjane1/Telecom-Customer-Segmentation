# ANALYTICAL REPORT  
## Telecom Customer Segmentation with K-Means and PCA

---

## 1. Executive Summary
This report analyzes customer groups using **K-Means clustering** and **PCA**. The goal was to identify patterns in customer behavior to improve targeted marketing, service quality, and customer value. After testing, **five customer groups** were chosen as the optimal segmentation.

---

## 2. Methodology

### 2.1 Data Preparation
- Dataset was cleaned and scaled.  
- Key features included: Call Failures, Complaints, Subscription Length, Charge Amount, Seconds of Use, Frequency of Use, Frequency of SMS, Distinct Called Numbers, Age group, Age, Status, Tariff Plan, Churn, and Customer Value.

### 2.2 Clustering Technique
- Algorithm: **K-Means**  
- Number of Clusters: **5** (based on Elbow Method and business need)  
- PCA was used for 2D visualization

### 2.3 Evaluation Metrics
- **Silhouette Score:** Checked cluster separation  
- **Elbow Method:** Confirmed 5 clusters as optimal

---

## 3. Key Insights on User Behaviour
- **Subscription Length:** Most users stay subscribed 35–40 days  
- **Charge Amount:** Majority are low spenders; high charges are rare  
- **Call Failures:** Most users have none; few experience frequent failures  
- **Distinct Called Numbers:** Typically 5–10 unique contacts; outliers may indicate fraud or specialized use  
- **Seconds of Use & Frequency:** Generally low; a few high-usage spikes  
- **SMS Activity:** Skewed toward low usage; some high-volume users exist  
- **Complaints:** Very few users complain, spikes may indicate recurring issues  
- **Customer Value:** Most are low-value (₦0–₦500); long tail of high-value customers  
- **Age & Demographics:** Most users ~30 years old; Age Group 3 is largest and most loyal  
- **Status & Tariff Plan:** Status 1 (active) dominates; Tariff Plan 1 popular but higher churn  

---

## 4. Churn Insights (Why Customers Leave)
- **Complaints:** Strong churn predictor  
- **Subscription Length:** Longer subscriptions = better retention  
- **Charge Amount:** Higher spenders are more loyal  
- **Usage (Seconds, Frequency, SMS):** Low engagement = higher churn  
- **Distinct Called Numbers:** More contacts = lower churn  
- **Age Group:** Group 3 = retention sweet spot  
- **Tariff Plan:** Plan 1 = high churn; may need redesign  
- **User Status:** Non-active users (Status 2) = 45% churn; need onboarding/reactivation  
- **Customer Value:** High-value users are loyal; low-value churners may signal dissatisfaction  

---

## 5. Cluster Visualization
Using **PCA**, five clusters were visualized in a 2D scatter plot.  
- Each cluster shows distinct groupings  
- Some overlap observed between mid-tier users  
- Visualization confirmed meaningful segmentation

---

## 6. Cluster Profiles

### Cluster 0: Ultra-Heavy Callers
- Call Failures: 20.37 (highest)  
- Usage: Highest call duration (12,986 sec), frequency (175), distinct numbers (48.6)  
- Customer Value: ₦715.77  
- Age: ~33.9  
- Insight: High engagement but poor call quality  
- Strategy: Improve network reliability, offer premium voice plans  

### Cluster 1: Low Engagement, Low Value
- Call Failures: 4.00  
- Complaints: 0%  
- Usage: Lowest across all metrics  
- Customer Value: ₦130.31  
- Age: ~30.5  
- Insight: Passive/dormant users  
- Strategy: Re-engagement campaigns, churn prevention  

### Cluster 2: High Complaints, Low Value
- Call Failures: 10.28  
- Complaints: 100%  
- Usage: Low to moderate  
- Customer Value: ₦176.86  
- Age: ~30.6  
- Insight: Dissatisfied and disengaged  
- Strategy: Immediate service recovery, feedback collection  

### Cluster 3: SMS Superstars
- Call Failures: 5.43  
- Complaints: 0.8%  
- SMS Frequency: 282.83 (highest)  
- Customer Value: ₦1357.82 (highest)  
- Age: ~28.7  
- Insight: Loyal, high-value communicators  
- Strategy: Upsell SMS bundles, reward loyalty  

### Cluster 4: Balanced Users
- Call Failures: 9.50  
- Usage: Moderate across all metrics  
- Customer Value: ₦385.59  
- Age: ~32.7  
- Insight: Stable, mid-tier users  
- Strategy: Nurture with personalized offers and retention incentives  

---

## 7. Strategic Recommendations

| Cluster | Action Plan |
|---------|-------------|
| 0       | Enhance call quality, introduce premium plans |
| 1       | Launch re-engagement campaigns |
| 2       | Prioritize complaint resolution and service recovery |
| 3       | Promote SMS bundles, offer loyalty rewards |
| 4       | Personalize offers to maintain engagement |

---

## 8. Business Impact Potential
- **Revenue Growth:** Targeting Clusters 0 & 3 drives upsells  
- **Churn Reduction:** Address Cluster 2 complaints & reactivate Cluster 1  
- **Customer Satisfaction:** Tailored interventions improve NPS and retention  

---

## 9. Next Steps
- Run **A/B tests** on marketing campaigns for each cluster  
- Monitor cluster changes over time  
- Integrate segmentation into CRM processes  
- Track KPIs: conversion rate, retention, ARPU
