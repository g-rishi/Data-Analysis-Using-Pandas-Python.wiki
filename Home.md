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

***

2. how pandas integrates with matplotlib
3. when pandas is better/worse than excel
4. how pandas integrates with excel (you can do a ton of formatting programmatically before saving to excel, see here: https://pandas.pydata.org/pandas-docs/stable/user_guide/style.html)
5. some sort of cool example with graphics