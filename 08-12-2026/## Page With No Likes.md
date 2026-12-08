## Page With No Likes

Link: [DataLemur]https://datalemur.com/questions/sql-page-with-no-likes)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition

Querying IDs for Facebook pages without likes. Order the result by pages IDS ascending. 

Think of pages as your master list of all pages, and page_likes as a log of activity. If you connect these two tables using a LEFT JOIN, SQL keeps every single page from the pages table and tries to match it with likes from page_likes.

If a page has likes, the columns from page_likes will be filled with data (like user_id and liked_date).

If a page has zero likes, there is no match in page_likes, so SQL fills those columns with NULL.

By filtering specifically for rows where the page_likes side is NULL, you isolate only the pages with no likes.

Then Order the results by the page_id starting with the smallest. 

## Solution

```SQL
SELECT p.page_id
FROM pages p
LEFT JOIN page_likes pl 
  ON p.page_id = pl.page_id
WHERE pl.page_id IS NULL
ORDER BY p.page_id;
```