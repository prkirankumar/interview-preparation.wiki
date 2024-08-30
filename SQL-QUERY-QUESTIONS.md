1. Find nth highest salary?

##### Using OFFSET

``SELECT DISTINCT salary FROM table ORDER BY salary DESC LIMIT 1 OFFSET 1``

##### Using CTE

`with ordered_salary as
(
SELECT name, salary, ROW_NUMBER() OVER(ORDER BY salary DESC) rn
FROM salary_table
)
select name, salary
from ordered_salary
where rn = 5`



