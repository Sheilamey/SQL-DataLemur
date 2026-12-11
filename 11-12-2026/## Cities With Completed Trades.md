## Cities With Completed Trades

Link: [DataLemur]https://datalemur.com/questions/completed-trades)


Difficulty : Easy
DB Engine : PostgreSQL

*********

## Intuition

Querying the top three cities with the highest number of completed trade orders, ordered in descending.  

Identify the Split: The trades table knows which orders were completed (status), while the users table knows where the user lives (city). Because the information is split across two tables, you must bridge them using their shared column: user_id.

Filter Early: Since you only care about 'Completed' trades, filter out 'Cancelled' ones right away so they don't pollute your totals.

Bucket & Count: Once every completed trade is linked to a city, imagine sorting all those rows into piles labeled by city name (GROUP BY), then counting how many trades are in each pile (COUNT).

Rank & Slice: Sort the piles from biggest to smallest (ORDER BY) and grab just the top 3 (LIMIT 3). 

## Solution

```SQL
SELECT 
  u.city, 
  COUNT(t.order_id) AS total_orders
FROM trades t
JOIN users u 
  ON t.user_id = u.user_id
WHERE t.status = 'Completed'
GROUP BY u.city
ORDER BY total_orders DESC
LIMIT 3;
```