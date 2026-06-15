Source: https://www.w3schools.com/python/python_class_inner.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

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

<img width="976" height="544" alt="image" src="https://github.com/user-attachments/assets/18a067fb-3a7b-4e1d-ac97-59e31b2e2b13" />
<img width="976" height="544" alt="image" src="https://github.com/user-attachments/assets/18a067fb-3a7b-4e1d-ac97-59e31b2e2b13" />

```python
class Computer:
  def __init__(self):
    self.cpu = self.CPU()
    self.ram = self.RAM()

  class CPU:
    def process(self):
      print("Processing data...")

  class RAM:
    def store(self):
      print("Storing data...")

computer = Computer()
computer.cpu.process()
computer.ram.store()
```
<img width="1866" height="968" alt="image" src="https://github.com/user-attachments/assets/c52b07a5-9e1b-4458-9cbe-37d9316a2e21" />
<img width="1766" height="812" alt="image" src="https://github.com/user-attachments/assets/45c35b83-01bb-4650-96f4-01407bbd79c7" />
<img width="756" height="364" alt="image" src="https://github.com/user-attachments/assets/6a290a43-bc8f-4bd5-add1-e9fdba1b5b6f" />

<img width="1370" height="730" alt="image" src="https://github.com/user-attachments/assets/abb2747a-4dcc-4382-9d32-26dc3105831c" />
<img width="1584" height="766" alt="image" src="https://github.com/user-attachments/assets/66fb1faf-b8d3-4e5a-9e2c-1234ba77f9d2" />
<img width="1834" height="820" alt="image" src="https://github.com/user-attachments/assets/24f0661f-8617-4e19-8aa4-2bd9fc2ab995" />
<img width="1112" height="614" alt="image" src="https://github.com/user-attachments/assets/f8a07913-dbb7-43a4-a0be-46f7fd751cbc" />
<img width="1168" height="644" alt="image" src="https://github.com/user-attachments/assets/4193b178-8e3e-4785-83b1-5d125c0ccc5c" />

