[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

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
=========================================================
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
================================================================
<img width="1542" height="254" alt="image" src="https://github.com/user-attachments/assets/9515c7d4-9d95-4f6c-a896-e6a80e008889" />

```python
def myfunc(n):
  return lambda a : a * n

mytripler = myfunc(3)

print(mytripler(11))
```

<img width="716" height="312" alt="image" src="https://github.com/user-attachments/assets/029fd389-e782-49a5-b933-d48f7a0009c3" />

<img width="1172" height="228" alt="image" src="https://github.com/user-attachments/assets/10d8ceb0-ab55-4833-9cdb-b21125900ff9" />

```python
def myfunc(n):
  return lambda a : a * n

mydoubler = myfunc(2)
mytripler = myfunc(3)

print(mydoubler(11))
print(mytripler(11))
```
<img width="642" height="392" alt="image" src="https://github.com/user-attachments/assets/001f0bcb-3974-4176-acbc-64b75c432f58" />

<img width="1350" height="126" alt="image" src="https://github.com/user-attachments/assets/6a51e2e9-f163-4cf4-8977-138ab0e2546f" />

# Lambda with Built-in Functions
<img width="1636" height="576" alt="image" src="https://github.com/user-attachments/assets/1fa59741-8857-4994-a1cf-81f866caa251" />

# What is map() function
<img width="1816" height="642" alt="image" src="https://github.com/user-attachments/assets/adeaa70d-c168-46dc-abd9-243b64832537" />
<img width="658" height="372" alt="image" src="https://github.com/user-attachments/assets/420e476f-54da-44a4-a0a7-e52941b299d9" />

```python
nums = [1, 2, 3, 4, 5]

result = map(lambda x: x * 2, nums)
print(list(result)) 
```
<img width="752" height="252" alt="image" src="https://github.com/user-attachments/assets/9a76aa52-bd4e-4a31-bf7c-5d471da7133a" />
<img width="1292" height="558" alt="image" src="https://github.com/user-attachments/assets/d2674714-0deb-4074-9e82-0c4ca2b4125e" />

```python
def double(x):
    return x * 2

nums = [1, 2, 3, 4, 5]
result = list(map(double, nums))
```
<img width="754" height="314" alt="image" src="https://github.com/user-attachments/assets/548af53a-a919-42b3-8851-9816a40ccc02" />
<img width="442" height="114" alt="image" src="https://github.com/user-attachments/assets/9b7b7f1a-ed03-4ef6-91a6-d74eaa354cec" />

```python
nums1 = [1, 2, 3]
nums2 = [10, 20, 30]

result = list(map(lambda x, y: x + y, nums1, nums2))
```
<img width="910" height="284" alt="image" src="https://github.com/user-attachments/assets/3821b10f-fd04-4b7c-a025-5e8140e48a04" />
# Common use cases:

```python
# Convert strings to integers
nums = ["1", "2", "3", "4"]
result = list(map(int, nums))
→ [1, 2, 3, 4]

# Convert to uppercase
words = ["hello", "world"]
result = list(map(str.upper, words))
→ ["HELLO", "WORLD"]

# Square all numbers
nums = [1, 2, 3, 4, 5]
result = list(map(lambda x: x**2, nums))
→ [1, 4, 9, 16, 25]

# Round all floats
nums = [1.5, 2.7, 3.1]
result = list(map(round, nums))
→ [2, 3, 3]
```

#map() vs for loop:

```python
# For loop way:
result = []
for x in nums:
    result.append(x * 2)

# map() way — cleaner!
result = list(map(lambda x: x * 2, nums))
```
<img width="870" height="432" alt="image" src="https://github.com/user-attachments/assets/f8ec7864-72e0-46b5-bdb4-6a99e6e057df" />
# Map Vs List Comprehension

```python
nums = [1, 2, 3, 4, 5]

# map()
list(map(lambda x: x * 2, nums))    → [2, 4, 6, 8, 10]

# list comprehension — often preferred
[x * 2 for x in nums]               → [2, 4, 6, 8, 10]
```
<img width="1302" height="482" alt="image" src="https://github.com/user-attachments/assets/cc8e21c7-5d62-46b2-a8c7-7867abe16ea2" />
<img width="1302" height="482" alt="image" src="https://github.com/user-attachments/assets/1ad6fb59-f760-4b40-960a-85c2841966e2" />

```python
nums = [1, 2, 3, 4, 5, 6]

map(lambda x: x*2, nums)      → [2, 4, 6, 8, 10, 12]  # all transformed
filter(lambda x: x%2==0, nums) → [2, 4, 6]              # only evens kept
reduce(lambda x,y: x+y, nums)  → 21                     # all added together
```
<img width="1300" height="516" alt="image" src="https://github.com/user-attachments/assets/a25c8f9c-9635-4f54-8282-01b361954c43" />

#Lambda with Built-in Functions
<img width="1362" height="594" alt="image" src="https://github.com/user-attachments/assets/4b5acb13-8dc7-4af8-a5bd-c28bed0d45a9" />

```python
numbers = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, numbers))
print(doubled)
```
<img width="812" height="198" alt="image" src="https://github.com/user-attachments/assets/7240834e-2a81-4430-adc4-c895f71d4bc8" />
<img width="1220" height="446" alt="image" src="https://github.com/user-attachments/assets/da18874b-aa3e-4245-b0d5-a6ac8ea2556f" />

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
odd_numbers = list(filter(lambda x: x % 2 != 0, numbers))
print(odd_numbers)
```
<img width="1000" height="218" alt="image" src="https://github.com/user-attachments/assets/352da18e-1fa3-4841-9c55-35ac5edf4af9" />
<img width="1154" height="428" alt="image" src="https://github.com/user-attachments/assets/d860e39a-a54c-4d4a-8091-c4ebd86904c8" />

```python
students = [("Emil", 25), ("Tobias", 22), ("Linus", 28)]
sorted_students = sorted(students, key=lambda x: x[1])
print(sorted_students)
```
<img width="934" height="214" alt="image" src="https://github.com/user-attachments/assets/712e8934-2302-4c35-b915-08ee461221df" />
<img width="592" height="222" alt="image" src="https://github.com/user-attachments/assets/353d6683-fcb5-4774-a7f6-6f4e8e197181" />

```python
words = ["apple", "pie", "banana", "cherry"]
sorted_words = sorted(words, key=lambda x: len(x))
print(sorted_words)
```
<img width="858" height="238" alt="image" src="https://github.com/user-attachments/assets/bbeaf9f8-04cd-4b15-9ea2-9c337198f6e2" />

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
