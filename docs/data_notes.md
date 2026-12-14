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