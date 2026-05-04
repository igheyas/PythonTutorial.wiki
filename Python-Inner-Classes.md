Source: https://www.w3schools.com/python/python_class_inner.asp

<img width="1856" height="992" alt="image" src="https://github.com/user-attachments/assets/ef4a7756-dd42-47b3-b722-ab834c5e5c3b" />

```python
class Outer:
  def __init__(self):
    self.name = "Emil"

  class Inner:
    def __init__(self, outer):
      self.outer = outer

    def display(self):
      print(f"Outer class name: {self.outer.name}")

outer = Outer()
inner = outer.Inner(outer)
inner.display()
```
<img width="1144" height="556" alt="image" src="https://github.com/user-attachments/assets/b2832071-a0be-4874-bbc8-dd69808832e3" />
<img width="1832" height="542" alt="image" src="https://github.com/user-attachments/assets/e5f4d2e9-63b8-40ae-9a0c-66f9acf8d4b1" />

```python
class Car:
  def __init__(self, brand, model):
    self.brand = brand
    self.model = model
    self.engine = self.Engine()

  class Engine:
    def __init__(self):
      self.status = "Off"

    def start(self):
      self.status = "Running"
      print("Engine started")

    def stop(self):
      self.status = "Off"
      print("Engine stopped")

  def drive(self):
    if self.engine.status == "Running":
      print(f"Driving the {self.brand} {self.model}")
    else:
      print("Start the engine first!")

car = Car("Toyota", "Corolla")
car.drive()
car.engine.start()
car.drive()

```
<img width="850" height="1026" alt="image" src="https://github.com/user-attachments/assets/2b41a3ea-85d8-446f-8ac5-7f577dad8335" />
