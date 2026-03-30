# AWS Cost Analysis with Cost Explorer

## Overview

In this lab, I explored AWS Cost Explorer to understand how cloud costs are distributed across services, how usage evolves over time, and how future costs can be estimated.

The goal was to simulate a real-world FinOps scenario where a company needs visibility into its AWS spending and wants to answer key questions like:

- Which services cost the most?
- Are costs increasing over time?
- Are there any unusual spikes?
- What can we expect to spend next month?

---

## What I Did

### 1. Monthly Spend by Service

I created a report covering the last 6 months with monthly granularity, grouped by service.  

This helped me get a high-level view of where costs are coming from and identify which services are being used the most.

Even though the account has minimal usage (mostly within the free tier), this step is important because it reflects how cost distribution would look in a real environment.

---

### 2. Daily EC2 Cost Analysis

Next, I focused specifically on EC2 usage.

I created a report for the last 30 days with:
- Daily granularity  
- Grouping by instance type  
- Filtered only to EC2  

This allowed me to see how compute usage behaves over time.

In this case:
- Only small instance types (like `t3.micro`) appeared  
- There were no significant daily fluctuations  
- No unusual spikes were detected  

---

### 3. Tag-Based Cost Allocation

I attempted to analyze costs grouped by tags such as `Environment` or `Owner`.

However, no meaningful data appeared. This is most likely because:
- Cost allocation tags are not enabled  
- Resources are not tagged yet  

This highlights an important real-world lesson:  
👉 Without proper tagging, cost visibility becomes limited.

---

### 4. Cost Forecast

Using Cost Explorer’s forecasting feature, I reviewed projected costs for the next 3 months.

The forecast showed:
- An estimated monthly cost of around **$25**
- A relatively stable trend
- A narrow confidence interval (low variability)

This indicates predictable usage patterns based on current activity.

---

### 5. Data Transfer Cost Analysis

I created a report filtered by `DataTransfer` usage types and grouped by service.

The results showed:
- No significant data transfer costs  
- No noticeable growth over time  

At this stage, data transfer is not a cost driver in this account.

---

### 6. Saved Reports

To simulate a real FinOps workflow, I saved custom reports in Cost Explorer:

- **Monthly Spend by Service**
- **Daily EC2 Costs**

These reports can be reused for regular monitoring and cost reviews.

---

## Key Takeaways

- The account currently has **very low usage**, mostly within free tier limits  
- EC2 usage is minimal and stable  
- No abnormal spikes or anomalies were detected  
- Cost forecasting suggests **predictable short-term spending**  
- Lack of tagging limits deeper cost analysis  

---

## Optimization Opportunities

Even though costs are low, there are still improvements that would be important in a real environment:

- Implement a **tagging strategy** (`Environment`, `Owner`, etc.)  
- Set up **AWS Budgets** to track future spending  
- Continue reviewing Cost Explorer regularly to detect changes early  

---

## Project Structure

```text
.
├── README.md
├── docs/
│   └── cost-analysis.md
└── screenshots/
    ├── forecast-screenshot.png
    ├── service-breakdown-screenshot.png
    └── ec2-daily-costs.png