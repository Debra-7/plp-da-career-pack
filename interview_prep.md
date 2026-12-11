\# Interview Preparation



\*\*Candidate:\*\* Debra Nduku

\*\*Career Focus:\*\* Entry-Level Data Analyst



This document contains preparation for five technical interview questions and two behavioural interview questions using the STAR method. The answers demonstrate my understanding of data analytics concepts and how I apply them to practical situations.



\## Part 1: Technical Interview Questions and Answers



\### 1. SQL: How would you combine information from multiple tables, and how would you decide which JOIN to use?



\*\*Answer:\*\*



I would use SQL JOIN operations to combine related information from different tables using a common column, such as a customer ID or transaction ID.



The JOIN I choose depends on the information I want to retrieve:



\- \*\*INNER JOIN:\*\* Returns only records with matching values in both tables.

\- \*\*LEFT JOIN:\*\* Returns all records from the left table and matching records from the right table. Unmatched records from the right table appear as NULL.

\- \*\*RIGHT JOIN:\*\* Returns all records from the right table and matching records from the left table.

\- \*\*FULL OUTER JOIN:\*\* Returns all records from both tables, including unmatched records.



For example, if I wanted to analyse customer transactions, I could join a customers table with a transactions table using the customer ID.



```sql

SELECT

&#x20;   c.customer\_id,

&#x20;   c.customer\_name,

&#x20;   t.transaction\_amount

FROM customers AS c

LEFT JOIN transactions AS t

&#x20;   ON c.customer\_id = t.customer\_id;

```



I would use a LEFT JOIN if I wanted to retain all customers, including those who had not made any transactions.



\### 2. Data Cleaning: What steps would you take when given an unfamiliar dataset?



\*\*Answer:\*\*



I would begin by understanding the dataset and the objective of the analysis before making any changes.



My approach would involve:



1\. \*\*Inspecting the data:\*\* Examine the number of rows and columns, column names, data types, and sample records.

2\. \*\*Checking missing values:\*\* Identify which columns contain missing information and assess how it could affect the analysis.

3\. \*\*Checking duplicates:\*\* Determine whether duplicate records exist and whether they represent genuine repeated observations or data-entry errors.

4\. \*\*Identifying inconsistencies:\*\* Check for inconsistent date formats, spelling variations, incorrect data types, and invalid values.

5\. \*\*Investigating outliers:\*\* Determine whether unusual values are genuine observations or errors.

6\. \*\*Validating the cleaned data:\*\* Recheck the dataset to confirm that the cleaning process has not introduced additional problems.



I would avoid automatically deleting missing values or outliers. The appropriate treatment depends on the dataset, the research question, and the potential effect on the findings.



\### 3. Statistics: How would you decide whether to use the mean or median when analysing data?



\*\*Answer:\*\*



Both the mean and median measure central tendency, but they behave differently when a dataset contains extreme values.



The mean is calculated by adding all observations and dividing by the number of observations. The median is the middle value after arranging observations in order.



I would consider the distribution of the data before choosing between them.



For example, when analysing household income, a few extremely high incomes could increase the mean and make it less representative of a typical household. In that situation, the median would provide a better indication of the typical income.



However, if the data is relatively symmetrical and does not contain influential outliers, the mean can be an appropriate summary.



I would also consider presenting both measures when that provides a more complete understanding of the dataset.



\### 4. Statistical Interpretation: How would you determine whether a result from an analysis is statistically significant?



\*\*Answer:\*\*



I would start by defining the null hypothesis and alternative hypothesis.



The null hypothesis generally represents the assumption that there is no difference or relationship, while the alternative hypothesis represents the effect or relationship being investigated.



I would then select an appropriate statistical test based on the research question, data type, and assumptions.



After conducting the test, I would interpret the p-value using a predetermined significance level, commonly 0.05.



\- If the p-value is below 0.05, I would reject the null hypothesis at the 5% significance level.

\- If the p-value is at least 0.05, I would fail to reject the null hypothesis.



However, statistical significance does not automatically mean that a finding is practically important. I would also examine the effect size, confidence intervals, sample size, and context of the analysis.



For example, in my student performance analysis, I compared average scores between public and private schools and used a statistical test to assess whether the observed difference was statistically significant.



\### 5. Analytical Problem-Solving: A business reports a sudden decline in sales. How would you investigate it?



\*\*Answer:\*\*



I would approach the problem systematically, starting by confirming that the decline is genuine rather than a data reporting issue.



First, I would validate the sales data and check for missing transactions, duplicate records, changes in reporting systems, or incorrect date entries.



Next, I would compare sales across different periods to establish when the decline began and how significant it is.



I would then break down the data to identify where the decline is concentrated, looking at:



\- Product categories and individual products.

\- Branches or geographical locations.

\- Customer segments.

\- Sales representatives.

\- Daily, weekly, or monthly patterns.



Once I identify the affected areas, I would investigate possible explanations such as stock shortages, pricing changes, seasonality, reduced demand, or increased competition.



Finally, I would communicate the findings and recommend actions supported by the evidence. For example, if the decline is mainly associated with stock shortages in particular products, I would recommend reviewing inventory management and restocking processes.



\---



\## Part 2: Behavioural Interview Questions – STAR Method



\### 1. Tell me about a time you identified and resolved a technical problem.



\*\*Situation:\*\*



During my biomedical engineering internship at Nairobi Hospital, a patient monitor was not displaying ECG readings.



\*\*Task:\*\*



We needed to establish whether the problem was caused by a fault in the monitor or an issue with the ECG leads and their connections.



\*\*Action:\*\*



We tested the monitor using a vital signs simulator to verify whether it could receive and display ECG signals correctly. The monitor performed normally during the test, indicating that the equipment itself was functioning. We then investigated the ECG connections and identified incorrect ECG lead placement as the source of the problem.



\*\*Result:\*\*



We established that the monitor was operational and that the issue was related to ECG lead placement rather than an internal equipment fault. This experience reinforced the importance of systematic troubleshooting and using appropriate test equipment before recommending repairs or replacing components.



\### 2. Tell me about a challenging project you worked on and how you approached it.



\*\*Situation:\*\*



As part of my data analytics training, I worked on my capstone project titled \*Closing Africa's Tuberculosis Detection Gap\*. The project focused on understanding the gap between estimated tuberculosis cases and cases detected and reported across Africa.



\*\*Task:\*\*



I needed to analyse relevant data, identify meaningful patterns, and communicate findings that could help explain the scale of the tuberculosis detection gap.



\*\*Action:\*\*



I structured my analysis around the research question, examined relevant tuberculosis indicators, compared trends over time and across countries, and used data visualisations to communicate the findings. I also considered the limitations of the available data when interpreting the results.



\*\*Result:\*\*



The analysis showed that tuberculosis treatment coverage increased from 47% in 2015 to 74% in 2023, while approximately 666,000 cases remained undetected in 2023. The project strengthened my ability to analyse data, interpret findings, and connect analytical results to a real-world public health challenge.





