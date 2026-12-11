# Junior Data Analyst – Interview Preparation

## Part 1: Technical Interview Questions

### 1. Tell me about yourself.

I am a Biomedical Engineering graduate from Kenyatta University with a First Class Honours degree. Through my academic projects and practical experience, I developed an interest in using data to understand problems and support decision-making. I have been building my data analytics skills using Python, SQL and Looker. I have worked on projects involving data cleaning, exploratory analysis, SQL queries, statistical analysis and dashboard development. I am particularly interested in applying data analytics to healthcare and business problems, and I am looking forward to growing as a Junior Data Analyst.

### 2. What is the difference between an INNER JOIN and a LEFT JOIN in SQL?

An INNER JOIN returns only records that have matching values in both tables. A LEFT JOIN returns all records from the left table, including those without a match in the right table. Where there is no match, the right table's columns contain NULL values.

For example, if I wanted to retrieve all customers, including those who have not placed any orders, I would use a LEFT JOIN between the customers and orders tables.

### 3. How would you handle missing values in a dataset?

I would first investigate the extent and pattern of the missing values to understand which columns are affected and whether there is a reason for the missing data. I would check the original source to establish whether the information can be recovered.

If it cannot be recovered, I would consider an appropriate approach depending on the nature of the data. This could involve removing records where appropriate, using a suitable imputation method, or retaining missing values if replacing them could introduce bias. I would document the approach and validate the dataset after cleaning.

### 4. If a dataset contains an extremely high salary value, would you use the mean or median to describe typical salaries?

I would use the median because it is less affected by extreme values and outliers than the mean. A very high salary can significantly increase the mean, making it less representative of what a typical employee earns. The median gives a better indication of the middle salary in a skewed distribution.

### 5. A company's sales have declined by 25%. How would you investigate the problem?

I would begin by checking the accuracy and completeness of the sales data to ensure that the decline is not caused by missing or incorrectly recorded transactions.

Next, I would compare sales over the previous three to five years, including the same period in previous years, to identify trends and possible seasonal patterns. I would break the data down by product, branch, region and sales period to identify where the decline is occurring.

I would also investigate possible contributing factors such as changes in pricing, stock availability, customer demand, transaction volumes and marketing activities. Finally, I would present the findings using clear visualisations and recommend practical actions based on the evidence.

---

## Part 2: Behavioural Questions – STAR Method

### 1. Tell me about a time you had to solve a problem.

**Situation:** During my internship at The Nairobi Hospital, a nurse reported that a patient monitor was not displaying ECG readings.

**Task:** I needed to investigate the problem and establish whether the issue was caused by the monitor itself or by an external factor.

**Action:** I started with a visual inspection of the monitor to check for any physical damage. Since I did not identify any visible faults, I connected it to a vital signs simulator to test its functionality. The monitor performed correctly during the test, so I proceeded to inspect the ECG leads and their placement on the patient. I identified that the leads had not been correctly positioned.

**Result:** I identified the cause of the problem as incorrect ECG lead placement rather than a fault in the monitor. This experience reinforced the importance of following a systematic troubleshooting process instead of immediately assuming that equipment is defective.

### 2. Tell me about a time you faced a challenge while working on a project.

**Situation:** During my data analytics capstone project, *Closing Africa's Tuberculosis Detection Gap*, I worked with data that needed to be prepared and analysed before meaningful insights could be generated.

**Task:** My responsibility was to prepare the data, investigate patterns in tuberculosis detection across African countries and communicate the findings clearly.

**Action:** I used Python to clean and prepare the dataset, SQL to retrieve and organise the information required for analysis, and Looker to develop a dashboard. I also examined trends across countries and over time, while considering the limitations of the available data.

**Result:** I developed an analytical dashboard that made the findings easier to explore and communicate. The project strengthened my ability to work through a data preparation challenge, use different analytical tools in sequence and translate findings into a visual format that can support decision-making.

---

## Part 3: Interview Preparation Reminders

- Structure behavioural answers using Situation, Task, Action and Result.
- Explain the reasoning behind technical decisions, not just the final answer.
- Use examples from academic projects and biomedical engineering experience.
- Explain technical findings in language that a non-technical audience can understand.
- Be honest about the tools and methods used in each project.
- Quantify results where reliable figures are available.
