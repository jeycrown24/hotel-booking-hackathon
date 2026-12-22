# Early Booking vs. Last Minute

A Developers Institute hackathon project exploring the relationship
between hotel booking timing and nightly rates.

## Research question

Do early bookings have lower nightly rates than last-minute
bookings when we compare similar stays?

## Data sources

Main dataset: Hotel Booking Demand — bookings from
two Portuguese hotels, covering July 2015 to August 2017.

Dataset:
https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11

Original research:
https://www.sciencedirect.com/science/article/pii/S2352340918315191?via%3Dihub

An external API will provide country and region information
to enrich the analysis.

## Planned analysis

- Check missing values, repeated records, data types and outliers.
- Explore nightly rates by booking lead time and season.
- Compare similar stays by hotel, room category and guest composition.
- Examine cancellation rates across booking lead times.
- Create meaningful charts.
- Present findings, limitations and business recommendations.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Requests,
Jupyter Notebook and VS Code.

## How to run

1. Clone this repository:
   `git clone https://github.com/jeycrown24/hotel-booking-hackathon.git`
2. Enter the project folder: `cd hotel-booking-hackathon`
3. Install dependencies: `python -m pip install -r requirements.txt`
4. Open the folder in VS Code.
5. Select `.venv` as the Python interpreter and notebook kernel.

The analysis notebook will be added during development.

## Author

Vladislav Drapeza

## Status

Project setup. Findings and recommendations will be added
after completing the analysis.