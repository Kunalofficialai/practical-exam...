# practical-exam...
AIRLINE ROUTES DATA ANALYSIS PROJECT
====================================

Files:
1. AirlineRoutesData.csv - original dataset
2. Airline_Routes_Analysis_Project.ipynb - complete Jupyter Notebook project

How to use:
1. Extract the project ZIP file.
2. Keep the CSV and notebook in the same folder.
3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Select the Python 3 kernel.
5. Run all cells from top to bottom.

Libraries:
- pandas
- numpy
- matplotlib

If a library is missing, run this in a notebook cell:
%pip install pandas numpy matplotlib

The notebook includes data loading, data cleaning, KPIs, route analysis,
aircraft analysis, monthly trends, seat utilization, profitability,
business insights, charts, and CSV exports.

Note: This is a synthetic/sample practice dataset, not actual airline data.

\]






SKYROUTES AIRLINES - SQL ANALYSIS

Files: AirlineRoutesData.csv, SkyRoutes_SQL_Analysis.sql, SkyRoutes_Airline_Analysis.db, Results/*.csv

Run: Open the .db in DB Browser for SQLite, choose Execute SQL, open the .sql script and execute the queries. Results are also supplied as CSV files for Excel/Power BI.

Definitions: Profit = Revenue - OperationalCost. Occupancy = total SeatsSold / total SeatsAvailable * 100. Revenue per minute = route total Revenue / route total FlightDurationMins.

Important limitation: The sample dataset has city names only, no country/airport country field, and its listed routes are Indian city pairs. Therefore all recognized rows classify as Domestic; a genuine international comparison requires country metadata. The SQL includes an airport-country mapping CTE that can be extended.

This is synthetic practice data, not actual airline financial data.
