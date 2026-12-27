# FoodBot: Cafeteria Food Waste Analysis

FoodBot links what students buy at each cafeteria counter to what they throw away. I built it at Dulwich College Beijing to help the caterer, Sodexo, see where food was being wasted. Its charts ran daily on campus TVs for 600+ students and staff in 2024.

![Cumulative food waste by house](charts/house_line_cumulative.png)

## The problem

The school's smart bins weighed each person's leftovers, and Sodexo's tills recorded each person's purchases. The two systems used different ID numbers and file formats, so nobody could tell which counters and dishes produced the most waste. FoodBot joins them.

## How it works

```mermaid
flowchart LR
    A[Smart bin API<br/>ID swipe + weight] --> C[Match IDs<br/>across systems]
    B[Sodexo sales exports<br/>daily and monthly Excel] --> C
    C --> D[Merge by<br/>person and day]
    D --> E[Aggregate by counter,<br/>year, form, house, staff]
    E --> F[Desktop dashboard]
    E --> G[Full-screen<br/>TV charts]
```

- **Collect:** pulls bin records by date range from the bin API and reads Sodexo's sales workbooks.
- **Match IDs:** builds two-way lookups between school member numbers and Sodexo card numbers, and counts the records that don't match.
- **Normalize:** handles both daily files and monthly workbooks with one sheet per day, and converts their dates and card numbers to one format.
- **Merge:** builds one record per person per day, with counters visited and waste weights.
- **Analyze:** computes average and cumulative waste, purchases per counter, and average waste per counter. Each counter served one dish a day, so a counter and date also identify the menu item.

## Dashboard

The Tkinter app lets staff pick a date range, switch between daily and continuous timelines, and choose a view:

| Preset | Shows |
| --- | --- |
| Student | Waste by year group, house, and form class |
| Sodexo | Waste, purchases, and average waste by counter |
| All / Custom | Any combination of the charts above |
| TV | Full-screen charts for the campus displays |

| By house, daily average | By year group, daily average |
| --- | --- |
| ![House average](charts/house_line_average.png) | ![Year group average](charts/yeargroup_line_average.png) |

## Stack

Python, pandas, Matplotlib, Seaborn, Tkinter, Requests

## Code

| File | Purpose |
| --- | --- |
| `main.py` | Data collection, merging, analysis, and charts |
| `app.py` | Desktop dashboard |
| `convert_ids.py` | One-off script that converts IDs in a monthly sales workbook |

## Setup

```bash
pip install -r requirements.txt
export FOODBOT_USER=...          # dashboard login
export FOODBOT_PASS=...
export FOODBOT_BIN_API_URL=...   # bin API, school network only
python app.py
```

The app needs the school's bin API and Sodexo's sales files, so it won't run with live data elsewhere.

## Privacy

The source data identifies students, so this repository contains no data files. The charts show group totals and averages only.
