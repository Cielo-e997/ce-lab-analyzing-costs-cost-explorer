# AWS Cost Analysis - March 2026

## Executive Summary

- **Total Spend (Last Month):** $0.00  
- **Change vs Previous Month:** No significant change due to minimal usage  
- **Top 3 Services:** EC2, S3, Data Transfer (all with negligible or no cost)  
- **Forecast Next Month:** Approximately $25.15  

Overall, the account shows very low usage, with most activity falling within free tier limits. No abnormal cost patterns were identified.

---

## Monthly Spend by Service

I analyzed AWS costs over the last 6 months using monthly granularity and grouping by service.

Findings:
- Costs remain consistently low across all months  
- No visible spikes or sudden increases  
- EC2 and S3 appear as the main services, but without meaningful cost impact  

This indicates stable usage with no unexpected behavior.

---

## EC2 Daily Cost Analysis

I created a report for the last 30 days with:
- Daily granularity  
- Filtered by EC2  
- Grouped by instance type  

Findings:
- Only small instance types (such as `t3.micro`) were observed  
- No noticeable daily variation  
- No spikes or anomalies detected  

This suggests that compute usage is minimal and stable.

---

## Tag-Based Cost Allocation

I attempted to group costs by tags such as `Environment` and `Owner`.

Findings:
- No data was returned for tag-based grouping  
- This likely indicates that:
  - Cost allocation tags are not enabled, or  
  - Resources are not tagged  

This limits visibility and highlights the importance of implementing tagging strategies.

---

## Cost Forecast

Using AWS Cost Explorer’s forecast feature for the next 3 months:

Findings:
- Estimated monthly cost: approximately **$25.15**  
- Forecast trend appears stable  
- Confidence interval is narrow, indicating low variability  

This suggests predictable short-term usage based on current activity.

---

## Data Transfer Analysis

I analyzed costs using a filter for `DataTransfer` usage types over the last 3 months.

Findings:
- No significant data transfer costs detected  
- No growth trend observed  
- Data transfer does not represent a meaningful portion of total cost  

---

## Key Insights

- AWS usage in this account is minimal and mostly within free tier limits  
- No unusual spikes or cost anomalies were detected  
- EC2 usage is stable and limited to small instance types  
- Lack of tagging prevents deeper cost breakdown analysis  
- Forecast indicates predictable and low future costs  

---

## Optimization Opportunities

1. **Implement tagging strategy**  
   Add tags such as `Environment`, `Owner`, and `Project` to improve cost visibility  

2. **Enable cost allocation tags**  
   Activate tags in the Billing dashboard to use them in Cost Explorer  

3. **Set up AWS Budgets**  
   Define cost alerts to monitor usage and prevent unexpected charges  

4. **Regular cost reviews**  
   Use saved reports weekly to track trends and detect changes early  

---

## Saved Reports

The following reports were created and saved in AWS Cost Explorer:

- **Monthly Spend by Service**  
- **Daily EC2 Costs**

---

## Screenshots

- `screenshots/forecast-screenshot.png`  
- `screenshots/service-breakdown-screenshot.png`  
- `screenshots/ec2-daily-costs.png` 