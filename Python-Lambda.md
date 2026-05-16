Source: https://www.w3schools.com/python/python_lambda.asp
<img width="1282" height="1136" alt="image" src="https://github.com/user-attachments/assets/e6753309-c8d9-4302-a0bd-c05123ba07f6" />


# Lambda learning
<img width="1648" height="632" alt="image" src="https://github.com/user-attachments/assets/f82ee5e7-bf15-4c11-94ff-410cbdcde1a5" />

```python
# Regular function:
def add(x, y):
    return x + y

# Same thing as lambda:
add = lambda x, y: x + y
```
<img width="1086" height="848" alt="image" src="https://github.com/user-attachments/assets/e12ce355-c5f7-48bc-98e9-86183f18b1d8" />
<img width="516" height="114" alt="image" src="https://github.com/user-attachments/assets/3313b43e-b244-4ef6-9947-b3242f1cf5fa" />

```python
# Add two numbers
add = lambda x, y: x + y
add(3, 4)  → 7

# Square a number
square = lambda x: x ** 2
square(5)  → 25

# Check if even
is_even = lambda x: x % 2 == 0
is_even(4)  → True
is_even(5)  → False

# No arguments
greet = lambda: "Hello!"
greet()  → "Hello!"
```
<img width="446" height="122" alt="image" src="https://github.com/user-attachments/assets/0a990821-7a4e-4a82-a448-f23267cabe67" />
<img width="632" height="132" alt="image" src="https://github.com/user-attachments/assets/952fbb8b-da01-4ca4-a43a-0a3d9009af8e" />

```python
double = lambda x: x * 2
double(10)  → 20
```
<img width="736" height="134" alt="image" src="https://github.com/user-attachments/assets/8979cd31-1b2f-45f1-b23b-c80c7674b95c" />

```python
# if/else in lambda — ternary style
result = lambda x: "even" if x % 2 == 0 else "odd"
result(4)  → "even"
result(7)  → "odd"
```
<img width="1114" height="154" alt="image" src="https://github.com/user-attachments/assets/6cd00895-ce78-402a-a95d-000b58a7d42e" />

```python
cars = [
    {"car": "Ford",  "year": 2005},
    {"car": "BMW",   "year": 2019},
    {"car": "VW",    "year": 2011}
]

# Sort by year using lambda
sorted(cars, key=lambda x: x["year"])
→ Ford(2005), VW(2011), BMW(2019)
```
<img width="954" height="340" alt="image" src="https://github.com/user-attachments/assets/50e3de41-956a-408a-a3d9-35b20f471da9" />
