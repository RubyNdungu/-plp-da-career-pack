Data Analytics Interview Preparation
Part 1: Technical Questions
1. Explain a LEFT JOIN in SQL and when you would use it over an INNER JOIN.
•	Answer: A LEFT JOIN returns all records from the left (primary) table and the matched records from the right table. If there is no match in the right table, the result still includes the row from the left table with NULL values for the right table's columns.
•	When to use it: I use a LEFT JOIN when I want to preserve the complete dataset from my main table without losing records that lack corresponding entries in a secondary table. For example, when calculating user funnel conversion from a Signups table to a Transactions table, a LEFT JOIN keeps users who signed up but never transacted, whereas an INNER JOIN would drop them and artificially inflate conversion rates.
2. How do you handle missing data in a dataset?
•	Answer: My approach depends on the mechanism of missingness (random vs. systematic) and the proportion of missing values:
1.	Investigate first: In pandas, I check the percentage of nulls per column (.isna().mean()) and verify whether missing values cluster around specific dates, categories, or system states.
2.	Drop: If a non-critical column is missing over 50–60% of its values, or if a tiny fraction of rows (<2%) have random missingness, I drop them.
3.	Impute: For numerical columns, I impute using the median (when skewed by outliers) or mean (when symmetric). For categorical columns, I fill with "Unknown" or the mode so I don't lose valuable rows during grouping.
3. What is the difference between mean and median, and when do you prefer one over the other?
•	Answer: The mean is the arithmetic average of all values, while the median is the exact middle value when the data is sorted in ascending order.
•	When to prefer each: Because the mean factors in every value, extreme outliers pull it up or down. I prefer the median when analyzing skewed business metrics—such as transaction sizes, session durations, or customer spend—because a small group of high-volume users will skew the mean upward and misrepresent the typical customer. I use the mean when the distribution is roughly symmetric without extreme outliers.
4. What does a p-value mean in A/B testing and hypothesis testing?
•	Answer: A p-value is the probability of observing a difference at least as extreme as the one in our sample data, assuming the null hypothesis ($H_0$ — that there is no real difference between Variant A and Variant B) is true.
•	Practical interpretation: It is not the probability that the null hypothesis is true. Instead, it measures evidence against $H_0$. If our p-value is below our significance threshold (typically $\alpha = 0.05$), we reject $H_0$ and conclude the observed lift is statistically significant rather than random noise—while also checking practical significance (effect size) before recommending a rollout.
5. How would you investigate a sudden 20% drop in daily sales?
•	Answer: I follow a structured, top-down diagnostic checklist:
1.	Verify Data & Pipeline Integrity: Confirm the drop isn't a tracking bug, delayed ETL ingestion, or broken logging event.
2.	Check Seasonality & Timing: Determine whether it is a sharp cliff (pointing to a technical outage or bad deployment) or a gradual dip, and compare against day-of-week or holiday patterns.
3.	Segment the Business Metrics: Slice revenue into Traffic × Conversion Rate × Average Order Value (AOV), and break down by region, platform (Android/iOS/Web), product category, and payment channel to isolate where the drop occurred.
4.	Audit Internal & External Changes: Cross-reference with recent app releases, pricing/promo changes, payment gateway downtime, or competitor activity before presenting root causes and next steps.
Part 2: Behavioural Questions (STAR Method)
Story 1: Wrangling a Messy Dataset Under a Deadline (Weeks 3–6 Workflow)
•	Question: Tell me about a time you had to clean or analyze a difficult dataset to answer a specific business question.
•	Situation: During my PLP Capstone project, I worked with a raw dataset of [X,000] records to evaluate [business problem, e.g., customer retention and transaction performance]. During initial profiling in pandas, I discovered inconsistent date formats, duplicate records, and missing categorical labels across roughly 15% of the rows.
•	Task: I needed to build a clean, reliable dataset within two days so my SQL business metrics and visual storytelling wouldn't be distorted by bad data.
•	Action: I built a reproducible cleaning script in Python using pandas. I standardized timestamps, deduplicated records using composite keys, imputed skewed numerical nulls with the median, and grouped missing categories into an "Unspecified" label after verifying they weren't tied to a system failure. I also added row-count checks after every transformation.
•	Result: I eliminated duplicate inflation and documented all cleaning assumptions in my repository README. This gave me a trustworthy baseline to uncover that [insert key finding, e.g., a specific user segment accounted for X% of drop-offs], forming the core of my final recommendations.
Story 2: Translating SQL & A/B Test Findings into Visual Storytelling (Weeks 4–5 Workflow)
•	Question: Describe a time you had to explain technical findings or statistical results to a non-technical audience.
•	Situation: While analyzing business metrics and A/B test results in Weeks 4 and 5, my initial analysis contained dense SQL outputs, distribution plots, and hypothesis test statistics ($p$-values and confidence intervals).
•	Task: I needed to present my findings to peers and my mentor in under five minutes so they could immediately grasp the business takeaway and decide whether to adopt the tested change.
•	Action: Instead of walking through code or statistical formulas, I structured my presentation around a single headline insight. I created a clean, annotated Matplotlib/Seaborn comparison chart highlighting the conversion difference between control and treatment groups, translated the $p$-value into plain English ("less than a 5% chance this lift happened by luck"), and paired it with one concrete recommendation.
•	Result: My audience immediately understood the business impact without getting bogged down in technical jargon, and my mentor highlighted the clarity of my visual storytelling—a structure I carried directly into my Week 6 Capstone presentation.

