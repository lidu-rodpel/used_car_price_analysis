# What Drives the Price of a Car?

## Overview

This Berkeley Practical Application II project uses the CRISP DM framework to identify the characteristics associated with used vehicle listing prices and provide actionable pricing and inventory recommendations for dealerships.

[View the complete Jupyter notebook, including charts, code and findings](used_car_price_analysis.ipynb).

## Data and methodology

The course dataset contains 426,880 listings and 18 variables. After filtering prices ($1,000 to $100,000), model years (1990 to 2022), mileage (0 to 300,000 miles), and retaining one listing per available VIN, 232,251 observations remained. The final dataset contains 12 predictors and the price target.

The analysis uses an 80/20 training and testing split, preprocessing pipelines, five fold cross validation, and GridSearchCV for Ridge and Lasso. Mean absolute error (MAE) is the primary selection metric because it expresses prediction errors in dollars.

## Model comparison

| Model | CV MAE (USD) | CV RMSE (USD) | CV R² |
|---|---:|---:|---:|
| Dummy Regressor | 9,516.38 | 13,849.63 | -0.09 |
| Linear Regression | 5,264.18 | 7,708.40 | 0.66 |
| Ridge Regression | 5,264.74 | 7,708.63 | 0.66 |
| Lasso Regression | 5,263.03 | 7,714.25 | 0.66 |

Both regularized models selected alpha = 1. Lasso was selected based on the lowest validation MAE, although the differences among the three regression models were small. Its validation MAE was 44.7% lower than the baseline.

On the reserved test set of 46,451 listings, Lasso achieved MAE of $5,243.71, RMSE of $7,721.09 and R² of 0.66. Approximately 62.09% of predictions were within $5,000 of the observed listing price.

## Key findings

| Predictor | Increase in MAE when permuted (USD) |
|---|---:|
| Vehicle age | 3,106.08 |
| Mileage | 1,749.79 |
| Fuel | 885.66 |
| Manufacturer | 607.28 |
| Drivetrain | 513.10 |
| Vehicle type | 395.18 |

Holding other modeled characteristics constant, each additional year of vehicle age is associated with a $940.04 lower estimated price, and each additional 10,000 miles with a $662.94 lower estimated price. Paint color contributed little predictive information in this model.

## Recommendations for dealerships

1. Prioritize age and mileage when comparing similar vehicles and setting initial prices.
2. Develop segment specific pricing guidelines that account for fuel, manufacturer, drivetrain and vehicle type.
3. Require additional appraisal for luxury and specialty vehicles.
4. Improve collection of vehicle condition, model and VIN information.
5. Use model estimates alongside inspections, acquisition costs, current market comparisons and professional judgment.

## Limitations and next steps

The model predicts advertised prices, not completed sales or profit. It generates negative predictions for 5.5% of test listings and tends to underestimate expensive vehicles. Missing information, omitted model details and potentially repeated vehicles without VINs limit interpretation. Associations are not causal. Future work should evaluate nonlinear models, target transformations, newer data and actual transaction and inventory turnover information.

## Reproduce the analysis

1. Obtain the original `practical_application_II_starter.zip` supplied with the Berkeley assignment. The dataset is not redistributed here.
2. Place the ZIP next to the notebook, or extract `data/vehicles.csv` into the project directory. In Google Colab, upload the ZIP or CSV to the session files.
3. Use Python 3 with Jupyter, pandas, numpy, matplotlib, seaborn and scikit-learn (version 1.2 or newer recommended).
4. Open the notebook and run all cells in order. Grid searches may take several minutes. The notebook uses fixed random seeds; library versions can affect exact numerical results.

The notebook includes the saved results from the original analysis.
