[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

Source:https://www.w3schools.com/python/python_arguments.asp
<img width="1832" height="738" alt="image" src="https://github.com/user-attachments/assets/3c076d2e-9d00-4021-a6f5-8c6d9e353a36" />

```python
def my_function(fname):
  print(fname + " Refsnes")

my_function("Emil")
my_function("Tobias")
my_function("Linus")
```
<img width="760" height="376" alt="image" src="https://github.com/user-attachments/assets/e1800889-2f3a-4053-ac33-f7b38ad8f0e5" />

# Parameters Vs Arguments
<img width="1474" height="630" alt="image" src="https://github.com/user-attachments/assets/453596ab-0127-4d52-9638-2a0361338ab1" />

```python
def my_function(name): # name is a parameter
  print("Hello", name)

my_function("Emil") # "Emil" is an argument
```
<img width="996" height="258" alt="image" src="https://github.com/user-attachments/assets/f818ab67-bd74-4faa-a7c0-1896d0ca1fab" />

# Number of Arguments
<img width="1166" height="444" alt="image" src="https://github.com/user-attachments/assets/8373b699-3424-468d-9548-abd1ba947bae" />

```python
def my_function(fname, lname):
  print(fname + " " + lname)

my_function("Emil", "Refsnes")
```
<img width="774" height="232" alt="image" src="https://github.com/user-attachments/assets/9529a7c5-d693-43a7-befe-38b31925e9e1" />
<img width="1244" height="296" alt="image" src="https://github.com/user-attachments/assets/fd7a8375-aed1-4b7f-a721-2b4ff42623dc" />
<img width="1342" height="506" alt="image" src="https://github.com/user-attachments/assets/e848628b-1fe2-4659-a553-4ecd13bc7258" />

# Default Parameter Values
<img width="1508" height="330" alt="image" src="https://github.com/user-attachments/assets/896c1a73-5b0b-49c1-9697-9a49ff33019b" />

```python
def my_function(name = "friend"):
  print("Hello", name)

my_function("Emil")
my_function("Tobias")
my_function()
my_function("Linus")
```
<img width="892" height="436" alt="image" src="https://github.com/user-attachments/assets/f0febd7a-15d2-4761-b047-6122f1eae8d2" />
<img width="592" height="184" alt="image" src="https://github.com/user-attachments/assets/366601f7-e4e7-42ae-b55e-465b914d8393" />

```python
def my_function(country = "Norway"):
  print("I am from", country)

my_function("Sweden")
my_function("India")
my_function()
my_function("Brazil")
```
<img width="776" height="456" alt="image" src="https://github.com/user-attachments/assets/0f0433a7-9ce0-49ac-9e41-1e2b1753a7c1" />

# Keyword Arguments
<img width="1054" height="454" alt="image" src="https://github.com/user-attachments/assets/f47e32de-49b8-4abf-8b20-2ea5ad18a329" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(animal = "dog", name = "Buddy")
```
<img width="884" height="300" alt="image" src="https://github.com/user-attachments/assets/99ed84d6-622a-4d15-8d09-482382acf670" />
<img width="1170" height="272" alt="image" src="https://github.com/user-attachments/assets/e0bc17e2-c2b8-40fa-9b2e-9bfd1b258fcb" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(name = "Buddy", animal = "dog")
```
<img width="820" height="298" alt="image" src="https://github.com/user-attachments/assets/4d5ce4a3-fe5d-453a-9cc1-8e7baf799f7e" />
<img width="1460" height="256" alt="image" src="https://github.com/user-attachments/assets/f1d12ceb-2802-406e-ba0a-408700cbdf17" />

# Positional Arguments
<img width="1646" height="454" alt="image" src="https://github.com/user-attachments/assets/d2525734-a664-424c-ab08-b8aad30c4de9" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("dog", "Buddy")
```
<img width="992" height="306" alt="image" src="https://github.com/user-attachments/assets/494d6517-124b-4e58-b572-8e888072d5e4" />
<img width="976" height="364" alt="image" src="https://github.com/user-attachments/assets/d11724eb-33e7-4cb2-873c-66c632d7465a" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("Buddy", "dog")
```
<img width="872" height="322" alt="image" src="https://github.com/user-attachments/assets/59fd43ac-a89e-4934-ac9f-7ad9b14deab4" />

# Mixing Positional and Keyword Arguments
<img width="1538" height="454" alt="image" src="https://github.com/user-attachments/assets/f1c5e659-496e-435a-8c11-bd26f3af2ef7" />

```python
def my_function(animal, name, age):
  print("I have a", age, "year old", animal, "named", name)

my_function("dog", name = "Buddy", age = 5)
```
<img width="1214" height="256" alt="image" src="https://github.com/user-attachments/assets/9bd23b7f-b15c-4e08-b8b9-4ae0a6e46caf" />

# Passing Different Data Types
<img width="1476" height="542" alt="image" src="https://github.com/user-attachments/assets/38fb8cdd-37cd-428e-b4e8-c31355a313d6" />

```python
def my_function(fruits):
  for fruit in fruits:
    print(fruit)

my_fruits = ["apple", "banana", "cherry"]
my_function(my_fruits)
```
<img width="792" height="354" alt="image" src="https://github.com/user-attachments/assets/ad1dc87c-bf70-4452-a905-2a703bab039b" />
<img width="746" height="234" alt="image" src="https://github.com/user-attachments/assets/fe3ba817-f5e2-4817-aaae-0528e71fca11" />

```python
def my_function(person):
  print("Name:", person["name"])
  print("Age:", person["age"])

my_person = {"name": "Emil", "age": 25}
my_function(my_person)
```
<img width="980" height="336" alt="image" src="https://github.com/user-attachments/assets/2c89d9fe-bfa1-467d-bd1b-f3ad9e9e7e2a" />

# Return Values
<img width="1238" height="388" alt="image" src="https://github.com/user-attachments/assets/42b142e3-7572-4132-a577-d246c149577d" />

```python
def my_function(x, y):
  return x + y

result = my_function(5, 3)
print(result)
```
<img width="790" height="274" alt="image" src="https://github.com/user-attachments/assets/7aa36be2-c730-4010-9ff3-ed726e83ea83" />

# Returning Different Data Types
<img width="1260" height="458" alt="image" src="https://github.com/user-attachments/assets/1f973210-a39a-479d-91fa-6e24d811978a" />

```python
def my_function():
  return ["apple", "banana", "cherry"]

fruits = my_function()
print(fruits[0])
print(fruits[1])
print(fruits[2])
```
<img width="946" height="406" alt="image" src="https://github.com/user-attachments/assets/fd45d980-3ce1-4472-a04a-b988544ad0a2" />

<img width="632" height="242" alt="image" src="https://github.com/user-attachments/assets/e64aa40d-cb08-4545-93e5-9b5960f366c5" />

```python
def my_function():
  return (10, 20)

x, y = my_function()
print("x:", x)
print("y:", y)
```
<img width="470" height="378" alt="image" src="https://github.com/user-attachments/assets/8f0eb8b2-459e-455e-ae71-815ccad5a784" />

# Positional-Only Arguments
<img width="1274" height="490" alt="image" src="https://github.com/user-attachments/assets/ddb67ce4-2b39-4f50-8c3d-8b8894326ffb" />

```python
def my_function(name, /):
  print("Hello", name)

my_function("Emil")
```
<img width="676" height="250" alt="image" src="https://github.com/user-attachments/assets/c25e051a-f904-4b96-8cd3-b4e3fa35fe53" />
<img width="1814" height="256" alt="image" src="https://github.com/user-attachments/assets/780f6f3a-8f88-4633-85ab-177eb0f641ca" />

```python
def my_function(name):
  print("Hello", name)

my_function(name = "Emil")
```
<img width="742" height="250" alt="image" src="https://github.com/user-attachments/assets/ad27f806-33ab-44fd-9fe4-72400ae0c64b" />

<img width="1190" height="258" alt="image" src="https://github.com/user-attachments/assets/3af3c605-d80f-4008-963e-8e63fe0f6a36" />

```python
def my_function(name, /):
  print("Hello", name)

my_function(name = "Emil")
```
<img width="2474" height="320" alt="image" src="https://github.com/user-attachments/assets/3428d0d8-2485-455e-bac2-37bdb932ddb5" />

<img width="1994" height="1010" alt="image" src="https://github.com/user-attachments/assets/58f77759-e604-4cee-9944-17fcef67feee" />
<img width="1668" height="632" alt="image" src="https://github.com/user-attachments/assets/f42743fd-d33d-4b12-8c5d-5a64b20187a1" />
<img width="1802" height="780" alt="image" src="https://github.com/user-attachments/assets/ba806fee-d1f1-4e2e-946d-9de1a4055df8" />
<img width="1570" height="604" alt="image" src="https://github.com/user-attachments/assets/c45d44d5-1969-4aed-bf03-e89247efdced" />
<img width="1488" height="900" alt="image" src="https://github.com/user-attachments/assets/6ffab25c-2600-4c57-844d-e6980337ba7e" />

# Keyword-Only Arguments
<img width="1426" height="370" alt="image" src="https://github.com/user-attachments/assets/4288f763-8a4c-496b-a295-e010dfad8852" />

```python
def my_function(*, name):
  print("Hello", name)

my_function(name = "Emil")
```
<img width="562" height="236" alt="image" src="https://github.com/user-attachments/assets/06bb2859-68b7-4310-bc2e-7dc7a688b2de" />
<img width="1586" height="256" alt="image" src="https://github.com/user-attachments/assets/c986bfce-ae3b-4368-951c-e267376a2b39" />

```python
def my_function(name):
  print("Hello", name)

my_function("Emil")
```
<img width="544" height="256" alt="image" src="https://github.com/user-attachments/assets/7e8d2fa5-91ae-4c3b-a277-7ac4ce37e286" />
<img width="1446" height="270" alt="image" src="https://github.com/user-attachments/assets/04fbae49-7045-4995-bfa9-d9b7da4475de" />
<img width="1082" height="240" alt="image" src="https://github.com/user-attachments/assets/c7f6b738-bc7c-4c19-a547-19b448a54019" />

```python
def my_function(*, name):
  print("Hello", name)

my_function("Emil")
```
<img width="2356" height="384" alt="image" src="https://github.com/user-attachments/assets/2811034e-15eb-4ba2-8f95-7e80db1fb71e" />

# https://www.w3schools.com/python/python_arguments.asp#:~:text=Combining%20Positional%2DOnly%20and%20Keyword%2DOnly
<img width="1550" height="446" alt="image" src="https://github.com/user-attachments/assets/aeb976bc-57e2-41cc-ac31-681c6e79f1b4" />

```python
def my_function(a, b, /, *, c, d):
  return a + b + c + d

result = my_function(5, 10, c = 15, d = 20)
print(result)
```
<img width="1040" height="264" alt="image" src="https://github.com/user-attachments/assets/cf0cb244-6738-4019-9d49-afbf1dd0c192" />
