Source: https://www.w3schools.com/python/python_polymorphism.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1994" height="504" alt="image" src="https://github.com/user-attachments/assets/a5e292bf-35cc-49a6-811e-3bc7fb38eaed" />
<img width="1446" height="556" alt="image" src="https://github.com/user-attachments/assets/bd57e31b-248a-4453-a43e-cc738d4e9584" />

```python
x = "Hello World!"

print(len(x))
```
<img width="1704" height="390" alt="image" src="https://github.com/user-attachments/assets/7786414f-9e85-4694-aa85-bc82d6cc7068" />
<img width="1100" height="372" alt="image" src="https://github.com/user-attachments/assets/19aa4ccf-5b21-45ab-85cf-04664f5f5169" />

<img width="1100" height="372" alt="image" src="https://github.com/user-attachments/assets/5d7a5390-c229-46ee-8d46-5ea31216704a" />


```python
mytuple = ("apple", "banana", "cherry")

print(len(mytuple))
```

<img width="1370" height="342" alt="image" src="https://github.com/user-attachments/assets/f5cb2328-46d3-4e3f-be69-a6a5d614b370" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

print(len(thisdict))
```
<img width="1712" height="444" alt="image" src="https://github.com/user-attachments/assets/18c75a30-a7ac-467c-bda1-8b855bcbf2e1" />

<img width="1800" height="588" alt="image" src="https://github.com/user-attachments/assets/fef43373-2786-4b55-9788-124dc6264cd1" />

```python
class Car:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

  def move(self):
    print("Drive!")

class Boat:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

  def move(self):
    print("Sail!")

class Plane:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

  def move(self):
    print("Fly!")

car1 = Car("Ford", "Mustang")       #Create a Car object
boat1 = Boat("Ibiza", "Touring 20") #Create a Boat object
plane1 = Plane("Boeing", "747")     #Create a Plane object

for x in (car1, boat1, plane1):
  x.move()
```
Look at the for loop at the end. Because of polymorphism we can execute the same method for all three classes.

# Inheritance Class Polymorphism
What about classes with child classes with the same name? Can we use polymorphism there?

Yes. If we use the example above and make a parent class called Vehicle, and make Car, Boat, Plane child classes of Vehicle, the child classes inherits the Vehicle methods, but can override them:

Example
Create a class called Vehicle and make Car, Boat, Plane child classes of Vehicle:
```python
class Vehicle:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

  def move(self):
    print("Move!")

class Car(Vehicle):
  pass

class Boat(Vehicle):
  def move(self):
    print("Sail!")

class Plane(Vehicle):
  def move(self):
    print("Fly!")

car1 = Car("Ford", "Mustang")       #Create a Car object
boat1 = Boat("Ibiza", "Touring 20") #Create a Boat object
plane1 = Plane("Boeing", "747")     #Create a Plane object

for x in (car1, boat1, plane1):
  print(x.brand)
  print(x.model)
  x.move()
```

```python
class Vehicle:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model

  def move(self):
    print("Move!")

class Car(Vehicle):
  pass

class Boat(Vehicle):
  def move(self):
    print("Sail!")

class Plane(Vehicle):
  def move(self):
    print("Fly!")

car1 = Car("Ford", "Mustang") #Create a Car object
boat1 = Boat("Ibiza", "Touring 20") #Create a Boat object
plane1 = Plane("Boeing", "747") #Create a Plane object

for x in (car1, boat1, plane1):
  print(x.brand)
  print(x.model)
  x.move()
```
<img width="1512" height="1096" alt="image" src="https://github.com/user-attachments/assets/a9877a68-48f8-4092-a443-00bdbb4aea45" />
<img width="1880" height="496" alt="image" src="https://github.com/user-attachments/assets/c51be6da-8aec-46bc-a8a9-d40b274e7ade" />
