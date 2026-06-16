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

# Learning Inner classes: CP: start
<img width="1718" height="1022" alt="image" src="https://github.com/user-attachments/assets/cde2606e-ec79-407b-8b46-573de6f25766" />
<img width="1502" height="780" alt="image" src="https://github.com/user-attachments/assets/380b26af-af01-4d10-aa4a-b71ce6066666" />
<img width="1592" height="1058" alt="image" src="https://github.com/user-attachments/assets/7edb277b-a773-45d5-9c43-076b49f04aa0" />
<img width="1532" height="626" alt="image" src="https://github.com/user-attachments/assets/7756a606-ef56-4ea1-a239-a2eed4f25304" />
<img width="1736" height="1158" alt="image" src="https://github.com/user-attachments/assets/29baf266-80d0-4c1b-a5a2-27f2ab45f24e" />
<img width="1780" height="940" alt="image" src="https://github.com/user-attachments/assets/4222ea05-0bb1-4988-bd4c-071e505c7c86" />
<img width="1384" height="976" alt="image" src="https://github.com/user-attachments/assets/bd59167e-5013-4364-ad0e-6695a8e0b8d6" />
<img width="1760" height="942" alt="image" src="https://github.com/user-attachments/assets/be369601-19e5-4a18-b5df-5d7e071b8aeb" />
<img width="1644" height="602" alt="image" src="https://github.com/user-attachments/assets/39b540ed-166c-41f0-931c-d1cf2ccddd49" />
<img width="1134" height="560" alt="image" src="https://github.com/user-attachments/assets/983d7c4e-4bfa-45fc-aa06-e0be53c5606a" />

# Learning Inner classes: CP: end



