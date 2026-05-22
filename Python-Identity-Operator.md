Source: https://www.w3schools.com/python/python_operators_identity.asp
<img width="2008" height="710" alt="image" src="https://github.com/user-attachments/assets/bdeeb1cc-a8c5-4d13-b741-b7bb944d6f50" />

```python
x = ["apple", "banana"]
y = ["apple", "banana"]
z = x

print(x is z)

# returns True because z is the same object as x

print(x is y)

# returns False because x is not the same object as y, even if they have the same content

print(x == y)

# to demonstrate the difference betweeen "is" and "==": this comparison returns True because x is equal to y

```
<img width="1606" height="754" alt="image" src="https://github.com/user-attachments/assets/91cb8daf-b534-4c27-9c00-1080ba44c8f5" />

# not operator

```python
x = ["apple", "banana"]
y = ["apple", "banana"]
z = x

print(x is not z)

# returns False because z is the same object as x

print(x is not y)

# returns True because x is not the same object as y, even if they have the same content

print(x != y)

# to demonstrate the difference betweeen "is not" and "!=": this comparison returns False because x is equal to y
```
<img width="1538" height="762" alt="image" src="https://github.com/user-attachments/assets/102622db-491a-45df-b491-741824c64de1" />

<img width="1342" height="362" alt="image" src="https://github.com/user-attachments/assets/500a847b-c96a-469f-95e3-9a63118deeb0" />

```python
x = ["apple", "banana"]
y = ["apple", "banana"]
z = x

print(x is z)
print(x is y)
print(x == y)

```
<img width="1636" height="456" alt="image" src="https://github.com/user-attachments/assets/4455a718-9fbf-49b0-931a-e372a1fc6bf4" />
<img width="1362" height="196" alt="image" src="https://github.com/user-attachments/assets/1e1f9c06-b128-4d71-a854-0477f0104a62" />

```python
x = ["apple", "banana"]
y = ["apple", "banana"]

print(x is not y)
```
<img width="1676" height="420" alt="image" src="https://github.com/user-attachments/assets/5077e4b5-552e-44ae-b48c-0d555261bcad" />

# Difference between is and ==
<img width="1246" height="532" alt="image" src="https://github.com/user-attachments/assets/ca5ae5f6-0cbc-4582-95c2-b4e12d94e47a" />

```python
x = [1, 2, 3]
y = [1, 2, 3]

print(x == y)
print(x is y)
```
<img width="1378" height="382" alt="image" src="https://github.com/user-attachments/assets/a24ced27-4ac4-4449-bd85-586901c7634d" />
