# 🚲 Bike Sharing Demand Analysis

An interactive data analytics project exploring bike rental
demand in 2011 and 2012. It combines exploratory data
analysis with a Streamlit dashboard.

**Tools:** Python · Pandas · NumPy · Matplotlib · Plotly · Streamlit

**Dataset:** [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

## Dashboard features

- Interactive filters by year, month and weather conditions.
- Summary KPIs and filtered data exploration.
- Daily and monthly rental demand trends.
- Year-over-year and weather condition comparisons.

## Key findings

- Average daily rentals were higher in 2012 than in 2011
  across all months.
- March experienced the highest year-over-year growth (+157.44%).
- Rental demand was approximately 20.8% higher on clear
  or partly cloudy days than on misty or cloudy days.
- Rental demand shows a seasonal pattern.

## Dashboard preview

![Dashboard overview](screenshots/dashboard-overview.png)

![Rental demand trend](screenshots/rental-demand-trend.png)

![Demand comparison](screenshots/demand-comparison.png)

## Project structure

```text
├── screenshots/
├── app.py
├── data_exploration.ipynb
├── day.csv
├── requirements.txt
└── README.md
```

## Getting started

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
streamlit run app.py
```
