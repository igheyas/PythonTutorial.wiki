Source: https://www.w3schools.com/python/python_lambda.asp
<img width="1282" height="1136" alt="image" src="https://github.com/user-attachments/assets/e6753309-c8d9-4302-a0bd-c05123ba07f6" />

```python
x = lambda a : a + 10
print(x(5))
```
<img width="596" height="174" alt="image" src="https://github.com/user-attachments/assets/0534d4aa-8897-4b65-bdbd-a6498291c5d1" />
<img width="1056" height="336" alt="image" src="https://github.com/user-attachments/assets/d26cdebb-d3b3-4afc-a5e5-056167cbfad9" />

```python
x = lambda a, b : a * b
print(x(5, 6))
```
<img width="658" height="168" alt="image" src="https://github.com/user-attachments/assets/3b0f67aa-bf38-4350-af6b-9e4d71004aff" />

<img width="908" height="198" alt="image" src="https://github.com/user-attachments/assets/c748e702-4460-46de-83f5-ba7b67d8b55f" />

```python
x = lambda a, b, c : a + b + c
print(x(5, 6, 2))
```
<img width="720" height="180" alt="image" src="https://github.com/user-attachments/assets/cc7631d6-cb9d-4858-8373-cfab0d475cea" />

# Why Use Lambda Function
<img width="1820" height="700" alt="image" src="https://github.com/user-attachments/assets/b7b87248-6850-4433-b85a-799ae2b97861" />

```python
def myfunc(n):
  return lambda a : a * n

mydoubler = myfunc(2)

print(mydoubler(11))
```
<img width="802" height="350" alt="image" src="https://github.com/user-attachments/assets/c62a1b62-52ac-4a4d-9271-4ffa7286dbfc" />
<img width="1846" height="614" alt="image" src="https://github.com/user-attachments/assets/2a36170e-61f2-4192-866e-0038b33dfdfe" />

```python
def myfunc(n):
    return lambda a: a * n
```
<img width="1334" height="264" alt="image" src="https://github.com/user-attachments/assets/a7d54483-a86a-47d0-8f32-10f7cc80c227" />

```python
myfunc(2)
# n = 2
# returns: lambda a: a * 2
# so mydoubler IS this lambda function!
```

<img width="1658" height="534" alt="image" src="https://github.com/user-attachments/assets/6e72e6c2-f3d7-44d8-b78a-4c7838825fca" />
<img width="1112" height="698" alt="image" src="https://github.com/user-attachments/assets/409fe401-7694-4845-afc4-fab2a7b02952" />
<img width="1660" height="818" alt="image" src="https://github.com/user-attachments/assets/6c69d035-9df8-4385-bba6-69968f4fe2ce" />
<img width="1640" height="1052" alt="image" src="https://github.com/user-attachments/assets/396f172c-3238-4e90-bf95-d7cf9d8ee001" />
<img width="1272" height="228" alt="image" src="https://github.com/user-attachments/assets/a674fd52-a5cc-4c5c-bf99-918f36a89288" />

# Lambda learning~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~##
<img width="1648" height="632" alt="image" src="https://github.com/user-attachments/assets/f82ee5e7-bf15-4c11-94ff-410cbdcde1a5" />

```python
# Regular function:
def add(x, y):
    return x + y

# Same thing as lambda:
add = lambda x, y: x + y
```
<img width="924" height="166" alt="image" src="https://github.com/user-attachments/assets/a6533b57-e21e-49c8-a459-6223812b2526" />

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
<img width="386" height="100" alt="image" src="https://github.com/user-attachments/assets/4d75dc3a-627f-43ea-879f-ea6ddb9e4f82" />

```python
nums = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, nums))
```
<img width="986" height="206" alt="image" src="https://github.com/user-attachments/assets/cfc0edae-4d07-4aba-aa8d-6d32ef4099ca" />
<img width="452" height="108" alt="image" src="https://github.com/user-attachments/assets/9a835f9b-33b6-4b70-8b84-3f8f347d06ed" />

```python
nums = [1, 2, 3, 4, 5, 6]
evens = list(filter(lambda x: x % 2 == 0, nums))
```
<img width="908" height="206" alt="image" src="https://github.com/user-attachments/assets/9f43031c-4c75-46c2-bd74-50ddb3b8d1a4" />
<img width="1604" height="776" alt="image" src="https://github.com/user-attachments/assets/387fd21b-08b1-45b8-9f56-3628aef18220" />

```python
# ❌ Cannot have multiple lines
lambda x: 
    y = x * 2      # SyntaxError!
    return y

# ❌ Cannot have statements
lambda x: if x > 0: x   # SyntaxError!

# ✅ Only ONE expression allowed
lambda x: x * 2 if x > 0 else 0   # ✅ ternary is one expression
```
<img width="1460" height="602" alt="image" src="https://github.com/user-attachments/assets/285c3104-9ee5-44e0-85f1-666fa58fe62e" />

```python
f = lambda x: x * 2
type(f)  → <class 'function'>
```
<img width="456" height="140" alt="image" src="https://github.com/user-attachments/assets/f7677424-6e4c-47b1-ad67-eaf8846f643d" />

```python
result = (lambda x, y: x if x > y else y)(10, 20)
print(result)  → ?
```
<img width="872" height="166" alt="image" src="https://github.com/user-attachments/assets/e810b350-25e0-42d7-908e-bce18bedd0d4" />
