# FoodHub: Exploratory Data Analysis of a Food Delivery Platform

Project for the *Foundations of Data Science* module of the MIT Professional Education *Applied AI & Data Science Program* (delivered with Great Learning), 2026.

An exploratory analysis of 1,898 food delivery orders in New York, to help a food aggregator understand restaurant demand and improve the customer experience.

## Problem

FoodHub connects customers with restaurants through a single app and charges restaurants a commission on each order. The company wants to know which restaurants and cuisines drive demand, how long customers wait, how they rate their orders and where the business could improve.

## Data

`foodhub_order.csv` has 1,898 orders and 9 columns: order and customer IDs, restaurant name, cuisine type, cost of the order, day of the week (weekday or weekend), customer rating, food preparation time and delivery time.

The dataset was provided by the course, so **it is not included in this repository**.

## Method

- Data quality checks: data types, missing values and duplicates. Unrated orders are stored as the text "Not given" and are hidden from a plain null check.
- Univariate analysis of every variable, with histograms, box plots and count plots.
- Multivariate analysis: a correlation matrix, pair plots and box plots of cost and time by cuisine and by day of the week.
- Business questions on demand, revenue, delivery time and a promotional offer.

## Key results

- **Ratings:** 736 of the 1,898 orders (39%) have no rating, so every rating-based conclusion rests on a partial sample.
- **Demand is concentrated:** the top five restaurants receive 634 orders, about one third of the total. American is the most popular cuisine, on weekends too.
- **Order value:** 29.24% of orders cost more than US$20.
- **Revenue:** with a 25% commission on orders over US$20 and 15% on orders over US$5, net revenue is **US$6,166.30**.
- **Waiting time:** the mean delivery time is 24.16 minutes, and 10.54% of orders take more than 60 minutes from order to delivery.
- **Weekday delivery penalty:** deliveries take 28.34 minutes on weekdays and 22.47 minutes on weekends, about 26% longer on weekdays, although weekends carry far more orders.
- **Promotional offer:** four restaurants have more than 50 ratings and an average rating above 4: The Meatball Shop, Blue Ribbon Fried Chicken, Shake Shack and Blue Ribbon Sushi.

## Recommendations

1. Investigate weekday courier staffing and routes first, since the delay is in the delivery leg, not in the kitchen.
2. Work with the highest-volume restaurants on preparation time, which is the larger part of the customer's wait.
3. Make rating collection a priority and redesign the rating scale, which barely separates restaurants today.
4. Use average order value as a revenue lever, since an order above US$20 moves from a 15% to a 25% commission.

## How to run

1. Open `FoodHub_Data_Analysis.ipynb` in Google Colab or Jupyter.
2. Place `foodhub_order.csv` where the notebook can read it and update the path in the data-loading cell.
3. Run the cells from top to bottom.

Main libraries: pandas, NumPy, Matplotlib and seaborn (see `requirements.txt`).

## Repository contents

| File | Description |
|---|---|
| `FoodHub_Data_Analysis.ipynb` | Full analysis with outputs, conclusions and recommendations |
| `requirements.txt` | Python libraries used |

## Author

Eric Haas
