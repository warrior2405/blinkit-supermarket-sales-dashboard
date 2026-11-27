# Blinkit Supermarket Sales Dashboard

**Student:** Mokshil Shah  |  **Tool used:** Power BI

## 1. Project overview
A dashboard for supermarket management to see sales by product category and outlet, compare outlet types, test whether visibility drives sales, and understand how sales values are distributed.

## 2. Dataset
8,523 rows x 12 columns (Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating). Four objectives: overall sales, category and outlet comparison, outlet performance and visibility vs sales, statistical analysis.

## 3. Data preparation
- Checks done: Item Weight has 1,463 missing values - TODO explain how you handled them. Item Fat Content has inconsistent labels (Low Fat, low fat, LF, Regular, reg) - standardised to Low Fat / Regular.
- Fields I created: TODO.

## 4. KPI definitions
- Total Sales = SUM(Sales)
- Average Sales per record = AVERAGE(Sales)
- Average Visibility = AVERAGE(Item Visibility)
- Median / Min / Max / Std Dev of Sales = MEDIAN / MIN / MAX / STDEV.P of Sales

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
(Full-dataset figures; check and rewrite in your own words.)
1. Total sales are about 12.02 lakh; average sales per record is about 141 (median 143, range 31 to 267, std dev about 62).
2. The top four categories give about 50.6% of sales; Fruits and Vegetables is highest (about 1.78 lakh) and Seafood lowest (about 9,078).
3. Supermarket Type1 gives about 7.88 lakh, about 65% of all sales.
4. Visibility and sales are essentially uncorrelated (r about -0.001), so higher visibility does not mean higher sales here.

## 7. Recommendations
1. TODO - supported by finding 3 (outlet types).
2. TODO - supported by finding 4 (visibility).

## 8. How to use the dashboard
TODO - list slicers and what they filter.

## 9. Limitations
TODO - e.g. no date field so no trend analysis.
