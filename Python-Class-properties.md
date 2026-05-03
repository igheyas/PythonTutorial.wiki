Source: https://www.w3schools.com/python/python_class_properties.asp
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
