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

```python
class animal:
  def __init__(self, reproduction_mode):
    self.reproduction_mode=reproduction_mode
  def reproduction(self):
    print(f"reproduction mode is: {self.reproduction_mode}")
    return self.reproduction_mode

cow=animal("mother's womb")
cow.reproduction()
```
<img width="1340" height="532" alt="image" src="https://github.com/user-attachments/assets/bbcc74d4-0e3e-4937-a833-b26f00280c1d" />

```python
class animal:
    def __init__(self, reproduction_mode):
        self.reproduction_mode = reproduction_mode

    def reproduction(self):
        print(f"reproduction mode is: {self.reproduction_mode}")
        return self.reproduction_mode


class mammal(animal):
    def __init__(self, reproduction_mode, size, colour, sex):
        super().__init__(reproduction_mode)
        self.size = size
        self.colour = colour
        self.sex = sex

    def cow_appearance(self):
        print(f"Cow's colour is {self.colour}")


cow = mammal("mother's womb", "large", "babby pink", "female")
cow.reproduction()
cow.cow_appearance()

```
<img width="1286" height="1040" alt="image" src="https://github.com/user-attachments/assets/cafe0bab-4931-4d06-ad1a-f606d2b971f4" />
