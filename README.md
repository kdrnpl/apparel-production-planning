
# Apparel production planning

Status: in progress. Results will be added after each phase.

## Business question

A fictional clothing manufacturer makes shirts, trousers and jackets with seasonal demand. How much should it produce, store and cover with overtime each month to meet demand at the lowest cost?


## Main result

To be added from my own model runs.

## Method

1. Create 36 months of synthetic demand for three products
2. Forecast demand and measure the forecast error
3. Calculate safety stock and reorder points
4. Build a 12-month production plan with linear programming
5. Compare the plan with a simple plan that produces each month's forecast in the same month
6. Test the plan against 1,000 random demand scenarios

## How to run

Instructions will be added with the first notebook.

## Assumptions

- All data is synthetic. No data comes from a real employer.
- When normal hours are not enough, the model chooses between early production, overtime and a subcontractor.

## Tools

Python (pandas, matplotlib, PuLP), Google Colab and Excel Solver

