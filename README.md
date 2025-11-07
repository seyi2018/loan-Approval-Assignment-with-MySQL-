📊 Loan Data Analysis Using SQL
👤 Author: David Seyi Daudu

📧 Email: daudu7david@gmail.com

💻 GitHub: github.com/seyi2018

📍 Location: Lagos, Nigeria

🧠 Project Overview

This project explores a dataset of over 5,000 loan applications to uncover insights into approval patterns, applicant demographics, and financial behavior.
Using SQL, I performed data exploration, aggregation, and analysis to answer key business questions that can help lending institutions make data-driven decisions.

🎯 Objectives

Understand the loan approval rate across applicants.

Analyze how credit scores and employment experience affect approval chances.

Identify which loan purposes have the highest approval rate and loan amounts.

Investigate the impact of previous defaults on loan outcomes.

🧾 Dataset Description

The dataset (loan_data.csv) contains the following columns:

Column Name	Description
person_age	Applicant's age
person_gender	Applicant's gender
person_education	Education level
person_income	Annual income
person_emp_exp	Years of work experience
person_home_ownership	Home ownership type
loan_amnt	Loan amount requested
loan_intent	Purpose of the loan
loan_int_rate	Interest rate of the loan
loan_percent_income	Loan-to-income ratio
cb_person_cred_hist_length	Credit history length (years)
credit_score	Applicant's credit score
previous_loan_defaults_on_file	Whether applicant defaulted before (Yes/No)
loan_status	1 = Approved, 0 = Rejected
🧩 Key SQL Questions & Insights
1️⃣ What is the overall loan approval rate?
SELECT 
    CASE WHEN loan_status = 1 THEN 'Approved' ELSE 'Rejected' END AS loan_status_label,
    COUNT(*) AS total_applications,
    ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS percentage
FROM loan_data
GROUP BY loan_status_label;


Insight:
✅ Around 70% of all loan applications were approved.

2️⃣ Does credit score affect loan approval?
SELECT 
    CASE 
        WHEN credit_score < 600 THEN 'Low'
        WHEN credit_score BETWEEN 600 AND 700 THEN 'Medium'
        ELSE 'High'
    END AS credit_band,
    COUNT(*) AS total_applicants,
    ROUND(100.0 * SUM(CASE WHEN loan_status = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS approval_rate
FROM loan_data
GROUP BY credit_band
ORDER BY approval_rate DESC;


Insight:
📈 Applicants with high credit scores (>700) have the best approval rate.

3️⃣ How does work experience influence loan approval?
SELECT 
    person_emp_exp,
    COUNT(*) AS total_applications,
    ROUND(100.0 * SUM(CASE WHEN loan_status = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS approval_rate
FROM loan_data
GROUP BY person_emp_exp
ORDER BY person_emp_exp;


Insight:
👷 Applicants with 5+ years of work experience are more likely to be approved.

4️⃣ Which loan intent has the highest average loan amount and approval rate?
SELECT 
    loan_intent,
    ROUND(AVG(loan_amnt), 2) AS avg_loan_amount,
    COUNT(*) AS total_loans,
    ROUND(100.0 * SUM(CASE WHEN loan_status = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS approval_rate
FROM loan_data
GROUP BY loan_intent
ORDER BY avg_loan_amount DESC;


Insight:
💼 Personal loans have the highest loan amounts but slightly lower approval rates than education loans.

5️⃣ Does previous loan default affect loan approval?
SELECT 
    previous_loan_defaults_on_file,
    COUNT(*) AS total_applicants,
    ROUND(100.0 * SUM(CASE WHEN loan_status = 1 THEN 1 ELSE 0 END) / COUNT(*), 2) AS approval_rate
FROM loan_data
GROUP BY previous_loan_defaults_on_file;


Insight:
⚠️ Applicants with previous defaults have much lower approval rates, showing strong risk aversion by lenders.

🛠️ Tools & Technologies

SQL (PostgreSQL / MySQL) — for data querying and analysis

Excel / Power BI — for visualization and reporting

GitHub — for project documentation

🧩 Key Takeaways

Credit score and employment history are strong predictors of loan approval.

Loan purpose influences both loan size and approval likelihood.

Data-driven analysis helps financial institutions reduce risk and improve lending strategies.

📢 Connect with Me

Let’s connect and collaborate on data analytics and visualization projects!

💼 LinkedIn Profile

💻 GitHub Portfolio
