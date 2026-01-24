# Advanced SQL Practice  
Dataset: Parks_and_Recreation

These questions focus on **multi-table reasoning**, aggregation, and analytical thinking.
Solve them in order.

---

## 1. Basic Table Connections (JOINS)

1. Show each employee’s first name, last name, and salary.
2. Display employee names along with their occupation.
3. Show employee names with their department ID.
4. Display employee names with their department name.
5. Show all employees and their department names, including employees without a department.

---

## 2. Filtering After Joining

6. Show employees who work in department ID 1 along with their salary.
7. Display employees who work in the "Public Works" department.
8. Show employees whose salary is greater than 60,000 along with their department name.
9. Display employees who belong to the "Finance" department and earn more than 65,000.
10. Show employees who do not belong to any department, along with their salary.

---

## 3. Multiple Table Conditions

11. Show employees who are male and work in department ID 1.
12. Display female employees along with their department names.
13. Show employees older than 40 and their department names.
14. Display employees whose occupation contains the word "Director" along with their department name.
15. Show employees who earn less than 50,000 and do not belong to department ID 1.

---

## 4. Aggregation with Joins (GROUP LEVEL ANALYSIS)

16. Show the average salary for each department name.
17. Display the total salary paid by each department.
18. Count how many employees work in each department.
19. Show the maximum salary in each department.
20. Display the minimum salary for each department.

---

## 5. Filtering Grouped Results (HAVING with JOINS)

21. Show departments where the average salary is greater than 60,000.
22. Display departments that have more than 2 employees.
23. Show departments whose total salary exceeds 150,000.
24. Display departments where the maximum salary is at least 75,000.
25. Show departments that have at least one employee earning less than 30,000.

---

## 6. Cross-Table Comparisons

26. Show employees who earn more than the average salary of all employees.
27. Display employees who earn more than the average salary of their own department.
28. Show employees whose salary is the highest within their department.
29. Display employees whose salary is the lowest within their department.
30. Show employees who earn exactly the same salary as someone else.

---

## 7. Department-Level Analysis

31. Find the department with the highest average salary.
32. Find the department that pays the highest total salary.
33. Show departments that currently have no employees.
34. Display departments where all employees earn more than 50,000.
35. Show departments where at least one employee earns more than 80,000.

---

## 8. Advanced Join Reasoning

36. Show employees who work in the same department as Leslie Knope.
37. Display employees who work in departments that have more than 3 employees.
38. Show employees who belong to the department with the highest average salary.
39. Display employees who work in a department that has at least one employee earning less than 30,000.
40. Show employees who do not belong to the same department as any other employee.

---

## 9. Mixed Analytical Challenges

41. Find the employee who earns the highest salary in each department.
42. Show the second highest salary in each department.
43. Display departments ranked by average salary (highest first).
44. Show employees whose salary is above their department’s average but below the organization’s overall average.
45. Find departments where the salary range (max - min) is greater than 40,000.

---

## Instructions

- Write clean and readable queries.
- Prefer solving each question in a **single query** where possible.
- Think carefully about join type, grouping logic, and filtering order.