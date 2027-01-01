# Datheon Machine Learning and Data Science Internship

This is my work for the Datheon internship. The first project is a forecast of airline passengers.

## Airline passenger forecast

The data has the number of airline passengers for each month from 1949 to 1960. I used the years before 1960 to predict the 12 months of 1960. Then I compared two simple rules with a regression model to see which one was closest to the real numbers.

| Method | Average error in thousands of passengers | Error in percent |
|---|---|---|
| Same month last year plus growth | 13.4 | 3.0% |
| Regression | 14.9 | 3.2% |
| Same month last year | 47.8 | 10.0% |

The simple growth rule won for 1960, but only just. When I ran the same test on each year from 1953 to 1960, the regression had the lower average error, 17.3 against 20.2.

![Chart of the 1960 forecasts and the real numbers](airline/results.png)

## What is in the airline folder

1. [forecast.ipynb](airline/forecast.ipynb) has the code, the charts and the explanation.
2. [flights.csv](airline/flights.csv) is the data.
3. [passengers.png](airline/passengers.png) shows all passengers from 1949 to 1960.
4. [results.png](airline/results.png) shows the forecasts next to the real numbers.
5. [forecasts.csv](airline/forecasts.csv) has every forecast for each month.
6. [errors.csv](airline/errors.csv) has the average error of each method.

## How to run it

Install the packages and open the notebook with these commands.

```
pip install -r requirements.txt
cd airline
jupyter notebook forecast.ipynb
```

## Where the data comes from

The data is the [flights dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/flights.csv) from the seaborn project. I take the numbers to be in thousands, which is the usual unit for this dataset.
