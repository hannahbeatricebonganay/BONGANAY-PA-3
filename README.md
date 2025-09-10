# BONGANAY-PA-3
Programming Assignment #3

##The Files in the repository:
### 1.) PROBLEM 1: Bonganay_Pandas-P1.ipynb
### 2.) PROBLEM 2: Bonganay_Pandas-P2.ipynb

# 1.) PROBLEM 1
## a. Load the corresponding .csv file into a data frame named cars using pandas
### a.1 Load your csv file: http://bit.ly/Cars_file and save to the default user folder that is being used for Python. Label it as 'cars.csv'

### a.2 Import the pandas library as pd
```python
import pandas as pd
```
### a.3 Create a 1-dimensional array and label it, the add 's' to print the output
```python
s = pd.Series([3, -5, 7, 4], index=['a','b','c','d'])
s
```

### a.4 Loads the csv file into a dataframe
``` python
cars = pd.read_csv('cars.csv')
cars
```

## b. Display the first five and last five rows of the resulting cars.
### b.1 Display the first five rows by adding .head()
```python
cars.head()
```
### b.2 Display the last five rows by adding .tail()
```python
cars.tail()
```

## c. Save as Surname_Pandas-P1.py

# 2.) PROBLEM 2
## Using the dataframe cars in problem 1, extract the following information using subsetting, slicing, and indexing operations.

## a. Display the first five rows with odd-numbered columns (columns 1, 3, 5, 7...) of cars
### [[Identify the first 5 odd numbered columns starting from 0], 0 : number of columns]
```python
cars.iloc[[1, 3, 5, 7], 0:13]
```
## b. Display the row that contains the ‘Model’ of ‘Mazda RX4’.
### use .iloc [[row with the the ‘Model’ of ‘Mazda RX4’],:]
```python
cars.iloc[[0],:]
```
## c. How many cylinders (‘cyl’) does the car model ‘Camaro Z28’ have?
### cars.iloc [[row number 23 which contains Camaro Z28],0:4:'cyl' in column 2]
```python
cars.iloc[[23],0:4:2]
```
## d. Determine how many cylinders (‘cyl’) and what gear type (‘gear’) the car models ‘Mazda RX4 Wag’, ‘Ford Pantera L’, and ‘Honda Civic’ have.
### once again, use .iloc alongside cars to locate in the array, .iloc [[Displays 1, 18, 28, respectively], [0, identifies column 2, identifies column 10]]
```python
cars.iloc[[1, 18, 28], [0, 2, 10]]
```
## e. Save as Surname_Pandas-P1.py
