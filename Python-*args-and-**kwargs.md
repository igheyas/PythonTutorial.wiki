[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

source:https://www.w3schools.com/python/python_args_kwargs.asp
<img width="1732" height="726" alt="image" src="https://github.com/user-attachments/assets/dda84538-3bc4-415e-bfa9-3fcdfd1c4c16" />

# Arbitrary Arguments:* args
<img width="1886" height="568" alt="image" src="https://github.com/user-attachments/assets/dcf6a61b-cc69-4f16-8fe9-74c4727309f0" />

```python
def my_function(*kids):
  print("The youngest child is " + kids[2])

my_function("Emil", "Tobias", "Linus")
```
<img width="1004" height="262" alt="image" src="https://github.com/user-attachments/assets/8b0ee953-4cca-4140-8d3f-33519dd16a5b" />
<img width="1384" height="188" alt="image" src="https://github.com/user-attachments/assets/224dccaa-ef64-4082-89a6-11c87dcc0eb7" />
<img width="1652" height="542" alt="image" src="https://github.com/user-attachments/assets/817593ec-1920-4383-922c-1ff2809969ed" />

```python
def my_function(*args):
  print("Type:", type(args))
  print("First argument:", args[0])
  print("Second argument:", args[1])
  print("All arguments:", args)

my_function("Emil", "Tobias", "Linus")
```
<img width="978" height="452" alt="image" src="https://github.com/user-attachments/assets/098345e7-7b9d-483d-bc7b-86df63ec3015" />

# Using *args with Regular Arguments
<img width="1206" height="540" alt="image" src="https://github.com/user-attachments/assets/30c27032-e4ae-4212-9837-847a3be6de5d" />

```python
def my_function(greeting, *names):
  for name in names:
    print(greeting, name)

my_function("Hello", "Emil", "Tobias", "Linus")

```
<img width="826" height="312" alt="image" src="https://github.com/user-attachments/assets/c50b8459-0823-41b3-bf72-601c35a96399" />
<img width="1568" height="164" alt="image" src="https://github.com/user-attachments/assets/76e28a35-7585-427f-a245-4ea05f41c29d" />
<img width="1560" height="754" alt="image" src="https://github.com/user-attachments/assets/6d4b72df-87f1-44ea-b25c-a0b68803d61a" />
<img width="1334" height="872" alt="image" src="https://github.com/user-attachments/assets/571d10ff-2a68-48fc-898c-2abf7b98d169" />
<img width="1730" height="738" alt="image" src="https://github.com/user-attachments/assets/0b151758-85e2-4f5e-8208-7d08f11a6abd" />
<img width="1266" height="864" alt="image" src="https://github.com/user-attachments/assets/1f2eba05-59ec-4a12-8655-80db0ab17307" />
<img width="1570" height="896" alt="image" src="https://github.com/user-attachments/assets/f9204ccd-bbe4-4a68-9fca-26ec75b3f99f" />

# Practical Example with *args
<img width="1056" height="442" alt="image" src="https://github.com/user-attachments/assets/ec0c16d9-3b38-42cc-92be-b5d025c77940" />

```python
def my_function(*numbers):
  total = 0
  for num in numbers:
    total += num
  return total

print(my_function(1, 2, 3))
print(my_function(10, 20, 30, 40))
print(my_function(5))
```
<img width="734" height="442" alt="image" src="https://github.com/user-attachments/assets/1f54ab62-0949-41c8-9e35-bcd1543b8ee4" />
<img width="580" height="232" alt="image" src="https://github.com/user-attachments/assets/9b4bc476-c7e2-4cd1-87c4-a384c9e151e5" />

```python
def my_function(*numbers):
  if len(numbers) == 0:
    return None
  max_num = numbers[0]
  for num in numbers:
    if num > max_num:
      max_num = num
  return max_num

print(my_function(3, 7, 2, 9, 1))
```
<img width="752" height="408" alt="image" src="https://github.com/user-attachments/assets/e28f1b3b-e8f0-4f92-a669-8ab0c9d810c5" />

# Arbitrary Keyword Arguments - **kwargs
<img width="1912" height="612" alt="image" src="https://github.com/user-attachments/assets/739cfb17-4fda-4376-886b-37c126655dd3" />

```python
def my_function(**kid):
  print("His last name is " + kid["lname"])

my_function(fname = "Tobias", lname = "Refsnes")
```
<img width="866" height="230" alt="image" src="https://github.com/user-attachments/assets/f4defa3d-f25b-483a-b016-735991f6dd73" />
<img width="1672" height="240" alt="image" src="https://github.com/user-attachments/assets/dcb7ee09-86c6-4157-a617-580fe293f9f5" />
<img width="1618" height="570" alt="image" src="https://github.com/user-attachments/assets/175f68a6-09cc-4d69-88d1-fc9b6b250921" />

```python
def my_function(**myvar):
  print("Type:", type(myvar))
  print("Name:", myvar["name"])
  print("Age:", myvar["age"])
  print("All data:", myvar)

my_function(name = "Tobias", age = 30, city = "Bergen")

```
<img width="1012" height="424" alt="image" src="https://github.com/user-attachments/assets/c4fdef64-c554-4c44-975a-2d755ea396df" />
<img width="1350" height="480" alt="image" src="https://github.com/user-attachments/assets/742d9606-54d4-49c5-8962-099e5d00e4d6" />

```python
def my_function(username, **details):
  print("Username:", username)
  print("Additional details:")
  for key, value in details.items():
    print(" ", key + ":", value)

my_function("emil123", age = 25, city = "Oslo", hobby = "coding")
```
<img width="1234" height="434" alt="image" src="https://github.com/user-attachments/assets/6e0e684f-3341-4bf0-a3b5-5f47e2e367be" />


# Combining *args and **kwargs
<img width="1322" height="644" alt="image" src="https://github.com/user-attachments/assets/ee04154b-4287-46e0-ac50-71ad9bcb2dbc" />

```python
def my_function(title, *args, **kwargs):
  print("Title:", title)
  print("Positional arguments:", args)
  print("Keyword arguments:", kwargs)

my_function("User Info", "Emil", "Tobias", age = 25, city = "Oslo")
```
<img width="1084" height="312" alt="image" src="https://github.com/user-attachments/assets/b9b40f71-a700-4af6-9c06-df21a4d10fe1" />


<img width="1954" height="638" alt="image" src="https://github.com/user-attachments/assets/5a5e6265-57d9-4eab-a9ac-64f41d9caae5" />

```python
def my_function(a, b, c):
  return a + b + c

numbers = [1, 2, 3]
result = my_function(*numbers) # Same as: my_function(1, 2, 3)
print(result)
```
<img width="1300" height="882" alt="image" src="https://github.com/user-attachments/assets/ed688126-c0a0-48e8-8641-aa85e16c7609" />

# Unpacking Dictionaries with **
<img width="1392" height="450" alt="image" src="https://github.com/user-attachments/assets/c8f2ea15-d06c-4fe1-948e-f05250938a43" />

```python
def my_function(fname, lname):
  print("Hello", fname, lname)

person = {"fname": "Emil", "lname": "Refsnes"}
my_function(**person) # Same as: my_function(fname="Emil", lname="Refsnes")
```

<img width="1176" height="228" alt="image" src="https://github.com/user-attachments/assets/bb592d78-6d6e-4da3-9688-fb21b8e3f322" />
<img width="1878" height="258" alt="image" src="https://github.com/user-attachments/assets/480ff981-ad32-4890-8442-885d6797c772" />
# Practice

```python
def my_function(title, *args, **myvars):
  print("Title:", title)
  print("Positional arguments:", args)
  print("Keyword arguments:", myvars)

my_function("User Info", "Emil", "Tobias", age = 25, city = "Oslo")

```
<img width="1210" height="480" alt="image" src="https://github.com/user-attachments/assets/26c5052a-37f5-4868-9c71-1e8f036cccab" />
<img width="1210" height="480" alt="image" src="https://github.com/user-attachments/assets/26c5052a-37f5-4868-9c71-1e8f036cccab" />
