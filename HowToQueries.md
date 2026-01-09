# SQL Interview Questions and Answers for Technical Interviews
# Questions, Answer-Queries, and Explanations Sorted by Complexity

## Easy Questions

### Q1: How do you find the nth highest salary from the `employee` table (e.g., 3rd highest)?
**Answer-Query**:
```sql
SELECT DISTINCT salary
FROM employee
ORDER BY salary DESC
LIMIT 2, 1;
```
**Explanation**: This query finds the 3rd highest salary by sorting salaries in descending order, skipping the first two (LIMIT 2, 1), and using DISTINCT to avoid duplicates. The LIMIT clause ensures only the nth salary is returned.

---

### Q2: How do you fetch the top N records from the `employee` table (e.g., top 5)?
**Answer-Query**:
```sql
SELECT *
FROM employee
ORDER BY salary DESC
LIMIT 5;
```
**Explanation**: This query retrieves the top 5 employees based on salary, sorted in descending order. LIMIT 5 restricts the output to the first 5 rows.

---

### Q3: How do you find the count of employees in the 'Admin' department?
**Answer-Query**:
```sql
SELECT COUNT(*) AS employee_count
FROM employee
WHERE department = 'Admin';
```
**Explanation**: The query counts rows in the `employee` table where `department` is 'Admin' using COUNT(*). It returns a single value representing the number of employees.

---

### Q4: How do you fetch department-wise employee counts, sorted by count in descending order?
**Answer-Query**:
```sql
SELECT department, COUNT(*) AS employeecount
FROM employee
GROUP BY department
ORDER BY employeecount DESC;
```
**Explanation**: This query groups employees by `department`, counts them with COUNT(*), and sorts the results by count in descending order for easy analysis.

---

### Q5: How do you extract the first name from the `FullName` column in the `user_name` table?
**Answer-Query**:
```sql
SELECT DISTINCT SUBSTRING_INDEX(full_names, ' ', 1) AS first_name
FROM user_name;
```
**Explanation**: SUBSTRING_INDEX splits `full_names` at the first space, taking the substring before it as the first name. DISTINCT removes duplicate names.

---

### Q6: How do you find employees who are also managers in the `employee` table?
**Answer-Query**:
```sql
SELECT e1.first_name, e1.last_name
FROM employee e1
JOIN employee e2 ON e1.employee_id = e2.manager_id;
```
**Explanation**: This self-join identifies employees (e1) whose `employee_id` appears as a `manager_id` in another row (e2), indicating they are managers.

---

### Q7: How do you find employees with a bonus record in the `bonus` table?
**Answer-Query**:
```sql
SELECT *
FROM employee
WHERE employee_id IN (SELECT employee_ref_id FROM bonus);
```
**Explanation**: The subquery selects `employee_ref_id` from the `bonus` table, and the main query retrieves employees whose `employee_id` matches, ensuring they have a bonus.

---

### Q8: How do you fetch only odd-numbered rows from the `employee` table?
**Answer-Query**:
```sql
SELECT *
FROM employee
WHERE MOD(employee_id, 2) <> 0;
```
**Explanation**: The MOD function checks if `employee_id` is odd (remainder 1 when divided by 2). Rows with odd IDs are returned.

---

### Q9: How do you convert employee first names to uppercase in the `employee` table?
**Answer-Query**:
```sql
SELECT UPPER(first_name) AS First_Name
FROM employee;
```
**Explanation**: The UPPER function converts `first_name` to uppercase for all employees, useful for consistent formatting.

---

### Q10: How do you combine first and last names into a single column in the `employee` table?
**Answer-Query**:
```sql
SELECT CONCAT(first_name, ' ', last_name) AS Name
FROM employee;
```
**Explanation**: CONCAT combines `first_name`, a space, and `last_name` into a full name, displayed as a single column.

---

## Medium Questions

### Q11: How do you fetch details of employees named 'Jennifer' or 'James'?
**Answer-Query**:
```sql
SELECT *
FROM employee
WHERE first_name IN ('Jennifer', 'James');
```
**Explanation**: The IN clause filters employees whose `first_name` is either 'Jennifer' or 'James', returning their full details.

---

### Q12: How do you find employees with salaries between 100,000 and 500,000?
**Answer-Query**:
```sql
SELECT first_name, last_name, salary
FROM employee
WHERE salary BETWEEN 100000 AND 500000;
```
**Explanation**: The BETWEEN operator selects employees with salaries in the inclusive range [100,000, 500,000], returning their names and salaries.

---

### Q13: How do you find employees who joined in January 2017?
**Answer-Query**:
```sql
SELECT first_name, last_name, joining_date
FROM employee
WHERE YEAR(joining_date) = 2017 AND MONTH(joining_date) = 1;
```
**Explanation**: YEAR and MONTH functions extract the year and month from `joining_date`, filtering for January 2017 joiners.

---

### Q14: How do you find employees with the same salary?
**Answer-Query**:
```sql
SELECT e1.first_name, e1.last_name, e1.salary
FROM employee e1, employee e2
WHERE e1.salary = e2.salary AND e1.employee_id != e2.employee_id;
```
**Explanation**: This self-join pairs employees (e1, e2) with identical salaries but different IDs, identifying duplicates.

---

### Q15: How do you show all departments and the number of employees in each?
**Answer-Query**:
```sql
SELECT department, COUNT(*) AS Number_of_employees
FROM employee
GROUP BY department
ORDER BY COUNT(*) DESC;
```
**Explanation**: Groups employees by `department`, counts them with COUNT(*), and sorts by count in descending order for ranking.

---

### Q16: How do you fetch the last record from the `employee` table?
**Answer-Query**:
```sql
SELECT *
FROM employee
WHERE employee_id = (SELECT MAX(employee_id) FROM employee);
```
**Explanation**: The subquery finds the highest `employee_id`, and the main query retrieves the corresponding record, assuming IDs are sequential.

---

### Q17: How do you fetch the first record from the `employee` table?
**Answer-Query**:
```sql
SELECT *
FROM employee
WHERE employee_id = (SELECT MIN(employee_id) FROM employee);
```
**Explanation**: The subquery finds the lowest `employee_id`, and the main query retrieves the corresponding record, assuming IDs start from the lowest value.

---

### Q18: How do you fetch the last five records from the `employee` table?
**Answer-Query**:
```sql
SELECT *
FROM (SELECT * FROM employee ORDER BY employee_id DESC LIMIT 5) AS sub
ORDER BY employee_id ASC;
```
**Explanation**: The inner query selects the last 5 records by `employee_id` in descending order, and the outer query reorders them ascendingly for presentation.

---

### Q19: How do you find employees with the highest salary in each department?
**Answer-Query**:
```sql
SELECT first_name, last_name, department, MAX(salary) AS Max_Salary
FROM employee
GROUP BY department;
```
**Explanation**: Groups employees by `department`, using MAX(salary) to find the highest salary per department. Note: This query may need a subquery or CTE for full employee details.

---

### Q20: How do you fetch the top three maximum salaries from the `employee` table?
**Answer-Query**:
```sql
SELECT DISTINCT salary
FROM employee
ORDER BY salary DESC
LIMIT 3;
```
**Explanation**: Sorts unique salaries in descending order and limits to 3, returning the top three distinct salaries.

---

### Q21: How do you fetch departments with their total salary expenses?
**Answer-Query**:
```sql
SELECT department, SUM(salary) AS Total_Salary
FROM employee
GROUP BY department
ORDER BY SUM(salary) DESC;
```
**Explanation**: Groups employees by `department`, calculates total salary with SUM(salary), and sorts by total in descending order.

---

### Q22: How do you find the employee with the highest salary in the organization?
**Answer-Query**:
```sql
SELECT first_name, last_name
FROM employee
WHERE salary = (SELECT MAX(salary) FROM employee);
```
**Explanation**: The subquery finds the maximum salary, and the main query retrieves the employee(s) with that salary.

---

## Hard Questions

### Q23: How do you recommend pages liked by friends but not by the user?
**Answer-Query**: (No query provided; conceptual answer based on problem description)
```sql
SELECT DISTINCT p.page_id
FROM likes p
JOIN friends f ON p.user_id = f.friend_id
WHERE f.user_id = :user_id
AND p.page_id NOT IN (SELECT page_id FROM likes WHERE user_id = :user_id);
```
**Explanation**: Joins `likes` with `friends` to find pages liked by friends, excluding pages the user already likes. DISTINCT avoids duplicate recommendations.

---

### Q24: How do you find the employee with the highest bonus?
**Answer-Query**:
```sql
SELECT e.first_name, e.last_name, e.department, MAX(b.bonus_amount) AS max_bonus
FROM employee e
JOIN bonus b ON e.employee_id = b.employee_ref_id
GROUP BY e.department
ORDER BY max_bonus DESC
LIMIT 1;
```
**Explanation**: Joins `employee` and `bonus`, finds the maximum bonus per department, and limits to the highest overall bonus. Note: Grouping by department may limit results; remove for a single max.

---

### Q25: How do you find employees with identical salaries?
**Answer-Query**:
```sql
SELECT e1.first_name, e1.last_name, e1.salary
FROM employee e1, employee e2
WHERE e1.salary = e2.salary
AND e1.employee_id != e2.employee_id;
```
**Explanation**: Self-join identifies pairs of employees with the same salary but different IDs, listing their names and salary.

---

### Q26: What percentage of students attend school on their birthday?
**Answer-Query**:
```sql
SELECT (COUNT(ae.student_id) * 100.0 / (SELECT COUNT(*) FROM attendance_events)) AS Percent
FROM attendance_events ae
JOIN all_students s ON s.student_id = ae.student_id
WHERE MONTH(ae.date_event) = MONTH(s.date_of_birth)
AND DAY(ae.date_event) = DAY(s.date_of_birth);
```
**Explanation**: Joins attendance and student tables, counts students attending on their birthday, and calculates the percentage relative to total attendance records.

---

### Q27: How many users were active on mobile all seven days of a week?
**Answer-Query**:
```sql
SELECT COUNT(DISTINCT user_id) AS active_users
FROM (
    SELECT user_id
    FROM login_info
    WHERE device = 'mobile'
    GROUP BY user_id
    HAVING COUNT(DISTINCT DATE(login_time)) = 7
) AS active;
```
**Explanation**: Groups mobile logins by `user_id`, counts distinct login dates, and filters for users with exactly 7 days, assuming a week-long period.

---

### Q28: How do you calculate the friend request acceptance rate for a specific date?
**Answer-Query**:
```sql
SELECT COUNT(*) * 100.0 / (SELECT COUNT(*) FROM user_action WHERE action = 'sent' AND date_action = '2018-05-24') AS percent
FROM user_action a
JOIN user_action b ON a.user_id_who_sent = b.user_id_who_sent AND a.user_id_to_whom = b.user_id_to_whom
WHERE a.date_action = '2018-05-24' AND b.action = 'accepted';
```
**Explanation**: Counts accepted requests on the given date, divides by total sent requests, and expresses as a percentage.

---

### Q29: How many users follow sports accounts?
**Answer-Query**:
```sql
SELECT COUNT(DISTINCT c.follower_id) AS count_all_sports_followers
FROM sport_accounts a
JOIN all_users b ON a.sport_player_id = b.user_id
JOIN follow_relation c ON b.user_id = c.target_id;
```
**Explanation**: Joins `sport_accounts`, `all_users`, and `follow_relation` to count unique followers of sports accounts.

---

### Q30: How many active users follow each type of sport?
**Answer-Query**:
```sql
SELECT b.sport_category, COUNT(DISTINCT c.follower_id) AS user_count
FROM all_users a
JOIN sport_accounts b ON a.user_id = b.sport_player_id
JOIN follow_relation c ON a.user_id = c.target_id
WHERE a.active_last_month = 1
GROUP BY b.sport_category;
```
**Explanation**: Filters active users, joins with sports accounts and follow relations, and counts followers per sport category.

---

### Q31: What percentage of active accounts are fraud?
**Answer-Query**:
```sql
SELECT COUNT(*) * 100.0 / (SELECT COUNT(*) FROM ad_accounts WHERE account_status = 'active') AS percent
FROM ad_accounts
WHERE account_status = 'fraud';
```
**Explanation**: Counts fraud accounts and divides by total active accounts to compute the percentage of fraudulent active accounts.

---

### Q32: How many accounts became fraud today for the first time?
**Answer-Query**:
```sql
SELECT COUNT(DISTINCT account_id) AS First_time_fraud_accounts
FROM ad_accounts
WHERE account_status = 'fraud' AND date = CURDATE()
AND account_id NOT IN (
    SELECT account_id FROM ad_accounts WHERE account_status = 'fraud' AND date < CURDATE()
);
```
**Explanation**: Counts accounts marked as fraud today, excluding those previously marked fraud, ensuring first-time fraud status.

---

### Q33: How do you calculate the average time spent per user per day?
**Answer-Query**:
```sql
SELECT date, user_id, AVG(timespend_sec) AS avg_time_spent
FROM event_session_details
GROUP BY date, user_id
ORDER BY date;
```
**Explanation**: Groups session data by date and user, calculating the average time spent per user per day with AVG.

---

### Q34: How do you find the top 10 users sending the most messages?
**Answer-Query**:
```sql
SELECT user_id, messages_sent
FROM messages_detail
ORDER BY messages_sent DESC
LIMIT 10;
```
**Explanation**: Sorts users by `messages_sent` in descending order, limiting to the top 10 message senders.

---

### Q35: How do you extract distinct first names from full names?
**Answer-Query**:
```sql
SELECT DISTINCT SUBSTRING_INDEX(full_names, ' ', 1) AS first_name
FROM user_name;
```
**Explanation**: Uses SUBSTRING_INDEX to extract the first name before the first space, with DISTINCT to remove duplicates.

---

### Q36: How do you calculate the click-through rate (CTR) per app?
**Answer-Query**:
```sql
SELECT app_id,
       IFNULL(SUM(CASE WHEN type = 'click' THEN 1 ELSE 0 END) * 1.0 /
              SUM(CASE WHEN type = 'impression' THEN 1 ELSE 0 END), 0) AS CTR
FROM dialoglog
GROUP BY app_id;
```
**Explanation**: Computes CTR as clicks divided by impressions per `app_id`, using CASE to count each type and IFNULL to handle division by zero.

---

### Q37: How do you find the overall friend request acceptance rate?
**Answer-Query**:
```sql
SELECT IFNULL(ROUND(
    (SELECT COUNT(*) FROM (SELECT DISTINCT acceptor_id, requestor_id FROM request_accepted) AS A) /
    (SELECT COUNT(*) FROM (SELECT DISTINCT requestor_id, sent_to_id FROM friend_request) AS B), 2), 0) AS acceptance_rate;
```
**Explanation**: Divides distinct accepted requests by distinct sent requests, rounding to 2 decimals, with IFNULL for zero cases.

---

### Q38: How do you find the user with the most friends?
**Answer-Query**:
```sql
SELECT id
FROM (
    SELECT id, COUNT(*) AS count
    FROM (
        SELECT requestor_id AS id FROM new_request_accepted
        UNION ALL
        SELECT acceptor_id AS id FROM new_request_accepted
    ) AS a
    GROUP BY id
    ORDER BY count DESC
    LIMIT 1
) AS table1;
```
**Explanation**: Combines requestor and acceptor IDs, counts occurrences per user, and selects the user with the highest friend count.

---

### Q39: How do you find total and failed request counts per country?
**Answer-Query**:
```sql
SELECT country_code, Total_request_sent, Total_percent_of_request_sent_failed,
       CAST((Total_request_sent * Total_percent_of_request_sent_failed) / 100 AS DECIMAL) AS Total_request_sent_failed
FROM (
    SELECT country_code, SUM(count_of_requests_sent) AS Total_request_sent,
           CAST(REPLACE(IFNULL(SUM(percent_of_request_sent_failed), 0), '%', '') AS DECIMAL(2,1)) AS Total_percent_of_request_sent_failed
    FROM count_request
    GROUP BY country_code
) AS Table1;
```
**Explanation**: Aggregates requests sent and failure percentages by country, calculating failed requests as a derived metric.

---

### Q40: How do you create a histogram of user session durations?
**Answer-Query**:
```sql
SELECT FLOOR(timespend_sec / 500) * 500 AS bucket,
       COUNT(DISTINCT user_id) AS count_of_users
FROM event_session_details
GROUP BY bucket;
```
**Explanation**: Groups session durations into 500-second buckets, counting unique users per bucket for histogram visualization.

---

### Q41: How do you calculate the percentage of confirmed messages?
**Answer-Query**:
```sql
SELECT ROUND((COUNT(confirmed_no.phone_number) / COUNT(confirmation_no.phone_number)) * 100, 2) AS confirmation_rate
FROM confirmation_no
LEFT JOIN confirmed_no ON confirmed_no.phone_number = confirmation_no.phone_number;
```
**Explanation**: Joins confirmation tables, counts confirmed numbers, and computes the percentage of confirmations.

---

### Q42: How do you find users with 4 or more interactions on a specific date?
**Answer-Query**:
```sql
SELECT user_id, SUM(number_of_interactions) AS Number_of_interactions
FROM (
    SELECT user_1 AS user_id, COUNT(*) AS number_of_interactions
    FROM user_interaction
    WHERE date = '2013-03-23'
    GROUP BY user_1
    UNION ALL
    SELECT user_2 AS user_id, COUNT(*) AS number_of_interactions
    FROM user_interaction
    WHERE date = '2013-03-23'
    GROUP BY user_2
) AS table1
GROUP BY user_id
HAVING SUM(number_of_interactions) >= 4;
```
**Explanation**: Counts interactions for each user (as user_1 or user_2), sums them, and filters for users with 4+ interactions on the given date.

---

### Q43: How do you find salespeople with orders from 'Samsonic'?
**Answer-Query**:
```sql
SELECT s.name
FROM salesperson s
JOIN orders o ON s.id = o.salesperson_id
JOIN customer c ON o.cust_id = c.id
WHERE c.name = 'Samsonic';
```
**Explanation**: Joins `salesperson`, `orders`, and `customer` tables to find salespeople linked to 'Samsonic' orders.

---

### Q44: How do you find salespeople without orders from 'Samsonic'?
**Answer-Query**:
```sql
SELECT s.Name
FROM Salesperson s
WHERE s.ID NOT IN (
    SELECT o.salesperson_id
    FROM Orders o
    JOIN Customer c ON o.cust_id = c.ID
    WHERE c.Name = 'Samsonic'
);
```
**Explanation**: Excludes salespeople whose IDs appear in orders linked to 'Samsonic', returning those without such orders.

---

### Q45: How do you find salespeople with 2 or more orders?
**Answer-Query**:
```sql
SELECT s.name AS salesperson, COUNT(o.number) AS number_of_orders
FROM salesperson s
JOIN orders o ON s.id = o.salesperson_id
GROUP BY s.name
HAVING COUNT(o.number) >= 2;
```
**Explanation**: Groups orders by salesperson, counts orders, and filters for those with 2 or more orders.

---

### Q46: How do you find users who logged in over the last 30 days?
**Answer-Query**:
```sql
SELECT u.name, u.phone_num, MAX(uh.date) AS last_login
FROM user u
JOIN userhistory uh ON u.user_id = uh.user_id
WHERE uh.action = 'logged_on' AND uh.date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY u.name, u.phone_num;
```
**Explanation**: Joins `user` and `userhistory`, filters for recent logins, and returns the latest login date per user.

---

### Q47: How do you find user IDs in `User` but not in `UserHistory`?
**Answer-Query**:
```sql
SELECT u.user_id
FROM user u
LEFT JOIN userhistory uh ON u.user_id = uh.user_id
WHERE uh.user_id IS NULL;
```
**Explanation**: LEFT JOIN identifies users without matching `userhistory` records (NULL in join), indicating no history.

---

### Q48: How do you find the maximum value in `compare` without aggregates?
**Answer-Query**:
```sql
SELECT numbers
FROM compare
ORDER BY numbers DESC
LIMIT 1;
```
**Explanation**: Sorts numbers in descending order and limits to the first row, effectively finding the maximum without MAX.

---

### Q49: How many users inserted 1000–2000 images in presentations?
**Answer-Query**:
```sql
SELECT COUNT(*) AS user_count
FROM (
    SELECT user_id, COUNT(event_date_time) AS image_per_user
    FROM event_log
    GROUP BY user_id
    HAVING image_per_user BETWEEN 1001 AND 1999
) AS image_per_user;
```
**Explanation**: Counts users who inserted images, filtering for those with 1001–1999 insertions per user.

---

### Q50: How do you find the most recent login time per user?
**Answer-Query**:
```sql
SELECT user_id, MAX(login_time) AS recent_login
FROM login_info
GROUP BY user_id
ORDER BY recent_login DESC
LIMIT 1;
```
**Explanation**: Groups logins by `user_id`, finds the latest `login_time` with MAX, and limits to the most recent overall login.

---

## Notes for Interview Preparation
- **Practice**: Test these queries on platforms like LeetCode, HackerRank, or SQLZoo.
- **Optimize**: Explain performance considerations (e.g., indexing for joins, avoiding subqueries).
- **Edge Cases**: Handle NULLs, duplicates, and large datasets.
- **Concepts**: Be ready to discuss joins, group by, subqueries, and window functions.
- **DBMS**: Know syntax variations (e.g., MySQL vs. PostgreSQL LIMIT/OFFSET).