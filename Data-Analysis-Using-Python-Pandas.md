# Data Analysis Using Python/Pandas

## What is Data Analysis?
> Process of evaluating data using analytical and statistical tools to discover useful information and aid in business decision making

## Need for Data Analysis
[Google Trends on Data Analysis, Science and Python Pandas](https://trends.google.com/trends/explore?date=today%205-y&geo=US&q=Data%20Science,Data%20Analysis,Python%20Pandas)
Almost every company/industry need analysts to better understand how to build products, better serve customers, leverage new opportunities and improve current processes. 
The techniques and methodologies used stem from the fields of computer science and statistics. 

***
##  Python 
Python is an interpreted language which means it isn't compiled directly to machine code and importantly is commonly used in an interactive fashion, and is quite different from programming languages like Java or C, where you write your code, compile it, and run it. 
In Python, you can start the interactive interpreter and begin writing code, line by line, with the interpreter evaluating each statement as you write it. 

### Quick Overview of Python
```
# Python Function 
def multiply_numbers(x, y):
    return x * y

multiply_numbers(1, 2)
# Can you try to multiply three numbers?
```

```
# Data Structures in Python
# tuples - Immutable - Cannot change after construction.
x = (1, 'a', 2, 'b')
type(x)
x.append(3.3)
print(x)

# list - Mutable
x = [1, 'a', 2, 'b']
type(x)
x.append(3.3)
print(x)
```

```
# Append or concat to list
[1,2] + [3,4]

# Last element
x[-1]

# Strings/Arrays
firstname = 'Christopher Arthur Hansen Brooks'.split(' ')[0] # [0] selects the first element of the list
lastname = 'Christopher Arthur Hansen Brooks'.split(' ')[-1] # [-1] selects the last element of the list
print(firstname)
print(lastname)
```

``` 
# Reading CSV files
import csv

%precision 2

with open('mpg.csv') as csvfile:
    mpg = list(csv.DictReader(csvfile))
    
mpg[:3] # The first three dictionaries in our list.

# average city fuel economy across all cars. 
print(sum(float(d['cty']) for d in mpg) / len(mpg))

# average hwy fuel economy across all cars.
sum(float(d['hwy']) for d in mpg) / len(mpg) 

Let's  group the cars by number of cylinder, and finding the average cty mpg for each group.
```

Before we move to Pandas, Let's check out numpy
```
import numpy as np
mylist = [1, 2, 3]
x = np.array(mylist)
x

y = np.array([4, 5, 6])
y

print(x + y) # elementwise addition     [1 2 3] + [4 5 6] = [5  7  9]
print(x - y) # elementwise subtraction  [1 2 3] - [4 5 6] = [-3 -3 -3]

x.dot(y) # dot product
```
***
## Pandas
Pandas stands for “Python Data Analysis Library”. It is a high-performance, easy-to-use data structures and data analysis tools for the Python programming language.
Video on Pandas/Python from Pandas website - https://www.youtube.com/watch?v=_T8LGqJtuGc

2. how pandas integrates with matplotlib
3. when pandas is better/worse than excel
4. how pandas integrates with excel (you can do a ton of formatting programmatically before saving to excel, see here: https://pandas.pydata.org/pandas-docs/stable/user_guide/style.html)
5. some sort of cool example with graphics