Source: https://www.w3schools.com/python/python_lists_comprehension.asp
<img width="1826" height="910" alt="image" src="https://github.com/user-attachments/assets/b3037efd-db1c-4f16-9199-e4debdbe052a" />

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]
newlist = []

for x in fruits:
  if "a" in x:
    newlist.append(x)

print(newlist)
```
<img width="1318" height="432" alt="image" src="https://github.com/user-attachments/assets/38e271cb-f00b-44d5-900a-3a0f89b1b1c8" />
<img width="1302" height="292" alt="image" src="https://github.com/user-attachments/assets/1b0cfeb3-07f9-4b1d-8df5-4ec8eb4622f9" />

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = [x for x in fruits if "a" in x]

print(newlist)
```
<img width="984" height="318" alt="image" src="https://github.com/user-attachments/assets/7aac715a-bae3-4436-ab27-d5e1d9b05039" />
<img width="1636" height="830" alt="image" src="https://github.com/user-attachments/assets/43404fae-d67c-4e45-806b-e86144a863a2" />

```python
newlist = [x for x in fruits if x != "apple"]
```
<img width="1000" height="282" alt="image" src="https://github.com/user-attachments/assets/0d673745-7f87-4ee1-b24b-f1294e46eec5" />
<img width="1850" height="454" alt="image" src="https://github.com/user-attachments/assets/c40268cc-6c24-4ae4-9ba3-64e34bc84833" />

```python
newlist = [x for x in fruits]
```
<img width="902" height="304" alt="image" src="https://github.com/user-attachments/assets/ab671ab6-4d26-413a-81fe-18d7cab28c37" />

# Iterable
<img width="1292" height="476" alt="image" src="https://github.com/user-attachments/assets/3684c02c-b4ca-4a0e-a1c3-cb6f5ca62402" />

```python
newlist = [x for x in range(10)]
```
<img width="724" height="212" alt="image" src="https://github.com/user-attachments/assets/32cb9a48-65c6-4c45-9012-c6d593355d75" />
<img width="848" height="310" alt="image" src="https://github.com/user-attachments/assets/8d4bdd4f-3eac-401a-b8fd-6b6c341f1ba7" />

```python
newlist = [x for x in range(10) if x < 5]
```

<img width="816" height="184" alt="image" src="https://github.com/user-attachments/assets/b42b77ca-d806-40aa-ad58-63e3cfe8ea6d" />
<img width="2012" height="528" alt="image" src="https://github.com/user-attachments/assets/7e633d13-9cc5-4847-8ef1-64f9c5adf4f1" />

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = [x.upper() for x in fruits]

print(newlist)
```
<img width="2030" height="314" alt="image" src="https://github.com/user-attachments/assets/c45fdeb0-eefb-4780-a77a-92fc207a3590" />
<img width="1078" height="354" alt="image" src="https://github.com/user-attachments/assets/346f5ee6-2617-4593-83af-20b6604f1006" />

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = ['hello' for x in fruits]

print(newlist)

```
<img width="2216" height="364" alt="image" src="https://github.com/user-attachments/assets/a7b0b90f-af98-4c18-a09b-5784d9d2e675" />
<img width="1552" height="350" alt="image" src="https://github.com/user-attachments/assets/e23c7ec9-5e60-447e-b67c-599480d97c8a" />
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

```python
newlist = [x if x != "banana" else "orange" for x in fruits]

print(newlist)
```
<img width="2126" height="256" alt="image" src="https://github.com/user-attachments/assets/4bbd94d7-1786-47dc-aef9-43c846157588" />

<img width="1064" height="240" alt="image" src="https://github.com/user-attachments/assets/449c2d03-49f8-4dac-8782-b781da5458cd" />

