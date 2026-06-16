[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

```python
class MyClass:
  x = 5
  print(x)

p1=MyClass()
```

<img width="598" height="528" alt="image" src="https://github.com/user-attachments/assets/7fb04814-15f2-44d9-817a-c1a406f606a4" />


# Class practice start:

```python
class animal:
  def __init__(self, reproduction_mode):
    self.reproduction_mode=reproduction_mode
  def reproduction(self):
    print(f"reproduction mode is: {self.reproduction_mode}")
    return self.reproduction_mode

```