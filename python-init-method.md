Source: https://www.w3schools.com/python/python_class_init.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1692" height="692" alt="image" src="https://github.com/user-attachments/assets/f81f310a-7fa5-49f0-b986-33e2ffa4b9b9" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Emil", 36)

print(p1.name)
print(p1.age)
```
<img width="1490" height="396" alt="image" src="https://github.com/user-attachments/assets/e36f11c8-51bc-4f84-baf3-1a4a80e9c916" />
<img width="1568" height="572" alt="image" src="https://github.com/user-attachments/assets/ee2f8032-3c09-4950-a997-3fedfacbd1aa" />

```python
class Person:
  pass

p1 = Person()
p1.name = "Tobias"
p1.age = 25

print(p1.name)
print(p1.age)
```
<img width="1484" height="374" alt="image" src="https://github.com/user-attachments/assets/863bf2a7-a9d6-478e-898b-97dad3798b91" />
<img width="934" height="304" alt="image" src="https://github.com/user-attachments/assets/ed0de2ae-4980-4b8d-bb9a-4f7dd7ca5aa2" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Linus", 28)

print(p1.name)
print(p1.age)
```
<img width="1570" height="418" alt="image" src="https://github.com/user-attachments/assets/cd1d30d6-32f4-4172-9844-aa3cc59df675" />
<img width="1014" height="388" alt="image" src="https://github.com/user-attachments/assets/e3600cd0-ee57-4d4c-b62d-d2d9607fde80" />

```python
class Person:
  def __init__(self, name, age=18):
    self.name = name
    self.age = age

p1 = Person("Emil")
p2 = Person("Tobias", 25)

print(p1.name, p1.age)
print(p2.name, p2.age)
```

<img width="1660" height="424" alt="image" src="https://github.com/user-attachments/assets/3a4fe175-08ab-4388-8ffa-e98cc80f037a" />

<img width="922" height="390" alt="image" src="https://github.com/user-attachments/assets/e64b4eef-c1aa-40c2-9b5d-688190ab721d" />

```python
class Person:
  def __init__(self, name, age, city, country):
    self.name = name
    self.age = age
    self.city = city
    self.country = country

p1 = Person("Linus", 30, "Oslo", "Norway")

print(p1.name)
print(p1.age)
print(p1.city)
print(p1.country)
```
<img width="1464" height="462" alt="image" src="https://github.com/user-attachments/assets/0edbbbdc-e259-4397-9141-699c4fd86e27" />
