 # Wind turbine SCADA data notes

## Overview

The project uses CSV data containing wind-turbine SCADA measurements taken from kaggle ([Wind Turbine Scada Dataset](https://www.kaggle.com/datasets/berkerisen/wind-turbine-scada-dataset)).

## Common fields

`T1.csv` dataset, its fields are:

| Column | Non-Null Count | Dtype  |
| --- | ---: | --- |
| Date/Time | 50530 non-null | object |
| LV ActivePower (kW) | 50530 non-null | float64 |
| Wind Speed (m/s) | 50530 non-null | float64 |
| Theoretical_Power_Curve (KWh) | 50530 non-null | float64 |
| Wind Direction (°) | 50530 non-null | float64 |


The file has 50,530 rows and 5 columns.

# 1. Did the format parse? Any failures?
parse failures: 0

# 2. Range, distinct timestamps, duplicates
+-------------------+-------------------+-----+-----------+
|            min(ts)|            max(ts)| rows|distinct_ts|
+-------------------+-------------------+-----+-----------+
|2018-01-01 00:00:00|2018-12-31 23:50:00|50530|      50530|
+-------------------+-------------------+-----+-----------+

# 3. Nulls per column
+---------+-----------------+--------------+---------------------------+--------------+------------+------------+
|date_time|lv_activepower_kw|wind_speed_m_s|theoretical_power_curve_kwh|wind_direction|_ingested_at|_source_file|
+---------+-----------------+--------------+---------------------------+--------------+------------+------------+
|        0|                0|             0|                          0|             0|           0|           0|
+---------+-----------------+--------------+---------------------------+--------------+------------+------------+

# 4. Where are the gaps?
gap count: 32