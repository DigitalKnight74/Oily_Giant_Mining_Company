# Oily_Giant_Mining_Company
TripleTen Project for Machine Learning in Business. Task is to find the best place for a new well for Oily Giant Mining Company.

Steps to choose the location:
- Collect the oil well parameters in the selected region: oil quality and volume of reserves
- Build a model for predicting the volume of reserves in teh new wells
- Pick the oil wells with the highest estimated values
- Pick the region with teh hightest total profit for the selected oil wells

The data on oil samples from three regions is located in the datasets:
- geo_data_0.csv
- geo_data_1.csv
- geo_data_2.csv

Each file has the following:
- id: unique oil well identifier
- f0, f1, f2: three features of points (their specific meaning is unimportant, but the features themselves are significant)
- product: volume of reserves in the oil well (thousand barrels)
Conditions:
- Only linear regression is suitable for model training
- When exploring the region, a study of 500 points is carried with picking the best 200 points for the profit calculation
- The budget for development of 200 oil wells in 100 USD million
- One barrel of raw materials brings 4.5 USD of revenue The revenue from one unit of product is 4,500 dollars (volume of reserves is in thousand barrels)
- After the risk evaluation, keep only the regions with the risk of losses lower than 2.5%. From the ones that fit the criteria, the region with the highest average profit should be selected.
