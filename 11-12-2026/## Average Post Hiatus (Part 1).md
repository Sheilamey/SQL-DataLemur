## Average Post Hiatus (Part 1)

Link: [DataLemur]https://datalemur.com/questions/sql-average-post-hiatus-1)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition

Querying the number of days between each users first and last post of 2021. Getting the difference between the first and last event.  

Scope the Timeline (WHERE): Isolate only the 2021 rows. 

Bucket by User (GROUP BY): Group all 2021 posts together by user_id so every user has their own "bucket" of timestamps.

Find the Endpoints (MIN & MAX): First post of the year is the MIN(post_date) and the last post is the MAX(post_date).

Filter the Buckets (HAVING): You only want users who posted at least twice. Because COUNT(post_id) happens after grouping, you must use HAVING COUNT(post_id) > 1 (or >= 2) rather than WHERE. (If someone only posted once, MAX - MIN would just return 0!).

## Solution

```SQL
SELECT 
    user_id, 
    DATEDIFF(MAX(DATE(post_date)), MIN(DATE(post_date))) AS days_between
FROM posts
WHERE YEAR(post_date) = 2021
GROUP BY user_id
HAVING COUNT(post_id) > 1;
```