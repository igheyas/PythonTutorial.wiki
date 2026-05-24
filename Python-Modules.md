Source: https://www.w3schools.com/python/python_modules.asp
<img width="1710" height="1114" alt="image" src="https://github.com/user-attachments/assets/cf038ff8-0aff-4410-a089-4e8427715d57" />

```python
def greeting(name):
  print("Hello, " + name)
```
<img width="1494" height="172" alt="image" src="https://github.com/user-attachments/assets/1d0cfb0b-49fa-4664-bd57-2c6aea135280" />

# Use a Module
<img width="1296" height="448" alt="image" src="https://github.com/user-attachments/assets/e2c0b0de-4256-4258-902c-194e46834e11" />

```python
import mymodule

mymodule.greeting("Jonathan")
```

<img width="1696" height="180" alt="image" src="https://github.com/user-attachments/assets/f5faf9c2-8e58-4f39-a845-9a0ec529b178" />
<img width="1384" height="174" alt="image" src="https://github.com/user-attachments/assets/6d31263e-8bed-4bf4-a09e-283cf64b07a9" />

# Variables in Module
<img width="1800" height="454" alt="image" src="https://github.com/user-attachments/assets/a5530787-95aa-4f71-9442-b1fec5552566" />

```python
person1 = {
  "name": "John",
  "age": 36,
  "country": "Norway"
}
```

<img width="1220" height="234" alt="image" src="https://github.com/user-attachments/assets/62dc3c84-9c91-441b-954d-1d0fb91876a3" />

```python
import mymodule

a = mymodule.person1["age"]
print(a)
```
<img width="1424" height="268" alt="image" src="https://github.com/user-attachments/assets/e36d6db2-8ffa-4b55-898c-eebcc0d48a65" />

# Naming a Module
<img width="1404" height="250" alt="image" src="https://github.com/user-attachments/assets/1d2a2c3d-7171-497f-8697-e7180c0d8a9f" />

#Re-naming a Module
<img width="1414" height="460" alt="image" src="https://github.com/user-attachments/assets/e7f42b98-e593-4f3c-822b-302ceb859a4b" />

```python
import mymodule as mx

a = mx.person1["age"]
print(a)
```
<img width="1460" height="268" alt="image" src="https://github.com/user-attachments/assets/571e12e4-e477-49ca-bc15-92913a2bc98c" />
