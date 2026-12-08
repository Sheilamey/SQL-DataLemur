## Laptop vs Mobile Viewership

Link: [DataLemur]https://datalemur.com/questions/laptop-mobile-viewership)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition

Calculate the total viewership for laptops and mobile devices where mobile is defined as the sum of tablet and phone vieweip. Alias laptops as laptop_views and mobile devices as mobile_viewss.

CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END: Checks every row in the viewership table. If the device is a laptop, it outputs 1; otherwise, it outputs 0. Wrapping this in SUM() counts all the laptop rows (2 in the example).

CASE WHEN device_type IN ('tablet', 'phone') THEN 1 ELSE 0 END: Does the exact same thing, grouping both 'tablet' and 'phone' together as mobile views.


## Solution

```SQL
SELECT 
  SUM(device_type = 'laptop') AS laptop_views,
  SUM(device_type IN ('tablet', 'phone')) AS mobile_views
FROM viewership;
```