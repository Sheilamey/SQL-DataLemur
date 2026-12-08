## Unfinished Parts

Link: [DataLemur]https://datalemur.com/questions/tesla-unfinished-parts)


Difficulty : Easy
DB Engine : PostgreSQL

*********

## Intuition

Querying parts that have began the assembly process but are not finished.

Unfinished parts lack a finish_date column, use the WHERE clause to filter finish_date column for nulls.


## Solution

```SQL
SELECT part,
        assembly_step
FROM parts_assembly
WHERE finish_date ISNULL;
```