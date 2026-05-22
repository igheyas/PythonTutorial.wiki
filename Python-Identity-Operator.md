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
