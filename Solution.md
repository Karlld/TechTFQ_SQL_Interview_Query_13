```sql
WITH managers AS (SELECT m.id AS man_id,
				         m.name AS man_name,
				         e.id AS emp_id,
				         e.name AS emp_name,
				         e.manager AS manager
				   FROM employee_managers AS m
                   INNER JOIN employee_managers AS e ON m.id = e.manager
				 )
				 
    SELECT man_name AS manager,
	       COUNT(man_name) AS no_of_employees
		FROM managers 
		GROUP BY man_name
		ORDER BY no_of_employees DESC;
```
		 
| manager | no_of_employees |
|---------|-----------------|
| Sundar |	5 |
| Alison | 3 |
| Larry |	3 |
| Kent |	2 |
| Ruth | 1 |
