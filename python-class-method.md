Source: https://www.w3schools.com/python/python_class_methods.asp

<img width="1462" height="636" alt="image" src="https://github.com/user-attachments/assets/11de2111-4685-4013-b601-696dedaddfd2" />

```python
class Person:
  def __init__(self, name):
    self.name = name

  def greet(self):
    print("Hello, my name is " + self.name)

p1 = Person("Emil")
p1.greet()
```
<img width="750" height="370" alt="image" src="https://github.com/user-attachments/assets/2646e47e-b86b-4ed8-a847-ba29ec778349" />
<img width="1132" height="190" alt="image" src="https://github.com/user-attachments/assets/c45efdd5-e992-4918-b442-dcf57cf9b267" />
<img width="782" height="352" alt="image" src="https://github.com/user-attachments/assets/7160d013-a6e8-4e01-a81b-74343bb9c889" />

```python
class Calculator:
  def add(self, a, b):
    return a + b

  def multiply(self, a, b):
    return a * b

calc = Calculator()
print(calc.add(5, 3))
print(calc.multiply(4, 7))
```
<img width="624" height="428" alt="image" src="https://github.com/user-attachments/assets/895c5599-1d37-457f-a900-1202fbd22005" />
<img width="984" height="372" alt="image" src="https://github.com/user-attachments/assets/140242e2-c889-4d23-b06c-1368a30df0c9" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def get_info(self):
    return f"{self.name} is {self.age} years old"

p1 = Person("Tobias", 28)
print(p1.get_info())
```
<img width="834" height="368" alt="image" src="https://github.com/user-attachments/assets/ad603918-de07-4eb8-8b25-cee25398527d" />
<img width="800" height="372" alt="image" src="https://github.com/user-attachments/assets/179bbc01-c837-4067-b0d9-1c61381f5c7b" />
