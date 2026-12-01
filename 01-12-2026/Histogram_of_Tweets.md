## Histogram of Tweets

Link: [DataLemur]https://datalemur.com/questions/sql-histogram-tweets)


Difficulty : Medium
DB Engine : MySQL

*********

## Intuition

Obtaining histogram of tweets per user in 2022 and count the number of users in each group.

First Aggregation (User Level): Filter the tweets to only those posted in 2022, then group by user_id to count how many tweets each individual user posted. This gives you each user's "bucket."

Second Aggregation (Bucket Level): Treat that first result as a temporary table (using a CTE or subquery), then group by the tweet count (tweet_bucket) and count how many users fall into each bucket.

## Solution

```SQL
WITH user_tweet_counts AS (
  SELECT 
    user_id, 
    COUNT(tweet_id) AS tweet_bucket
  FROM tweets
  WHERE YEAR(tweet_date) = 2022
  GROUP BY user_id
)
SELECT 
  tweet_bucket, 
  COUNT(user_id) AS users_num
FROM user_tweet_counts
GROUP BY tweet_bucket
ORDER BY tweet_bucket;
```