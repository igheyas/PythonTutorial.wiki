Source: https://www.w3schools.com/python/python_match.asp
<img width="1520" height="886" alt="image" src="https://github.com/user-attachments/assets/ff24d384-1fe4-4876-bdf5-d2a3611abb94" />
<img width="1392" height="948" alt="image" src="https://github.com/user-attachments/assets/dead3d56-2cfa-4b01-aacc-a3bb003ecf8d" />

```python

day = 4
match day:
  case 1:
    print("Monday")
  case 2:
    print("Tuesday")
  case 3:
    print("Wednesday")
  case 4:
    print("Thursday")
  case 5:
    print("Friday")
  case 6:
    print("Saturday")
  case 7:
    print("Sunday")

```
<img width="730" height="676" alt="image" src="https://github.com/user-attachments/assets/7fef3f95-300e-429f-aae5-725010d9dad5" />

# Default Value
<img width="1952" height="398" alt="image" src="https://github.com/user-attachments/assets/baea13f2-889b-4756-baa3-990c4ba56379" />

```python
day = 4
match day:
  case 6:
    print("Today is Saturday")
  case 7:
    print("Today is Sunday")
  case _:
    print("Looking forward to the Weekend")
```
<img width="808" height="438" alt="image" src="https://github.com/user-attachments/assets/8036f071-931f-4df2-9418-83cf4a2f79d6" />
<img width="1806" height="192" alt="image" src="https://github.com/user-attachments/assets/d008782d-2b4b-4d9a-8dbc-561478f6a630" />

# Combine Values
<img width="1824" height="332" alt="image" src="https://github.com/user-attachments/assets/9f4fbf96-cb5c-4c2e-81ff-05c7fe4140cb" />

```python
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5:
    print("Today is a weekday")
  case 6 | 7:
    print("I love weekends!")
```
<img width="628" height="340" alt="image" src="https://github.com/user-attachments/assets/c94d7d14-5ddb-4b28-b1b4-fbd23bdd54ba" />

# If Statements as Guards
<img width="1536" height="378" alt="image" src="https://github.com/user-attachments/assets/b56f1290-284b-4b22-9b4d-b9af5eab2581" />

```python
month = 5
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5 if month == 4:
    print("A weekday in April")
  case 1 | 2 | 3 | 4 | 5 if month == 5:
    print("A weekday in May")
  case _:
    print("No match")

```
<img width="928" height="434" alt="image" src="https://github.com/user-attachments/assets/6fb4d8e4-ff61-4bc5-8a7c-c29d9efb4f5f" />
