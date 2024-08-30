Section1:

1) Normalization and denormlization.
2) 1st2nd3rd normal form, 
3)unique Key,primary key, char, varchar, nchar, DDL, DML, DCL,TCL,DQL
4) clustered Index vs noncluster indexes
5) FUNCTION, Stored proc, triggers, CTE, Transactions, Views, Temp Table, Table var
6) Joins, subQuery,corelated query,
7) Unioun, Unioun All, WIldcard opertor, INTERSECT, Except
8) Partion over Query
9) RANK Query
10) How to optimise the SQL Query
11) Difference b/w a table varialble and temp table.
12) cursors, Live Lock
13) Drop vs Truncate
24) Nested Triggers
25)COALESCE() & ISNULL()? 
25) Delete Cascade Function
26) Stored Procedure vs functions
# **````````````Stored procedures:````````````**
````````````Stored procedures are used to perform tranaactions. ````````````
````````````Stored proecedures can have IN, INOUT and OUT variables. ````````````
````````````All the database operations insert,update and delete can be performed  ````````````
````````````Exception Handling can be done. ````````````
````````````Need not return any value.````````````
````````````We cannot call procedures from select or having and where clauses.````````````

# **````````````Function:````````````**
````````````A function only supports IN parameters. No output parameters are supported.````````````
````````````Function can be called from select clause.````````````
````````````Functions can't call stored procedures. whereas stored procedures can call functions.````````````
````````````Functions should always return some value.````````````
````````````Functions cannot perform all database operations in it. Only select is allowed.````````````
````````````Functions do not provide exception handling.````````````
````````````No transactions````````````

27) Common SQL Command
```````````#  DDL: CREATE, ALTER TABLE, DROP, TRUNCATE, and ADD COLUMN**```````````
```````````**# DML: UPDATE, DELETE, and INSERT**```````````
```````````**# DCL: GRANT and REVOKE**```````````
```````````**# TCL: COMMIT, SET TRANSACTION, ROLLBACK, and SAVEPOINT**```````````
```````````**# DQL: – SELECT**```````````

* **What is the difference between local and global variables**

Local variables can be accessed only inside the function in which they were declared. Instead, global variables, being declared outside any function, are stored in fixed memory structures and can be used throughout the entire program.

27) Drop, delete truncate differences?
28) How to find the nth highest value in a column of a table?
#### Using the OFFSET clause.
***

```SELECT * FROM table_name```
``ORDER BY column_name DESC``
``LIMIT 1``
``OFFSET 5;``
***
29) How to optimise a stored Procedure?

Create indexes and use sql profiler to find out the query performance. Based on that create the indexes on the columns that are used in joins.

30) Why CTEs?

Before CTEs, my complex queries were becoming monsters – nested subqueries everywhere!   Common Table Expressions in SQL  have been a game-changer, allowing me to break down those beasts into smaller, more manageable pieces.

But there's more!  Here's the real kicker:

In a recent study published by Scopus, one of the largest bibliographic databases for academic literature, researchers highlighted the significance of efficient data retrieval and management practices. This resonates with my belief that mastering Common Table Expressions in SQL is key to unlocking the full potential of database technologies.

31) So, what exactly are CTEs? 

Think of them as temporary named result sets you can define within your main SQL query.  These virtual tables store intermediate results, making it easier to reference them throughout your code.  Multiple CTEs can even be chained together for seriously complex tasks!

Ready to boost your SQL skills?  Watch this latest video of mine on common table expression in sql where I'll break down how to use CTEs in different scenarios. 

Also Comment and tell 

32) What are your biggest challenges with complex SQL queries?
Have you tried using CTEs before

33) What is SQL Performance Tuning?

[PERFORMANCE TUNING SQL](https://mode.com/sql-tutorial/sql-performance-tuning)

34)  How to select random rows from a table?

**USING RAND()**

`SELECT * FROM table_name
ORDER BY RAND()
LIMIT 5;`









