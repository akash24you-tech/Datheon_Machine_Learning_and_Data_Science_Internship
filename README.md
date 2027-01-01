# Datheon Machine Learning and Data Science Internship

This is my work for the Datheon internship. It has two projects. The first is a forecast of airline passengers. The second predicts house values in California.

## Airline passenger forecast

The data has the number of airline passengers for each month from 1949 to 1960. I used the years before 1960 to predict the 12 months of 1960. Then I compared two simple rules with a regression model to see which one was closest to the real numbers.

| Method | Average error in thousands of passengers | Error in percent |
|---|---|---|
| Same month last year plus growth | 13.4 | 3.0% |
| Regression | 14.9 | 3.2% |
| Same month last year | 47.8 | 10.0% |

The simple growth rule won for 1960, but only just. When I ran the same test on each year from 1953 to 1960, the regression had the lower average error, 17.3 against 20.2.

![Chart of the 1960 forecasts and the real numbers](airline/results.png)

## California house values

The data has 20,640 small areas in California from the 1990 census. I used income, location, house age and the size of each area to predict the median house value. I filled the missing values, built new features and reduced the overlap between columns. Then I compared three regression models on 20% of the areas, which the models had not seen.

| Model | RMSE in dollars | MAE in dollars | R2 |
|---|---|---|---|
| Lasso | 67,203 | 48,294 | 0.655 |
| OLS | 67,278 | 48,315 | 0.655 |
| Ridge | 67,287 | 48,325 | 0.654 |
| OLS with the original columns | 70,059 | 50,670 | 0.625 |

Lasso came first, but the gap is too small to call a real win. The new features helped much more than the choice of model. Lasso also removed 6 of the 17 columns with no loss in accuracy. All three models are weak for the most expensive areas, because the data stops at 500,001 dollars.

![Charts of the predicted values and the errors](housing/results.png)

## What is in the airline folder

1. [forecast.ipynb](airline/forecast.ipynb) has the code, the charts and the explanation.
2. [flights.csv](airline/flights.csv) is the data.
3. [passengers.png](airline/passengers.png) shows all passengers from 1949 to 1960.
4. [results.png](airline/results.png) shows the forecasts next to the real numbers.
5. [forecasts.csv](airline/forecasts.csv) has every forecast for each month.
6. [errors.csv](airline/errors.csv) has the average error of each method.

## What is in the housing folder

1. [prediction.ipynb](housing/prediction.ipynb) has the code, the charts and the explanation.
2. [housing.csv](housing/housing.csv) is the data.
3. [correlation.png](housing/correlation.png) shows how the original columns are linked.
4. [results.png](housing/results.png) shows the predictions and the errors.
5. [scores.csv](housing/scores.csv) has the scores of each model.

## How to run it

Install the packages and open the first notebook with these commands. For the second one, use the housing folder and prediction.ipynb.

```
pip install -r requirements.txt
cd airline
jupyter notebook forecast.ipynb
```

## Where the data comes from

The airline data is the [flights dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/flights.csv) from the seaborn project. I take the numbers to be in thousands, which is the usual unit for this dataset.

The house data is the California Housing dataset from the 1990 census, in the version that includes the distance to the ocean.
