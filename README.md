# Lab: Generative AI for Data Science

In this lab I use AI prompts to generate code for 3 real-world data scenarios. For each scenario, the notebook shows:

- **Your Prompt:** the prompt I gave to the AI
- **Generated Code:** the first code from the AI
- **Follow-up Prompts:** the prompts I used to fix and improve the code
- **Final Solution:** the working code after the changes

No real dataset was given, so each notebook creates fake sample data with the same columns. Some bad values are added on purpose to test the error handling.

## Scenarios

### 1. Retail Inventory Analysis ([scenario_1.ipynb](scenario_1.ipynb))
A retail store manager wants to understand stock movement to order better. The code:
- calculates the inventory turnover (for 30 days and for one year)
- finds slow-moving items (lowest 25% turnover, or old restock with low sales)
- predicts stockouts (stock ends before the supplier lead time + 3 safety days)
- makes 4 charts for the manager

### 2. Website Analytics Debug ([scenario_2.ipynb](scenario_2.ipynb))
The engagement code gives impossible results (bounce rate over 100%, negative session times). The code:
- runs the old function to show the bugs, then explains each bug
- adds a `validate_logs()` function to clean the data
- calculates the session time from `start_time` and `end_time`
- makes 3 summary charts (bounce rate, session duration, pages per session)

### 3. Customer Segmentation Query ([scenario_3.ipynb](scenario_3.ipynb))
The product team wants to segment customers for a new feature. The code creates a small SQLite database in memory and uses one SQL query with CTEs to find:
- active users (login in the last 30 days)
- high-value customers (top 20% by spending, with `NTILE(5)`)
- the preference trends of these customers (communication, theme, notifications)

## How to run

The notebooks need Python 3.12 with pandas, numpy and matplotlib. SQLite comes with Python.

Open a notebook in VS Code or Jupyter, choose the `akademibootcamp` kernel (the project `.venv`), and run all the cells from top to bottom.
