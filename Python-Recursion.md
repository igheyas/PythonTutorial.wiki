[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

Source: https://www.w3schools.com/python/python_recursion.asp
<img width="1996" height="1000" alt="image" src="https://github.com/user-attachments/assets/2deea7ff-5482-446c-8ab2-8c8bedc8cc36" />

```python
def countdown(n):
  if n <= 0:
    print("Done!")
  else:
    print(n)
    countdown(n - 1)

countdown(5)
```
<img width="816" height="540" alt="image" src="https://github.com/user-attachments/assets/107d4ec7-f447-4e9f-b6c3-45a65f92a4e9" />

#Base Case and Recursive Case
<img width="1404" height="652" alt="image" src="https://github.com/user-attachments/assets/b34c6883-fadd-4609-b8ba-f06f8ecc8902" />

```python
def factorial(n):
  # Base case
  if n == 0 or n == 1:
    return 1
  # Recursive case
  else:
    return n * factorial(n - 1)

print(factorial(5))
```
<img width="840" height="432" alt="image" src="https://github.com/user-attachments/assets/b54a4618-920a-40d3-aa53-5ef1ec890689" />
<img width="1548" height="212" alt="image" src="https://github.com/user-attachments/assets/8414ef1e-50a8-4635-940f-c12ddafa44e5" />

# Explanation~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<img width="1648" height="770" alt="image" src="https://github.com/user-attachments/assets/636e64e6-ba47-45c9-829c-80270c896c96" />
<img width="1328" height="602" alt="image" src="https://github.com/user-attachments/assets/c0cfe109-4931-4551-93aa-01ed2e1e2781" />

<img width="650" height="88" alt="image" src="https://github.com/user-attachments/assets/eb032e26-ccf5-4e7b-92fe-2767326c6fd8" />

```python
# Call 1:
def factorial(n):    # n = 5
    return 5 * factorial(4)   # passes 4 as argument

# Call 2 (completely new):
def factorial(n):    # n = 4  ← new n!
    return 4 * factorial(3)

# Call 3 (completely new):
def factorial(n):    # n = 3  ← new n!
    return 3 * factorial(2)
```
<img width="1406" height="734" alt="image" src="https://github.com/user-attachments/assets/544393d5-aea8-438c-bf60-08d39f89997b" />



# Fibonacci Sequence
<img width="1880" height="692" alt="image" src="https://github.com/user-attachments/assets/4c795b79-53f6-48c8-b71c-0595dce30d0c" />

```python
def fibonacci(n):
  if n <= 1:Editing Python Recursion
 
 
Python Recursion
Write
Preview
Edit mode: 
Markdown
Source: https://www.w3schools.com/python/python_recursion.asp
<img width="1996" height="1000" alt="image" src="https://github.com/user-attachments/assets/2deea7ff-5482-446c-8ab2-8c8bedc8cc36" />

```python
def countdown(n):
  if n <= 0:
    print("Done!")
  else:
    print(n)
    countdown(n - 1)

countdown(5)
```
<img width="816" height="540" alt="image" src="https://github.com/user-attachments/assets/107d4ec7-f447-4e9f-b6c3-45a65f92a4e9" />

#Base Case and Recursive Case
<img width="1404" height="652" alt="image" src="https://github.com/user-attachments/assets/b34c6883-fadd-4609-b8ba-f06f8ecc8902" />

```python
def factorial(n):
  # Base case
  if n == 0 or n == 1:
    return 1
  # Recursive case
  else:
    return n * factorial(n - 1)

print(factorial(5))
```
<img width="840" height="432" alt="image" src="https://github.com/user-attachments/assets/b54a4618-920a-40d3-aa53-5ef1ec890689" />
<img width="1548" height="212" alt="image" src="https://github.com/user-attachments/assets/8414ef1e-50a8-4635-940f-c12ddafa44e5" />

# Explanation~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<img width="1648" height="770" alt="image" src="https://github.com/user-attachments/assets/636e64e6-ba47-45c9-829c-80270c896c96" />
<img width="1328" height="602" alt="image" src="https://github.com/user-attachments/assets/c0cfe109-4931-4551-93aa-01ed2e1e2781" />

<img width="650" height="88" alt="image" src="https://github.com/user-attachments/assets/eb032e26-ccf5-4e7b-92fe-2767326c6fd8" />

```python
# Call 1:
def factorial(n):    # n = 5
    return 5 * factorial(4)   # passes 4 as argument

# Call 2 (completely new):
def factorial(n):    # n = 4  ← new n!
    return 4 * factorial(3)

# Call 3 (completely new):
def factorial(n):    # n = 3  ← new n!
    return 3 * factorial(2)
```
<img width="1406" height="734" alt="image" src="https://github.com/user-attachments/assets/544393d5-aea8-438c-bf60-08d39f89997b" />



# Fibonacci Sequence
<img width="1880" height="692" alt="image" src="https://github.com/user-attachments/assets/4c795b79-53f6-48c8-b71c-0595dce30d0c" />

```python
def fibonacci(n):
  if n <= 1:
    return n
  else:
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(7))
```

<img width="1006" height="350" alt="image" src="https://github.com/user-attachments/assets/19b4037a-9a1b-466c-8062-d686153ada77" />

Note: You can replace 'fibonacci' name with anything say (zz)



# Teacher: G
<img width="1678" height="738" alt="image" src="https://github.com/user-attachments/assets/32a1eaeb-0699-4553-a30c-06b051eea328" />
<img width="1596" height="894" alt="image" src="https://github.com/user-attachments/assets/373e80f3-b3ca-406f-8695-a0a66f5dd18c" />
<img width="1650" height="472" alt="image" src="https://github.com/user-attachments/assets/9506a558-27e3-41b5-8c4b-2f002fa879e2" />
<img width="1708" height="996" alt="image" src="https://github.com/user-attachments/assets/d988e6bd-2d86-4f6a-8b4a-89486f6cfe40" />
<img width="1672" height="642" alt="image" src="https://github.com/user-attachments/assets/6972d7ef-35ff-4bd5-98de-2577a6e2f3e2" />
<img width="1810" height="616" alt="image" src="https://github.com/user-attachments/assets/de0572cb-22e8-4209-abff-75a7132f830f" />
<img width="1552" height="736" alt="image" src="https://github.com/user-attachments/assets/0ad4cc4d-67fe-4727-97d6-b4c4fa52cb54" />
<img width="1628" height="744" alt="image" src="https://github.com/user-attachments/assets/90272901-2c2e-4230-97f6-d03ba63261a5" />

<img width="1504" height="480" alt="image" src="https://github.com/user-attachments/assets/281a9e1a-f237-4cb8-bd0e-6652274cc20a" />
<img width="1462" height="514" alt="image" src="https://github.com/user-attachments/assets/0d105ae2-1dd6-4c13-98c5-c11f6be8daac" />
<img width="1704" height="930" alt="image" src="https://github.com/user-attachments/assets/8131c242-d2d8-41aa-b3fb-34ecd6738cd0" />

# Teacher: Claude
<img width="1618" height="776" alt="image" src="https://github.com/user-attachments/assets/bf0a3431-8e4c-4b2f-8b01-d48107eefdd7" />
<img width="1418" height="740" alt="image" src="https://github.com/user-attachments/assets/887a318c-2523-45fc-acb0-1d7820916343" />
<img width="1384" height="1134" alt="image" src="https://github.com/user-attachments/assets/0a1fcae9-cbe7-4a73-9beb-64dad70ec1f1" />
<img width="1620" height="994" alt="image" src="https://github.com/user-attachments/assets/6ded9410-5190-48d2-9cb1-71baf1ebc02f" />
<img width="1270" height="236" alt="image" src="https://github.com/user-attachments/assets/ec7d254c-f181-4f9b-8c46-abb3e3c7185c" />

# Recursion with Lists
<img width="1320" height="410" alt="image" src="https://github.com/user-attachments/assets/0f26f8e7-b5c7-48a3-9836-9f79b8e5b6e5" />

```python
def sum_list(numbers):
  if len(numbers) == 0:
    return 0
  else:
    return numbers[0] + sum_list(numbers[1:])

my_list = [1, 2, 3, 4, 5]
print(sum_list(my_list))
```

<img width="1042" height="398" alt="image" src="https://github.com/user-attachments/assets/64646033-84ce-4e5d-98ae-2ddf9532df4c" />

<img width="686" height="182" alt="image" src="https://github.com/user-attachments/assets/ac064d56-65f7-44ea-aadd-3dd325349086" />

```python
def find_max(numbers):
  if len(numbers) == 1:
    return numbers[0]
  else:
    max_of_rest = find_max(numbers[1:])
    return numbers[0] if numbers[0] > max_of_rest else max_of_rest

my_list = [3, 7, 2, 9, 1]
print(find_max(my_list))
```
<img width="1218" height="656" alt="image" src="https://github.com/user-attachments/assets/a7447142-dadd-40fc-8022-93169eb89a70" />
<img width="1618" height="860" alt="image" src="https://github.com/user-attachments/assets/255df209-8add-4892-82a6-76b77ed6682a" />
<img width="1432" height="846" alt="image" src="https://github.com/user-attachments/assets/1cfd8d7f-798e-4263-a29a-472e822fc34d" />
<img width="1396" height="972" alt="image" src="https://github.com/user-attachments/assets/f9e20db3-2772-485f-a878-7da1227b919e" />
<img width="1552" height="956" alt="image" src="https://github.com/user-attachments/assets/2f528606-fb0c-46e0-b444-b2e30df6b059" />

# Recursion Depth Limit
<img width="1478" height="420" alt="image" src="https://github.com/user-attachments/assets/6e3c1075-cbac-414b-b597-cee22af924f1" />

```python
import sys
print(sys.getrecursionlimit())
```
<img width="608" height="178" alt="image" src="https://github.com/user-attachments/assets/332487e3-fb41-4da3-8c69-65f6ea6f49de" />
<img width="1406" height="226" alt="image" src="https://github.com/user-attachments/assets/1474c9c3-2bcc-46be-bb1b-f40c31625a18" />

```python
import sys
sys.setrecursionlimit(2000)
print(sys.getrecursionlimit())
```

<img width="672" height="206" alt="image" src="https://github.com/user-attachments/assets/df9c562a-60b6-4765-8224-475fcdf83565" />
