# Oil Well Prediction

## Project Overview

This project analyzes oil well drilling regions to identify the most profitable investment area while keeping the risk of loss below 2.5%.

The notebook loads three regional datasets, builds linear regression models to predict oil reserve volume, and uses profit calculations plus bootstrap risk analysis to compare regions.

## Data

- `geo_data_0.csv`
- `geo_data_1.csv`
- `geo_data_2.csv`

These datasets are expected to be available from the `/datasets/` directory.

Each dataset contains oil well parameters and a target column named `product` representing the reserves volume.

## Modeling Approach

- Only linear regression is used for model training.
- Each regional dataset is split into training and validation sets with a 75/25 ratio.
- The model predicts reserve volume using features `f0`, `f1`, and `f2`.
- The predicted volumes are compared across regions using RMSE and average volume.

## Profit and Risk Evaluation

- Budget for development of 200 wells: 100 million USD.
- Revenue per barrel: 4,500 USD.
- Reserve volume is in thousand barrels.
- The notebook computes the expected profit for the top 200 predicted wells in each region.
- A bootstrap analysis with 1,000 samples is performed, sampling 500 wells each time and selecting the top 200 predicted wells to estimate profit distribution and loss probability.

## Results

- The notebook prints RMSE, average predicted volume, and profit estimates for each region.
- It calculates potential revenue and profit for the top 200 wells in each region.
- It compares loss probability and profitability across regions.
- The final decision is based on regions that meet the risk threshold (loss probability < 2.5%) and selects the region with the highest average profit among those.

## Conclusion

Based on the notebook analysis, Region 2 is identified as the safest and most profitable choice among the regions that meet the risk tolerance criteria.

## Notes

- The analysis is based on the available validation predictions and assumes that the cost and revenue estimates remain fixed.
- The notebook includes an enhanced Region 2 analysis of the top 200 wells, showing predicted vs actual volume, individual profit, and profit margin.
