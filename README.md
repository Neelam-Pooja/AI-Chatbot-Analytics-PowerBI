# AI Chatbot Analytics Dashboard | Excel & Power BI

## Project Overview

This project focuses on analyzing AI chatbot performance, user engagement, customer satisfaction, and conversation trends using Microsoft Excel and Power BI.

The objective is to evaluate chatbot effectiveness through key performance indicators (KPIs), identify conversation patterns, analyze response efficiency, and understand user distribution across different subscription plans and regions.

An interactive Power BI dashboard was developed using a synthetic dataset containing 1,200 chatbot conversations and 300 registered users.

## Tools Used

- Microsoft Excel
- Power BI Desktop
- Power Query
- DAX
- Excel Formulas

## Project Dashboards

### 1. Chatbot Overview Dashboard

Provides an overall view of chatbot performance through important KPIs.

**Key KPIs:**
- Total Users: 300
- Total Conversations: 1,200
- Successful Conversations: 956
- Failed Conversations: 244
- Success Rate: 79.67%
- Failure Rate: 20.33%
- Average CSAT: 3.66

**Analysis:**
- Overall chatbot performance monitoring.
- Successful vs failed conversation analysis.
- Customer satisfaction overview.
- High-level user and conversation metrics.

![Chatbot Overview Dashboard](Images/overview-dashboard.png)

### 2. Conversation Analysis Dashboard

Analyzes chatbot conversations based on status, query categories, response time, and customer satisfaction.

**Analysis:**
- Successful and failed conversation distribution.
- Query category-wise conversation analysis.
- Average response time by query category.
- Customer satisfaction analysis.
- Conversation filtering using interactive slicers.

**Query Categories:**
- Order Status
- Refund
- Account Login
- Product Info
- Payment Issue
- Technical Support
- Subscription

![Conversation Analysis Dashboard](Images/conversation-analysis-dashboard.png)

### 3. User Insights Dashboard

Analyzes registered users based on subscription plans, geographical regions, and chatbot usage patterns.

**Analysis:**
- Subscription plan-wise user distribution.
- Region-wise user distribution.
- User and conversation filtering.
- Interactive analysis using multiple slicers.

**Subscription Plans:**
- Free
- Basic
- Premium

**Regions:**
- Andhra Pradesh
- Telangana
- Karnataka
- Tamil Nadu
- Maharashtra

![User Insights Dashboard](Images/user-insights-dashboard.png)

## Key Findings

- Analyzed 1,200 chatbot conversations from 300 registered users.
- Recorded 956 successful conversations and 244 failed conversations.
- Achieved a calculated conversation success rate of 79.67% within the synthetic dataset.
- Calculated an average CSAT rating of 3.66 based on available ratings.
- Compared chatbot usage across Web, Mobile App, and WhatsApp.
- Analyzed conversation distribution across seven query categories.
- Evaluated average response time across different query categories.
- Examined user distribution across three subscription plans and five regions.

## Data Quality and Validation

Performed data validation and consistency checks before finalizing the dashboards.

**Validation Results:**

| Validation Check | Result |
|---|---:|
| Total Conversations | 1,200 |
| Total Registered Users | 300 |
| Duplicate Conversation IDs | 0 |
| Unique Conversation Statuses | 2 |
| Blank CSAT Ratings | 138 |

Additional validation included checking category-wise counts, channel-wise counts, user distribution, KPI calculations, and dashboard filtering.

## Project Files

| File | Description |
|---|---|
| `AI-Chatbot-Analytics.xlsx` | Excel workbook containing datasets, data validation, analysis sheets, and dashboard |
| `AI-Chatbot-Analytics.pbix` | Interactive Power BI report |
| `AI-Chatbot-Analytics-Dashboard.pdf` | PDF export of the Power BI dashboard |
| `images/` | Dashboard screenshots |

## How to View the Project

1. Open the dashboard screenshots directly in this repository.
2. Download the PDF report to view the dashboard pages.
3. Open the `.pbix` file using Microsoft Power BI Desktop to explore interactive visuals and slicers.
4. Open the Excel workbook to explore the datasets, formulas, validation checks, and analysis sheets.

## Project Limitations

- The dataset is synthetic and created for learning and portfolio demonstration.
- The analysis does not represent actual production chatbot performance.
- Blank CSAT ratings are excluded from the average CSAT calculation.
- The findings are limited to the records and attributes available in the dataset.
