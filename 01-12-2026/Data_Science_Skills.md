## Data Science Skills

Link: [DataLemur]https://datalemur.com/questions/matching-skills)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition

Find candidates who possess all three required skills (Python, Tableau, and PostgreSQL), filter the table down to just those three skills first, then count how many matching skills each candidate has.

Filter (WHERE): Keep only rows where skill is in ('Python', 'Tableau', 'PostgreSQL').

Group (GROUP BY): Group the remaining rows by candidate_id so all of a candidate's matching skills are bundled together.

Count & Verify (HAVING): Because the problem states there are no duplicates in the candidates table, a candidate who has all 3 required skills will have a COUNT(skill) of exactly 3. Candidates like 345 (who only have Python and Tableau) will have a count of 2 and get filtered out.

Sort (ORDER BY): Order the qualifying candidate_ids in ascending order.


## Solution

```SQL
SELECT candidate_id
FROM candidates
WHERE skill IN ('Python', 'Tableau', 'PostgreSQL')
GROUP BY candidate_id
HAVING COUNT(skill) = 3
ORDER BY candidate_id ASC;
```