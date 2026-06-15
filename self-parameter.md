Source: https://www.w3schools.com/python/python_class_self.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1066" height="646" alt="image" src="https://github.com/user-attachments/assets/6d734cd0-d826-4b05-880c-da6f7bcdbb44" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def greet(self):
    print("Hello, my name is " + self.name)

p1 = Person("Emil", 25)
p1.greet()
```
<img width="732" height="398" alt="image" src="https://github.com/user-attachments/assets/e1441a00-71aa-4c2a-9adb-cdc7de4a5d43" />

<img width="1234" height="568" alt="image" src="https://github.com/user-attachments/assets/b8bc20f8-1b90-45d2-adf8-6ade67f86ebf" />

```python
class Person:
  def __init__(self, name):
    self.name = name

  def printname(self):
    print(self.name)

p1 = Person("Tobias")
p2 = Person("Linus")

p1.printname()
p2.printname()

```
<img width="688" height="480" alt="image" src="https://github.com/user-attachments/assets/376ec5c4-50f9-45a7-91ab-5f432ecf7778" />
<img width="1560" height="410" alt="image" src="https://github.com/user-attachments/assets/324f5fb6-f5c1-41e3-bbcd-ce2dbd48bda1" />

```python
class Person:
  def __init__(myobject, name, age):
    myobject.name = name
    myobject.age = age

  def greet(abc):
    print("Hello, my name is " + abc.name)

p1 = Person("Emil", 36)
p1.greet()

```
<img width="828" height="422" alt="image" src="https://github.com/user-attachments/assets/d9f1b7a8-54aa-4acd-8152-f5acf3eec1b3" />
<img width="1728" height="954" alt="image" src="https://github.com/user-attachments/assets/80ae3a24-d8be-406f-9fe0-6b18f58460f0" />
<img width="1414" height="592" alt="image" src="https://github.com/user-attachments/assets/8da83fb4-78b0-44a0-aae4-77604f1be23d" />
<img width="1112" height="670" alt="image" src="https://github.com/user-attachments/assets/da12c629-e905-488f-80c9-43a049179670" />
<img width="1426" height="868" alt="image" src="https://github.com/user-attachments/assets/1a6f6ddc-bd3c-4388-ac29-89034069a50a" />
<img width="1592" height="296" alt="image" src="https://github.com/user-attachments/assets/3d97c73e-6dc1-4e68-80ce-e17bd32c3aa1" />
<img width="1790" height="392" alt="image" src="https://github.com/user-attachments/assets/bd90db77-b165-488f-86a9-ae00aad6c48a" />
<img width="1642" height="838" alt="image" src="https://github.com/user-attachments/assets/3753f94c-0795-4d5c-8f71-ac5d51db1a1e" />
<img width="1796" height="792" alt="image" src="https://github.com/user-attachments/assets/43e788c6-6e81-4f4f-8a4a-51d389546fc6" />
<img width="1534" height="580" alt="image" src="https://github.com/user-attachments/assets/c80cc0c5-24ba-4119-be16-f91fbf9fbc1f" />
<img width="1746" height="226" alt="image" src="https://github.com/user-attachments/assets/2c897b40-7af3-4f2b-865c-e4d6cf80a162" />
<img width="858" height="396" alt="image" src="https://github.com/user-attachments/assets/09fbda2c-421f-42bc-9c97-ea23f0c126b1" />

```python
class Car:
  def __init__(self, brand, model, year):
    self.brand = brand
    self.model = model
    self.year = year

  def display_info(self):
    print(f"{self.year} {self.brand} {self.model}")

car1 = Car("Toyota", "Corolla", 2020)
car1.display_info()
```
<img width="900" height="430" alt="image" src="https://github.com/user-attachments/assets/867a586e-98f4-4289-a398-5a23d5839d70" />
<img width="746" height="380" alt="image" src="https://github.com/user-attachments/assets/c41f3ba3-ef2e-44ce-b9a9-d7cf2147ae86" />

```python
class Person:
  def __init__(self, name):
    self.name = name

  def greet(self):
    return "Hello, " + self.name

  def welcome(self):
    message = self.greet()
    print(message + "! Welcome to our website.")

p1 = Person("Tobias")
p1.welcome()
```
<img width="812" height="498" alt="image" src="https://github.com/user-attachments/assets/1f0be487-f12e-4c9e-8c38-21c5902c3baa" />
