Telco Customer Churn Analysis (Python)

An exploratory analysis of customer churn at a telecom company. I used Python (pandas, matplotlib, seaborn) to find out which customers are most likely to leave and what the company could do about it.

Business Questions
What share of customers churn?
Which customer groups (contract, internet service, payment method, tenure) churn the most?
Is there a high-risk segment the company should target first?
Dataset
Source: Telco Customer Churn (Kaggle)
Size: 7,043 customers, 21 columns (7,032 after cleaning)
Key columns: Contract, InternetService, PaymentMethod, tenure, MonthlyCharges, TotalCharges, Churn
Tools
Python, pandas, matplotlib, seaborn
Google Colab (Jupyter Notebook)
Process
Loaded the CSV into a pandas DataFrame and inspected its structure.
Cleaned the data:
TotalCharges was stored as text. 11 rows were blank (brand-new customers with 0 months of tenure), so I converted the column to numbers and removed those rows.
Checked for duplicate rows and duplicate customer IDs (none found).
Created a numeric Churn_flag column (1 = left, 0 = stayed).
Calculated the overall churn rate.
Compared churn across contract type, internet service, payment method, tenure bands and monthly charges using groupby.
Identified a high-risk segment by combining the strongest risk factors.
Visualized the results and wrote recommendations.
Findings

Overall churn rate: 26.6% (1,869 of 7,032 customers left), roughly 1 in 4.

Churn by contract type

Churn by contract

Contract	Churn rate
Month-to-month	42.7%
One year	11.3%
Two year	2.8%
Churn by tenure

Churn by tenure

Tenure	Churn rate
0-12 months	47.7%
13-24 months	28.7%
25-48 months	20.4%
49-72 months	9.5%
Churn by internet service

Churn by internet service

Internet service	Churn rate
Fiber optic	41.9%
DSL	19.0%
No internet	7.4%
Churn by payment method
Payment method	Churn rate
Electronic check	45.3%
Mailed check	19.2%
Bank transfer (automatic)	16.7%
Credit card (automatic)	15.3%
Monthly charges

Monthly charges

Customers who left paid more on average: $74.44 per month, versus $61.31 for customers who stayed.

High-risk segment

631 customers (about 9% of the base) are on a month-to-month contract, in their first 12 months, on fiber optic, and pay by electronic check. 71.2% of them churned, nearly 3x the overall rate.

Key Insights
Contract type is the strongest driver. Month-to-month customers churn about 15x more than two-year customers.
New customers are most at risk. Nearly half of first-year customers leave.
Fiber optic customers churn more than twice as often as DSL customers.
Electronic check users churn the most, while customers on automatic payments churn the least.
Customers who leave pay more per month.
A small segment is extremely high-risk (71.2% churn).
Recommendations
Target the high-risk segment first with a contract upgrade offer, a service check, and an easy switch to automatic payment.
Move customers to longer contracts by offering discounts or perks for one- and two-year plans.
Invest in the first year with onboarding and check-in calls.
Investigate the fiber optic service (pricing, quality, competitor offers) to find why churn is so high.
Encourage automatic payments with a small incentive.
Limitations
This analysis shows relationships, not causes. For example, it cannot show that electronic checks cause churn.
The data is a single snapshot and has no information on why customers left.
The groups overlap (for example, fiber optic customers pay more), so the factors are not independent.
Files in this Repository
Telco_Churn_Analysis.ipynb: the full analysis notebook
images/: chart images used in this README
README.md: this file
