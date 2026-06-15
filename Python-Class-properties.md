Source: https://www.w3schools.com/python/python_class_properties.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1316" height="608" alt="image" src="https://github.com/user-attachments/assets/29eaf234-61cd-4444-81f5-93b67139ca10" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Emil", 36)

print(p1.name)
print(p1.age)

```
<img width="1654" height="566" alt="image" src="https://github.com/user-attachments/assets/f913f429-78fd-42a7-832d-cce2203fb4a3" />
<img width="790" height="360" alt="image" src="https://github.com/user-attachments/assets/b3ec5a77-e741-430c-a775-4a676d3165f8" />

```python
class Car:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

car1 = Car("Toyota", "Corolla")

print(car1.brand)
print(car1.model)
```
<img width="1558" height="378" alt="image" src="https://github.com/user-attachments/assets/859fe24c-cfec-48f7-8a8f-dae55c5dc620" />
<img width="774" height="384" alt="image" src="https://github.com/user-attachments/assets/4ef0fb4c-5b16-4f5a-8d42-e439115f498f" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Tobias", 25)
print(p1.age)

p1.age = 26
print(p1.age)
```
<img width="1778" height="790" alt="image" src="https://github.com/user-attachments/assets/d688a8d9-9db0-4946-ac9e-abd4c814b7be" />
<img width="984" height="346" alt="image" src="https://github.com/user-attachments/assets/dffc860f-ded5-4839-abc3-9e1cc64a4b04" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Linus", 30)

del p1.age

print(p1.name) # This works
# print(p1.age) # This would cause an error
```
<img width="2124" height="654" alt="image" src="https://github.com/user-attachments/assets/76da20ff-09dd-465c-ba79-0a896a5a0304" />

<img width="1396" height="428" alt="image" src="https://github.com/user-attachments/assets/a16450a5-71cc-48f9-93db-03aafb0f99a3" />

```python
class Person:
  species = "Human" # Class property

  def __init__(self, name):
    self.name = name # Instance property

p1 = Person("Emil")
p2 = Person("Tobias")

print(p1.name)
print(p2.name)
print(p1.species)
print(p2.species)
```
<img width="1748" height="628" alt="image" src="https://github.com/user-attachments/assets/13fa580c-d3bb-4276-997c-0238cdc46c53" />
<img width="930" height="366" alt="image" src="https://github.com/user-attachments/assets/8ed25bbf-44d9-4b5c-a9ec-fba1a79a7cf9" />

```python
class Person:
  lastname = ""

  def __init__(self, name):
    self.name = name

p1 = Person("Linus")
p2 = Person("Emil")

Person.lastname = "Refsnes"

print(p1.lastname)
print(p2.lastname)
```
<img width="1718" height="758" alt="image" src="https://github.com/user-attachments/assets/6f22d8d1-e968-4bcf-b1c1-84ac7f98cdf8" />
<img width="686" height="362" alt="image" src="https://github.com/user-attachments/assets/cc8d9045-46c7-4ee9-b5ca-212744c43c2f" />

```python
class Person:
  def __init__(self, name):
    self.name = name

p1 = Person("Tobias")

p1.age = 25
p1.city = "Oslo"

print(p1.name)
print(p1.age)
print(p1.city)

```
<img width="1568" height="664" alt="image" src="https://github.com/user-attachments/assets/7cd51a7e-00e0-4269-875f-d6f7f9390541" />

<img width="1724" height="244" alt="image" src="https://github.com/user-attachments/assets/e1320630-1de9-4a77-a214-fc781232d2fd" />
