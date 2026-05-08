# Global COVID-19 Analytics Pipeline using PySpark

End-to-end data analytics pipeline built with PySpark to analyze global COVID-19 trends.

Place all CSV files in the same folder as the notebook:
- full_grouped.csv
- covid_19_clean_complete.csv
- country_wise_latest.csv
- day_wise.csv
- usa_county_wise.csv
- worldometer_data.csv

## Requirements
- Python 3.9+
- PySpark
- pandas
- matplotlib

Install dependencies:
```bash
pip install pyspark pandas matplotlib
```

## Tasks Covered
| Task | Description |
|------|-------------|
| 1  | Load all datasets |
| 2  | Handle missing Province/State values |
| 3  | Standardize country names |
| 4  | Remove duplicate records |
| 5  | Top 10 countries by confirmed cases |
| 6  | Top 10 countries by death rate |
| 7  | WHO region-wise total cases |
| 8  | Daily global new cases trend |
| 9  | Daily death growth trend |
| 10 | Monthly case growth |
| 11 | Top 5 countries per WHO region |
| 12 | Country-wise daily case increase |
| 13 | Compare dataset sources |
| 14 | Population vs total cases |
| 15 | USA state-wise case distribution |
| 16 | Lat-Long case clusters |
| 17 | Recovery rate analysis |
| 18 | Active case burden analysis |
| 19 | Identify pandemic peaks |
| 20 | Severity category classification |
| 21 | Full analytics pipeline + dashboard |

## Output
All analytics tables are saved to the `output/` folder as CSV files after running Task 21.

## Note
On Windows, PySpark requires `winutils.exe` to write parquet files.
This project uses `pandas.to_csv()` instead to avoid this dependency.
