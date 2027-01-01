# Food Delivery Data Analysis

**Innomatics__Hackathon**

## Objective
Combine order, user and restaurant data from three different formats into one dataset, then analyse revenue and ordering patterns.

## Datasets

| File | Format | Rows | Main columns |
|---|---|---|---|
| `orders.csv` | CSV | 10,000 | order_id, user_id, restaurant_id, order_date, total_amount, restaurant_name |
| `users.json` | JSON | 3,000 | user_id, name, city, membership |
| `restaurants.sql` | SQL script | 500 | restaurant_id, restaurant_name, cuisine, rating |

**Tools:** Python, pandas, SQLite, Google Colab

## How to Run
1. Open the notebook in Google Colab.
2. Upload the three data files to `/content/`.
3. Run all cells from top to bottom.

If the files are already in `/content/`, skip the first cell (the `!mv` commands).

## Steps

### 1. Set up the files
`!mv` moves the three files into `/content/`, and `!ls /content` confirms they are there.

### 2. Load the CSV
`pd.read_csv()` reads the orders into a DataFrame. `head()` shows the first 5 rows.

### 3. Load the JSON
`pd.read_json()` reads the user details.

### 4. Load the SQL file
A `.sql` file is a script, not a table, so pandas cannot read it directly.
- `sqlite3.connect()` creates a local database, `restaurants.db`.
- `executescript()` runs the SQL to create and fill the table.
- `pd.read_sql_query()` loads the table into a DataFrame.

### 5. Merge the data
Orders are joined to users on `user_id`, then to restaurants on `restaurant_id`. A **left join** keeps every order.

Both orders and restaurants have a `restaurant_name` column, so pandas renames them:
- `restaurant_name_x`: name from `orders.csv`
- `restaurant_name_y`: name from `restaurants.sql`

## Analysis-and-Results

### 6. Gold member revenue by city
Keep Gold orders, group by city and sum the order amounts.

| City | Revenue |
|---|---|
| Chennai | 1,080,909.79 |
| Pune | 1,003,012.32 |
| Bangalore | 994,702.59 |
| Hyderabad | 896,740.19 |

**Insight:** Chennai brings in the most Gold member revenue.

### 7. Average order value by cuisine
| Cuisine | Average order value |
|---|---|
| Mexican | 808.02 |
| Italian | 799.45 |
| Indian | 798.47 |
| Chinese | 798.39 |

**Insight:** Mexican is highest, but all four are very close.

### 8. Users who spent more than 1000
Total each user's spending, then count the users above 1000.

**Result:** 2,544 users.

### 9. Revenue by rating range
A function named `bucket` places each rating into a range, and revenue is summed per range.

| Rating range | Revenue |
|---|---|
| 4.6-5.0 | 2,197,030.75 |
| 3.0-3.5 | 2,136,772.70 |
| 4.1-4.5 | 1,960,326.26 |
| 3.6-4.0 | 1,717,494.41 |

**Insight:** The top-rated range earns the most, but the lowest range is a close second, so higher ratings do not steadily mean higher revenue. The ranges are also not exactly equal in width.

### 10. Gold member average order value by city
| City | Average order value |
|---|---|
| Chennai | 808.46 |
| Hyderabad | 806.42 |
| Bangalore | 793.22 |
| Pune | 781.16 |

### 11. Revenue by cuisine
| Cuisine | Revenue |
|---|---|
| Mexican | 2,085,503.09 |
| Italian | 2,024,203.80 |
| Indian | 1,971,412.58 |
| Chinese | 1,930,504.65 |

The same cell also counts unique restaurants per cuisine, but a notebook only displays the last expression. Use `print()` to show both.

### 12. Share of orders from Gold members
Gold orders divided by all orders.

**Result:** about 50%.

### 13. Restaurants with fewer than 20 orders
For each restaurant, calculate the average order value and order count, keep those under 20 orders and sort by average.

**Result:** 241 restaurants. `Restaurant_294` has the highest average (1,040.22 from 13 orders).

This groups by `restaurant_name_y`, the name from the SQL file.

### 14. Revenue by membership and cuisine
| Membership | Cuisine | Revenue |
|---|---|---|
| Regular | Mexican | 1,072,943.30 |
| Regular | Italian | 1,018,424.75 |
| Gold | Mexican | 1,012,559.79 |
| Gold | Italian | 1,005,779.05 |
| Regular | Indian | 992,100.27 |
| Gold | Indian | 979,312.31 |
| Gold | Chinese | 977,713.74 |
| Regular | Chinese | 952,790.91 |

### 15. Revenue by quarter
`order_date` is converted to a date type, and the quarter is extracted.

| Quarter | Revenue |
|---|---|
| Q3 | 2,037,385.10 |
| Q4 | 2,018,263.66 |
| Q1 | 2,010,626.64 |
| Q2 | 1,945,348.72 |

**Insight:** Q3 is the strongest quarter.

## Key Findings
- Total revenue is 8,011,624.12.
- Mexican cuisine leads in both total revenue and average order value.
- Chennai leads in Gold member revenue and average order value.
- Gold and Regular members each place about half of the orders.

## Possible Improvements
- Specify the date format to remove the warning: `pd.to_datetime(merged['order_date'], format='%d-%m-%Y')`
- Check the years in the data. There are 366 unique dates, so it may cover more than one year, and quarters would then combine years.
- Save the merged dataset: `merged.to_csv('final_food_delivery_dataset.csv', index=False)`
- Add charts to make the comparisons easier to see.
