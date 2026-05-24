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

# Built-in Modules
<img width="1402" height="516" alt="image" src="https://github.com/user-attachments/assets/4c492f9f-6155-43a0-8a86-8f94d64a867d" />

```python
import platform

x = platform.system()
print(x)
```
<img width="1380" height="338" alt="image" src="https://github.com/user-attachments/assets/6963a1c3-6fb8-430b-a31c-4427139bfbb1" />

# Using the dir() Function
<img width="1782" height="482" alt="image" src="https://github.com/user-attachments/assets/fa556f01-cf61-4496-bd10-bc18cacff089" />

```python
import platform

x = dir(platform)
print(x)
```
<img width="2364" height="384" alt="image" src="https://github.com/user-attachments/assets/c0883fa9-d6d0-4e1a-a87b-dfa5ec1a2ed6" />

<img width="1216" height="162" alt="image" src="https://github.com/user-attachments/assets/468f9410-5a77-44f0-b66f-ba493a5cdcfd" />

# Import From Module
<img width="1780" height="434" alt="image" src="https://github.com/user-attachments/assets/68b362b6-e33d-4a89-b4c2-5208cd697617" />

```python
def greeting(name):
  print("Hello, " + name)

person1 = {
  "name": "John",
  "age": 36,
  "country": "Norway"
}
```
<img width="978" height="196" alt="image" src="https://github.com/user-attachments/assets/a4c6ba98-ddc6-46fe-aa86-30d551bb5c02" />

```python
from mymodule import person1

print (person1["age"])
```
<img width="1392" height="158" alt="image" src="https://github.com/user-attachments/assets/9d332e2e-513e-472e-aff7-71b44792cca4" />
<img width="1882" height="266" alt="image" src="https://github.com/user-attachments/assets/51bdb37b-8643-426a-969a-11949b4fd735" />
