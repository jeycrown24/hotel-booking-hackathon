# Early Booking vs. Last Minute

A Developers Institute data analysis hackathon project investigating hotel booking timing, nightly rates and cancellations.

## Research question

Do early bookings have lower nightly rates than last-minute bookings when we compare similar stays?

## Data sources

- [Hotel Booking Demand dataset](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11): 119,390 original booking records from two Portuguese hotels, July 2015–August 2017.
- [Country and region reference data](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes), retrieved through the GitHub API, with a direct JSON fallback.

The notebook includes the code to fetch both datasets.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Requests and Jupyter Notebook. Developed in VS Code with Python 3.11.

## Analysis

- Examined missing values, repeated records, data types and outliers.
- Applied hotel-specific upper IQR filters to ADR and booking lead time.
- Enriched bookings with country names and regions.
- Compared rates across booking windows and arrival months.
- Compared similar stays within the same hotel and month.
- Explored cancellation rates and guest origin patterns.

## Main findings

- Overall price comparisons can hide seasonal and booking-composition differences.
- For comparable stays, early-booking median ADR was lower in 15 of 16 eligible months at City Hotel and all five eligible months at Resort Hotel.
- Cancellation rates increased across booking windows: from 12.09% to 63.18% at City Hotel, and from 6.49% to 40.87% at Resort Hotel.
- Guest origin patterns differed between hotels.

Hotels should evaluate pricing by arrival period and booking characteristics, while accounting for cancellation risk in occupancy forecasts.

## Limitations

These historical observations cover only two hotels and do not establish causation or predict current prices. Filtering restricted the sample, potentially repeated records were retained, and some comparison groups were small. Sales channels and booking conditions were not controlled.

## How to run

1. Clone this repository:
   `git clone https://github.com/jeycrown24/hotel-booking-hackathon.git`
2. Open the project folder in VS Code.
3. Select a Python environment and install dependencies in it:
   `python -m pip install -r requirements.txt`
4. Open `hotel_analysis.ipynb` using the Python and Jupyter extensions.
5. Select the same Python environment as the notebook kernel.
6. Choose Restart Kernel and Run All.

An internet connection is required to download the source data.

## Author

Vladislav Drapeza