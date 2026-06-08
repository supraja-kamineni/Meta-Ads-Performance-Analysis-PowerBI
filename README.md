# 📢 Meta Ads Performance Analysis | Power BI

## 📌 Overview

This project presents an interactive Power BI dashboard designed to analyze Meta Ads campaign performance across multiple dimensions, including audience engagement, campaign effectiveness, conversion performance, and budget utilization.

The dashboard helps marketers and business stakeholders understand user behavior, optimize advertising strategies, and improve return on investment (ROI) through data-driven insights.

---

## 🎯 Business Objective

The objective of this project is to evaluate advertising performance and identify opportunities to improve:

* Campaign Reach
* User Engagement
* Click-Through Rate (CTR)
* Conversion Rate
* Purchase Rate
* Audience Targeting
* Budget Allocation
* Marketing ROI

---

## 🛠️ Tools & Technologies

* Power BI
* DAX
* Power Query
* Data Modeling
* CSV Files
* GitHub

---

## 📂 Dataset

The project uses four datasets organized in a star schema model.

### Fact Table

#### ad_events

Stores all user interactions with advertisements:-<a href="ad_events.csv">Ad_Events DataSet</a>

* Impressions
* Clicks
* Shares
* Comments
* Purchases
* Event Timestamp

### Dimension Tables

#### ads

Contains ad-level information:-<a href="ads.csv">ADS DataSet</a>

* Ad Platform
* Ad Type
* Target Gender
* Target Age Group
* Target Interests

#### campaigns

Contains campaign details:-<a href="campaigns.csv">Campaigns DataSet</a>

* Campaign Name
* Budget
* Start Date
* End Date
* Campaign Duration

#### users

Contains audience demographics:-<a href="users.csv">Users DataSet</a>

* Gender
* Age
* Country
* Location
* Interests

---

## 📊 Dashboard Features

### KPI Overview

* Total Impressions
* Total Clicks
* Total Shares
* Total Comments
* Total Purchases
* Total Engagements
* Click Through Rate (CTR)
* Engagement Rate
* Conversion Rate
* Purchase Rate
* Total Budget
* Average Budget per Campaign

### Audience Analysis

* Engagement by Gender
* Engagement by Age Group
* Audience Segmentation
* Interest Analysis

### Geographic Analysis

* Country-wise Engagement
* Country-wise Performance
* Regional Insights

### Time-Based Analysis

* Weekly Engagement Trends
* Hourly Engagement Trends
* Calendar View Analysis

### Ad Performance Analysis

* Performance by Ad Type
* Performance by Platform
* Campaign Comparison

---

## 📈 Primary Insights

### Strong Campaign Reach

* 216K Impressions
* 25.4K Clicks
* CTR of 11.76%

The campaigns successfully attracted audience attention and generated significant traffic.

### High User Engagement

* 29K Engagements
* 13.56% Engagement Rate

Users actively interacted with advertisements through clicks, comments, and shares.

### Conversion Funnel Improvement Needed

* 1.3K Purchases
* 0.61% Purchase Rate

While engagement is strong, there is room to improve conversion efficiency.

### Video Ads Perform Best

Video advertisements achieved the highest CTR, Conversion Rate, and Engagement Rate among all ad formats.

---

## 📈 Secondary Insights

### Audience Insights

* Female users generated the highest engagement.
* Users aged 18–30 were the most active audience segment.

### Geographic Insights

Top-performing countries include:

* India
* United States
* Brazil
* Germany
* United Kingdom

### Time-Based Insights

* Highest engagement occurred during afternoon and evening hours.
* Lowest engagement occurred during early morning hours.

### Campaign Insights

* Promotional campaigns generated noticeable engagement spikes.
* Specific dates showed significantly higher activity levels.

---

## 💡 Recommendations

* Improve landing pages to increase conversion rates.
* Implement retargeting campaigns for users who clicked but did not purchase.
* Focus targeting on high-engagement audience segments.
* Increase investment in Video and Story ad formats.
* Schedule campaigns during peak engagement hours.
* Allocate more budget to top-performing regions.

---

## 📷 Dashboard Preview

### Dashboard Overview

<img width="1431" height="820" alt="MetaAd-PowerBi-Project" src="https://github.com/user-attachments/assets/6c7ba2c9-b458-4dbc-8c1b-637361a43581" />


## 📁 Repository Structure

```text
Meta-Ads-Performance-Analysis-PowerBI
│
├── Dataset
│   ├── ad_events.csv
│   ├── ads.csv
│   ├── campaigns.csv
│   └── users.csv
│
├── Documents
│   ├── Dashboard Insights.pdf
│   └── Domain Knowledge Document.pdf
│
├── PowerBI
│   └── Meta_Ads_Performance_Analysis.pbix
│
├── Images
│   ├── Dashboard_Overview.png
│   ├── Audience_Analysis.png
│   ├── Geographic_Analysis.png
│   └── Ad_Performance.png
│
└── README.md
```

---

## 👩‍💻 Author

### Supraja Kamineni

**Data Analyst | Power BI Developer**

### Skills

* SQL
* Power BI
* Excel
* Python
* DAX
* Data Modeling
* Data Visualization

GitHub: https://github.com/supraja-kamineni

---

## 🚀 Conclusion

This project demonstrates the application of Power BI, DAX, and data modeling techniques to analyze digital marketing performance. The dashboard provides actionable insights that help optimize campaigns, improve targeting strategies, and maximize advertising ROI.
