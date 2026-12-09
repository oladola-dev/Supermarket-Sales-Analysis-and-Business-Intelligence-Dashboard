# Supermarket-Sales-Analysis-and-Business-Intelligence-Dashboard
This is an end-to-end supermarket sales analysis project using Excel, SQL Server, and Power BI to uncover sales trends, customer behaviour, product performance, and actionable business insights.


# Supermarket Sales Analysis and Business Intelligence Dashboard

**A Data Analytics Project using Microsoft Excel, SQL Server (SSMS), and Power BI**

**Author:** Olalekan Olayinka Daniel  
**Project Category:** Data Analytics | Business Intelligence  
**Analysis Period:** January–March 2019  
**Dataset:** Supermarket Sales Dataset

________________________________________
# TABLE OF CONTENTS
1.	Executive Summary
2.	Introduction
3.	Background and Business Context
4.	Project Objectives
5.	Dataset Overview
6.	Tools and Technologies Used
7.	Project Methodology
o	7.1 Data Understanding and Initial Inspection
o	7.2 Data Cleaning and Preparation
o	7.3 Data Quality Validation
o	7.4 Exploratory Data Analysis Using SQL
o	7.5 Advanced SQL Analysis
o	7.6 Dashboard Development Using Power BI
8.	Key Performance Indicators
9.	Analysis and Findings
o	9.1 Overall Sales Performance
o	9.2 Sales Performance by Branch and City
o	9.3 Product Line Performance
o	9.4 Customer Type Analysis
o	9.5 Sales Distribution by Gender
o	9.6 Payment Method Analysis
o	9.7 Monthly Sales Performance
o	9.8 Product Demand Analysis
o	9.9 Transaction Value Analysis
10.	Power BI Dashboard Overview
11.	Key Business Insights
12.	Business Recommendations
13.	Challenges Encountered and Solutions
14.	Project Limitations
15.	Conclusion
16.	Skills Demonstrated
________________________________________
# 1. EXECUTIVE SUMMARY
This project examines supermarket sales data covering the period from January to March 2019, with the aim of understanding sales performance, customer purchasing behaviour, product demand, payment preferences, and differences in performance across supermarket branches.
The analysis was carried out using Microsoft Excel, SQL Server Management Studio (SSMS), and Microsoft Power BI. Each tool played a different role in the project, from preparing and validating the dataset to querying the information and presenting the findings through an interactive dashboard.
The dataset contains 1,000 transactions and records a total sales value of 322,967.43, with 5,510 units sold during the three-month period. The average transaction value was 322.97.
One of the notable findings was that Naypyitaw recorded the highest total sales among the three cities, while Yangon recorded the highest number of transactions. Food and Beverages generated the highest sales among the six product lines, whereas Electronic Accessories recorded the highest quantity sold.
The analysis also revealed that members generated slightly higher sales than normal customers, while cash transactions accounted for the largest sales value among the three payment methods.
To make the results easier to understand, an interactive Power BI dashboard was developed. It brings the major performance indicators and analytical findings together and allows users to explore the data through filters such as city, product line, customer type, gender, and payment method.
Overall, this project demonstrates how raw transactional data can be transformed into meaningful information that supports business understanding and informed decision-making.
# 2. INTRODUCTION
Data plays an important role in how modern businesses operate. Organizations generate large amounts of information through daily activities, including customer transactions, product purchases, payments, inventory movements, and sales records.
However, having access to data does not automatically translate into better business decisions. The real value comes from the ability to organize, examine, interpret, and communicate that information effectively.
This project focuses on analyzing supermarket sales records to identify patterns and understand how different factors contribute to the business's overall sales performance.
Rather than looking at sales figures alone, the analysis considers several dimensions, including geographical performance, product categories, customer characteristics, payment methods, and changes in sales over time.
The project also provided an opportunity to apply practical data analytics techniques across multiple tools. Microsoft Excel was used for initial data preparation, SQL Server Management Studio was used for data querying and analysis, and Power BI was used to develop an interactive dashboard for presenting the results.
# 3. BACKGROUND AND BUSINESS CONTEXT
Supermarkets operate in a competitive environment where understanding customer behaviour and sales performance is essential.
Management may need answers to questions such as:
•	Which branch generates the highest sales?
•	Which product categories contribute most to revenue?
•	Are members purchasing more than normal customers?
•	Which payment methods are most commonly used?
•	How does sales performance change from one month to another?
•	Which products record the highest demand?
•	How consistently do branches perform against their respective average transaction values?
These questions formed the basis of the investigation.
The project approaches the dataset from a business intelligence perspective. The intention is not simply to calculate totals, but to interpret the results and identify areas that could be useful to supermarket management.
# 4. PROJECT OBJECTIVES
The major objective was to analyze supermarket sales data and develop an interactive dashboard that communicates the findings clearly.
The specific objectives were to:
1.	Inspect and understand the structure and quality of the dataset.
2.	Clean and prepare the data for analysis.
3.	Validate important fields and identify possible data quality issues.
4.	Calculate key sales performance indicators.
5.	Analyze sales performance across the three supermarket branches.
6.	Examine the performance of individual product lines.
7.	Investigate purchasing patterns among different customer groups.
8.	Compare sales across payment methods and gender categories.
9.	Examine monthly sales performance and product demand.
10.	Use SQL to perform exploratory and more advanced analytical operations.
11.	Develop an interactive Power BI dashboard.
12.	Present findings and recommendations that could support business decisions.
# 5. DATASET OVERVIEW
The project used a supermarket sales dataset containing transactional records from January to March 2019.
The dataset consists of 1,000 records, with each invoice representing a transaction.
The information includes details about the supermarket branch, customer characteristics, products purchased, quantities, prices, taxes, payment methods, dates, and transaction totals.
Some of the important fields used in the analysis include:
	
Column	Description
Invoice ID	Unique identifier for each transaction
Branch	Supermarket branch identifier
City	City where the branch operates
Customer Type	Customer classification: Member or Normal
Gender	Recorded gender category
Product Line	Product category purchased
Unit Price	Price per unit of a product
Quantity	Number of units purchased
Tax	Recorded 5% tax amount
Total	Total transaction value, including tax
Date	Transaction date
Time	Transaction time
Payment	Payment method used
COGS	Cost of goods sold


The dataset contains three branches:
•	Branch A – Yangon
•	Branch B – Mandalay
•	Branch C – Naypyitaw
It also contains six product lines:
•	Electronic Accessories
•	Fashion Accessories
•	Food and Beverages
•	Health and Beauty
•	Home and Lifestyle
•	Sports and Travel
The analysis was limited to the information available in the dataset. No additional customer demographics, inventory records, or operating expenses were introduced.
# 6. TOOLS AND TECHNOLOGIES USED
Three major tools were used throughout the project.
6.1 Microsoft Excel
Excel was used during the initial stage of the project to inspect, clean, organize, and prepare the dataset.
Some of the activities included reviewing column structures, checking records, identifying inconsistencies, and preparing the data for subsequent analysis.
Excel was particularly useful for understanding the dataset before moving into SQL.
6.2 SQL Server Management Studio (SSMS)
SQL Server Management Studio was used to work with the dataset stored in a SQL Server database.
The SQL analysis covered data validation, aggregation, grouping, filtering, sorting, subqueries, Common Table Expressions (CTEs), and window functions.
These operations made it possible to examine the dataset from different analytical perspectives and answer specific business questions.
6.3 Microsoft Power BI
Power BI was used to transform the analytical results into an interactive dashboard.
The dashboard presents key performance indicators and visualizations that make it easier to identify patterns and compare performance across different business dimensions.
Features such as slicers were incorporated to allow users to filter the report and explore specific parts of the dataset.
# 7. PROJECT METHODOLOGY
The project followed a structured workflow, beginning with data inspection and ending with the presentation of findings.
## 7.1 Data Understanding and Initial Inspection
The first stage involved examining the dataset to understand its structure, available fields, and the type of information recorded.
This was important because the quality of an analysis depends partly on understanding what each column represents and how the fields relate to one another.
The dataset was found to contain 1,000 transactional records.
## 7.2 Data Cleaning and Preparation
Before carrying out the analysis, the dataset was reviewed and prepared in Excel.
The preparation stage focused on making sure the information was organized and suitable for further analysis.
The review also identified fields that required special attention, including a duplicated gender field and an additional column containing only a small number of non-null values.
The duplicated gender field was checked against the original gender column, while the additional column was retained but excluded from the main analysis because it contained unrelated pivot calculations.
## 7.3 Data Quality Validation
After the initial preparation, the data was validated using SQL Server.
The validation process included checking:
•	Total number of records.
•	Number of unique invoice identifiers.
•	Consistency between the two gender columns.
•	The presence of null values in the additional column.
•	General consistency of the transactional records.
The validation confirmed that the dataset contained 1,000 records and 1,000 unique invoice identifiers.
The gender comparison also confirmed that the duplicated gender field matched the original field across the records.
These checks helped establish confidence in the dataset before proceeding with the exploratory analysis.
## 7.4 Exploratory Data Analysis Using SQL
The next stage involved using SQL to investigate the dataset and answer the business questions identified at the beginning of the project.
The analysis included:
•	Overall sales performance.
•	Branch and city comparisons.
•	Product line performance.
•	Customer type comparisons.
•	Gender-based sales distribution.
•	Payment method analysis.
•	Monthly sales trends.
•	Daily transaction patterns.
•	Time-based transaction analysis.
•	Product demand.
•	Cost of goods sold and tax distribution.
SQL aggregation functions and grouping operations were particularly useful in summarizing the transactional records.
## 7.5 Advanced SQL Analysis
Beyond the basic exploratory queries, additional SQL techniques were applied to investigate the data more deeply.
Common Table Expressions were used to organize analytical steps and calculate category-level performance against overall averages.
Window functions were used to compare category sales with the average sales across product categories.
Subqueries were also used to identify transactions above the overall average transaction value and to compare individual transactions against their respective branch averages.
One useful result from this analysis was the percentage of transactions exceeding the average transaction value within each branch.
The results showed that the three branches had relatively similar proportions, ranging from approximately 40% to 41%.
## 7.6 Dashboard Development Using Power BI
After completing the SQL analysis, the dataset was connected to Power BI.
Measures and calculated columns were created to support the dashboard, including fields for month name, month number, day name, and day number.
The dashboard was designed to present the most important performance indicators and sales comparisons in a single report.
Filters were also added to make the dashboard interactive and allow users to explore specific categories of interest.
# 8. KEY PERFORMANCE INDICATORS
The following indicators were used to summarize the overall performance of the supermarket during the analysis period.
KPI	Result
Total Sales	322,967.43
Total Transactions	1,000
Total Quantity Sold	5,510
Average Transaction Value	322.97
Total COGS	307,587.38
Total Tax	15,380.05
Understanding the figures
Total Sales represent the sum of all transaction totals recorded in the dataset.
Total Transactions represents the number of unique invoices.
Total Quantity Sold measures the total number of units purchased.
Average Transaction Value represents the average value of a transaction, calculated by dividing total sales by the number of transactions.
COGS represents the recorded cost of goods sold, while Total Tax represents the sum of the tax amounts recorded.
It is important to distinguish between sales and profit. The total sales figure in this dataset should not be interpreted as net profit because operating expenses and other relevant cost information are not available.
# 9. ANALYSIS AND FINDINGS
This section presents the major findings obtained from the SQL analysis.
## 9.1 Overall Sales Performance
The supermarket recorded total sales of 322,967.43 from 1,000 transactions during the three-month period.
A total of 5,510 units were sold, while the average transaction value stood at 322.97.
The figures provide an overview of the business's transactional activity during the period under consideration.
The average transaction value is particularly useful because it gives an indication of the average amount recorded per invoice. It should not be confused with the average amount spent by an individual customer over multiple visits.
## 9.2 Sales Performance by Branch and City
The supermarket operated across three branches located in Yangon, Mandalay, and Naypyitaw.
The analysis produced the following results:
Branch	City	Transactions	Total Sales	Average Transaction Value
A	Yangon	340	106,200.57	312.35
B	Mandalay	332	106,198.00	319.87
C	Naypyitaw	328	110,568.86	337.10

Naypyitaw recorded the highest sales value, despite having the lowest number of transactions among the three branches.
Yangon recorded the highest number of transactions and the highest quantity sold.
Interestingly, the difference in total sales between Yangon and Mandalay was very small.
This suggests that transaction volume alone does not determine total sales performance. The average value of transactions also contributes to the overall result.
Naypyitaw's higher average transaction value helped it record the highest total sales.
## 9.3 Product Line Performance
The analysis examined the contribution of the six product lines to overall sales.
Product Line	Total Sales	Units Sold
Food and Beverages	56,144.96	952
Sports and Travel	55,123.00	920
Electronic Accessories	54,337.64	971
Fashion Accessories	54,306.03	902
Home and Lifestyle	53,861.96	911
Health and Beauty	49,193.84	854

Food and Beverages generated the highest sales value, making it the leading product line by revenue.
Electronic Accessories recorded the highest quantity sold, with 971 units.
Health and Beauty recorded the lowest sales value and the lowest quantity sold among the six categories.
An interesting observation is that the product line with the highest sales value was not the same as the product line with the highest quantity sold.
This shows why both revenue and quantity should be examined when evaluating product performance.
## 9.4 Customer Type Analysis
The dataset classified customers into two groups: Members and Normal customers.
Customer Type	Transactions	Units Sold	Total Sales	Average Transaction Value
Member	501	2,785	164,223.81	327.79
Normal	499	2,725	158,743.62	318.12

Members generated slightly higher sales than normal customers.
The difference in total sales was approximately 5,480.19.
Members also recorded a slightly higher average transaction value.
Although the difference is not particularly large, it provides an interesting observation about the purchasing patterns of the two customer groups.
Further analysis would be required to determine whether membership itself influences spending behaviour.
## 9.5 Sales Distribution by Gender
The sales distribution by gender was as follows:
Gender	Transactions	Units Sold	Total Sales	Average Transaction Value
Female	501	2, 869	167,883.26	335.10
Normal	499	2,641	155,084.17	3110.79

Female customers accounted for approximately 51.98% of total sales, while male customers accounted for approximately 48.02%.
The difference in sales value was 12,799.09.
The figures show a higher recorded sales contribution from female customers during the period.
However, these results describe the transactions in the dataset and should not be interpreted as evidence that one gender generally spends more than another.
## 9.6 Payment Method Analysis
Three payment methods were recorded: Cash, Ewallet, and Credit Card.
Payment Method	Transactions	Units Sold	Total Sales
Cash	344	1,896	112,206.76
E Wallet	345	1,892	109,993.38
Credit Card	311	1,722	100,767.29

Cash recorded the highest total sales value and quantity sold.
E Wallet recorded the highest number of transactions, although its total sales were slightly lower than cash.
Credit Card recorded the lowest sales value and the lowest number of transactions among the three payment methods.
The differences suggest that all three payment methods contributed meaningfully to the supermarket's sales activity.
The supermarket should therefore continue to accommodate different payment preferences rather than relying on a single payment channel.
## 9.7 Monthly Sales Performance
The monthly sales analysis produced the following results:
Month	Transactions	Total Sales	Units Sold
January 2019	344	116,292.11	1,965
February 2019	345	97,219.58	1,654
March 2019	311	109,455.74	1,891

January recorded the highest sales, with 116,292.11.
February experienced a decline in sales, recording 97,219.58.
March showed an improvement compared with February, reaching 109,455.74. However, it did not return to January's level.
The monthly trend highlights a noticeable fluctuation in sales during the period.
Since the dataset covers only three months, it would be inappropriate to describe this pattern as a long-term seasonal trend. Additional months or years of data would be needed for that type of conclusion.
## 9.8 Product Demand Analysis
Product demand was examined using the quantity sold for each product line.
Electronic Accessories recorded the highest demand, with 971 units sold.
Food and Beverages followed with 952 units, while Sports and Travel recorded 920 units.
Health and Beauty had the lowest quantity sold, with 854 units.
The results provide useful information for understanding the relative demand for different product categories.
For supermarket management, this type of analysis can support further investigation into inventory planning, product availability, and stock replenishment.
However, quantity sold alone does not establish whether a product is profitable or whether its stock level is sufficient.
## 9.9 Transaction Value Analysis
The analysis also investigated transactions in relation to average transaction values.
Across all 1,000 transactions, 404 transactions exceeded the overall average transaction value of approximately 322.97.
This represents 40.4% of all transactions.
A further comparison was made between individual transactions and the average transaction value of their respective branches.
Branch	City	Total Transactions	Above Branch Average	Percentage
A	Yangon	340	137	40.29%
B	Mandalay	332	136	40.96%
C	Naypyitaw	328	135	41.16%

Naypyitaw recorded the highest proportion of transactions above its branch average, while Yangon recorded the lowest.
However, the differences were marginal.
The result indicates that the proportion of higher-value transactions was relatively consistent across the three branches.
# 10. POWER BI DASHBOARD OVERVIEW
The final stage of the project involved developing an interactive dashboard in Microsoft Power BI.
The dashboard was designed to provide a consolidated view of the supermarket's sales performance without requiring users to examine individual SQL query results.
The report is titled Supermarket Sales Performance Dashboard.
Dashboard components
The dashboard includes six key performance indicator cards:
•	Total Sales
•	Total Transactions
•	Total Quantity Sold
•	Average Transaction Value
•	Total COGS
•	Total Tax
It also includes visualisations covering:
•	Monthly Sales Trend
•	Sales by Product Line
•	Sales by City
•	Sales by Payment Method
•	Sales by Customer Type
•	Sales by Gender
•	Quantity Sold by Product Line
•	Sales by Day of the Week
Interactive filtering
To improve the user experience, slicers were added for:
•	City
•	Product Line
•	Customer Type
•	Gender
•	Payment Method
These filters allow users to narrow the dashboard to a particular business category and examine how the performance indicators change.
For example, selecting a particular city allows the user to examine its sales performance independently of the other branches.
The dashboard also includes a reset option to return the report to its default view.
The overall design uses a dark blue theme to maintain a consistent visual appearance across the report.
Dashboard Screenshot
 
# 11. KEY BUSINESS INSIGHTS
Several important observations emerged from the analysis.
**1. Naypyitaw leads in total sales.**
Although it recorded fewer transactions than Yangon, Naypyitaw generated the highest sales value. Its higher average transaction value contributed to this result.
**2. Food and Beverages is the leading product line by sales.**
This category generated the highest revenue among the six product lines.
**3. Electronic Accessories has the highest quantity sold.**
This category recorded 971 units, indicating the highest recorded product demand by volume.
**4. Members contribute slightly more sales.**
Members generated 164,223.81 compared with 158,743.62 from normal customers.
**5. Cash remains an important payment channel.**
Cash recorded the highest total sales value, while E Wallet had the highest transaction count.
**6. January was the strongest month.**
Sales declined in February and recovered in March, although March remained below January.
**7. Branch performance is relatively balanced in above-average transactions.**
All three branches recorded approximately 40% to 41% of their transactions above their respective branch averages.
These observations provide a useful starting point for further business investigation.
# 12. BUSINESS RECOMMENDATIONS
Based on the findings, the following recommendations could be considered by supermarket management.
## 12.1 Review the Performance of Each Branch
Naypyitaw's higher average transaction value makes it worth investigating the factors contributing to its performance.
Management could examine product combinations, pricing, customer preferences, and promotional activities at the branch.
## 12.2 Monitor Product Availability
Electronic Accessories recorded the highest quantity sold, while Food and Beverages generated the highest sales.
Management could use these findings as a starting point when reviewing stock availability and replenishment priorities.
## 12.3 Investigate the February Sales Decline
The decline in February sales deserves further examination.
Management could investigate whether changes in product availability, customer traffic, promotions, or other operational factors contributed to the decrease.
The available dataset does not establish the cause of the decline.
## 12.4 Continue Supporting Multiple Payment Methods
Since Cash, E Wallet, and Credit Card all contributed significantly to sales, maintaining a variety of convenient payment options would be sensible.
## 12.5 Evaluate Membership Performance
Members generated slightly higher sales and average transaction values than normal customers.
The supermarket could investigate whether membership benefits encourage repeat purchases or higher spending. This would require additional customer-level information.
## 12.6 Improve Future Business Reporting
The interactive dashboard can serve as a foundation for regular sales monitoring.
With additional data, management could extend the analysis to inventory levels, profit margins, customer retention, operating expenses, and longer-term sales trends.
# 13. CHALLENGES ENCOUNTERED AND SOLUTIONS
Working through this project involved several practical challenges, particularly when moving between different analytical tools.
Data Quality and Validation
One challenge was determining whether all fields were suitable for analysis.
The presence of a duplicated gender column and an additional column containing pivot calculations required further inspection.
This was addressed through data validation and by excluding the unrelated field from the main analysis.
SQL Query Errors
During the SQL stage, some queries produced errors involving aggregate functions and subqueries.
These issues required restructuring the queries and using CTEs to separate calculations into manageable steps.
This provided practical experience in understanding how SQL Server processes aggregate expressions and nested queries.
Understanding Different SQL Techniques
The project involved moving beyond basic SELECT statements to more advanced concepts such as CTEs, correlated subqueries, and window functions.
Working through these techniques improved the ability to structure queries and solve analytical problems.
Power BI Date Formatting
Another challenge arose when creating month and weekday fields in Power BI.
Some DAX formatting functions were restricted by the Direct Query model.
This was addressed by creating date-related columns using alternative DAX expressions and sorting month names using their corresponding month numbers.
Dashboard Number Formatting
Some KPI cards displayed abbreviated figures using the K notation.
Although this is a normal Power BI display option, it required additional formatting adjustments to show complete figures.
The dashboard was retained with the available display settings rather than allowing this minor presentation issue to delay the project.
These challenges were useful learning experiences because they demonstrated that real-world data analysis often involves troubleshooting, testing, and refining the approach.
14. PROJECT LIMITATIONS
Although the project provides useful insights, some limitations should be acknowledged.
Limited observation period: The dataset covers only January to March 2019. It is therefore insufficient for making strong conclusions about annual performance or long-term seasonal patterns.
Limited customer information: The available customer classification is restricted to Member and Normal categories, alongside the recorded gender field. There is insufficient information for detailed customer segmentation or individual customer lifetime value analysis.
No operating expense information: The dataset contains COGS and tax figures, but does not provide all the information required to calculate net profit.
No inventory records: The analysis identifies quantities sold but does not include opening stock, closing stock, stock replenishment, or stock-out information.
Limited explanation of sales changes: The analysis identifies differences between months and branches, but the dataset does not explain the underlying causes of those differences.
These limitations do not invalidate the analysis. They simply define the extent to which the findings should be interpreted.
# 15. CONCLUSION
This supermarket sales analysis project provided an opportunity to work through a complete data analytics workflow, beginning with raw transactional information and ending with an interactive business intelligence dashboard.
Using Microsoft Excel, SQL Server Management Studio, and Power BI, the project covered data preparation, validation, exploratory analysis, advanced SQL operations, data visualization, and business interpretation.
The analysis revealed several interesting patterns. Naypyitaw generated the highest total sales, Food and Beverages led in sales value, Electronic Accessories recorded the highest quantity sold, and members contributed slightly more sales than normal customers.
The monthly analysis also showed that January was the strongest month, followed by a decline in February and a recovery in March.
Beyond the numerical results, one of the most valuable aspects of the project was the process of translating analytical findings into understandable business observations.
The experience strengthened my practical understanding of data analytics and demonstrated how different tools can work together to support data-driven decision-making.
This project also forms part of my continued development in data analytics, particularly in SQL, Excel, and Power BI.

# 16. SKILLS DEMONSTRATED

### Microsoft Excel
- Data inspection and cleaning
- Data preparation and organisation
- Initial data quality checks

### SQL Server Management Studio
- Data querying, filtering, and sorting
- Aggregate functions and `GROUP BY`
- Common Table Expressions (CTEs)
- Subqueries and correlated subqueries
- Window functions
- Data validation and exploratory analysis

### Microsoft Power BI
- DAX measures and calculated columns
- KPI cards
- Bar and column charts
- Donut charts and line charts
- Date fields and chronological sorting
- Slicers and interactive filtering
- Dashboard formatting and presentation

### Analytical and Business Skills
- Exploratory data analysis
- Business interpretation
- Performance comparison
- Trend analysis
- Analytical problem-solving
- Communicating findings through visualisations

________________________________________
## Project Author

**Olalekan Olayinka Daniel**  
Data Analytics | Mathematics | Business Intelligence

- **GitHub:** [oladola-dev](https://github.com/oladola-dev)
- **LinkedIn:** [Olalekan Olayinka Daniel](https://linkedin.com/in/olalekan-olayinka-206135194)
