# Return

```python
def hello(data): 
  return data
hello(3)
```
<img width="578" height="194" alt="image" src="https://github.com/user-attachments/assets/9dea6440-37b8-4145-8082-e747a61cf44a" />

```python
class animal:
  colour="red"
  print(colour)
animal()

```
<img width="900" height="270" alt="image" src="https://github.com/user-attachments/assets/f753fdb1-2663-489c-a328-39685daa686b" />

<img width="1100" height="428" alt="image" src="https://github.com/user-attachments/assets/a646ea82-a492-4e92-ba2c-95761dc2de9d" />

```python
class animal:
  colour="red"

  
p1=animal()
print(p1.colour)
```
<img width="690" height="308" alt="image" src="https://github.com/user-attachments/assets/1d1d893b-1892-42ed-925c-dfce9bbb0de5" />

```python
class animal:
  colour="red"
  
p1=animal()
print(animal.colour)

```
<img width="756" height="354" alt="image" src="https://github.com/user-attachments/assets/fe48dca5-72bc-4d78-b921-53d1c17cda4d" />

<img width="1350" height="628" alt="image" src="https://github.com/user-attachments/assets/29f54716-4602-40f9-b389-ba8e09875c10" />

# without init method object cannot take new attribute values

<img width="1038" height="520" alt="image" src="https://github.com/user-attachments/assets/0320ac20-7eb7-440f-97cb-a8ae11e99c6e" />

# Explanation of the above Code: Start
<img width="1766" height="1086" alt="image" src="https://github.com/user-attachments/assets/51eecdbd-a48e-45b6-b15f-bea9ab907a51" />
<img width="1358" height="786" alt="image" src="https://github.com/user-attachments/assets/be7b256c-c4be-4d99-88b8-9550cb784605" />
<img width="1584" height="826" alt="image" src="https://github.com/user-attachments/assets/8d20fe70-eaa0-4e81-9074-3b5ddd15e56a" />
<img width="1616" height="810" alt="image" src="https://github.com/user-attachments/assets/9e290d42-84a6-48ba-b5c1-d3c48d2e7684" />
<img width="1548" height="736" alt="image" src="https://github.com/user-attachments/assets/c1e23379-e027-469d-b916-65b43cb161ef" />
<img width="1314" height="688" alt="image" src="https://github.com/user-attachments/assets/3d67c28f-c2e6-4e34-8a98-2f5fe8582fe1" />

# Explanation of the above Code: End

```python
class animal:
    def __init__(self, colour):
        self.colour = colour

    def specification(self):
        return self.colour

a = animal("yellow")
print(a.specification())
```
<img width="880" height="408" alt="image" src="https://github.com/user-attachments/assets/5192a4c1-4c8a-4fed-9725-02e0517e7b06" />
# Inheritance
<img width="1144" height="1116" alt="image" src="https://github.com/user-attachments/assets/e9cb970c-bd9c-403f-b24d-11784465276f" />
<img width="1242" height="332" alt="image" src="https://github.com/user-attachments/assets/96ca519e-b2d9-4989-849f-7e50c3069306" />

```python
class animal:
    def __init__(self, respiration, reproduction,food):
        self.respiration = respiration
        self.reproduction = reproduction
        self.food = food

    def get_respiration(self):
        return self.respiration
    
    def get_reproduction(self):
        return self.reproduction
    
    def get_food(self):
        return self.food


class cow(animal):
    def __init__(self,respiration, reproduction, food, size, num_legs, colour):
        super().__init__(respiration, reproduction, food)
        self.size = size
        self.num_legs = num_legs
        self.colour = colour

    def get_size(self):
        return self.size
    
    def get_num_legs(self):
        return self.num_legs
    
    def get_colour(self):
        return self.colour

cow1=cow('air', 'egg', 'grass', 'big', 4, 'brown')
p1=cow1.get_respiration()
p2=cow1.get_reproduction()
p3=cow1.get_food()
p4=cow1.get_size()
p5=cow1.get_num_legs()
p6=cow1.get_colour()
print(p1,p2,p3,p4,p5,p6)
```
# Output
<img width="404" height="80" alt="image" src="https://github.com/user-attachments/assets/2f42d631-a698-4be9-8578-23c28934e0ce" />
<img width="1202" height="1042" alt="image" src="https://github.com/user-attachments/assets/e1df3809-536b-482b-8ffb-74c8d18dcdf4" />

mmmmmmmmmmmmmmmmmmmmmmmmmmmmm
<img width="1586" height="510" alt="image" src="https://github.com/user-attachments/assets/f9120346-b993-4d04-91f2-08376ca1201a" />
<img width="1772" height="936" alt="image" src="https://github.com/user-attachments/assets/41bbeb24-a564-4232-bd69-a3da2f536ae4" />
<img width="1364" height="736" alt="image" src="https://github.com/user-attachments/assets/3992ef3f-8800-428f-b7f9-04cb12abe36e" />
<img width="1616" height="942" alt="image" src="https://github.com/user-attachments/assets/6c4bc1b4-7be2-447c-bdd2-6f283f094465" />
<img width="1250" height="150" alt="image" src="https://github.com/user-attachments/assets/57e99d7b-2345-4ec0-896f-f6d77d0d372f" />

```python
class animal:
    def __init__(self, respiration="air", reproduction="egg", food="meat"):
        self.respiration = respiration
        self.reproduction = reproduction
        self.food = food

    def get_respiration(self):
        return self.respiration

    def get_reproduction(self):
        return self.reproduction

    def get_food(self):
        return self.food


class cow(animal):
    def __init__(self, size, num_legs, colour):
        super().__init__()   # <-- inherit default parent attributes
        self.size = size
        self.num_legs = num_legs
        self.colour = colour

    def get_size(self):
        return self.size

    def get_num_legs(self):
        return self.num_legs

    def get_colour(self):
        return self.colour


cow1 = cow('big', 4, 'brown')
print(
    cow1.get_respiration(),
    cow1.get_reproduction(),
    cow1.get_food(),
    cow1.get_size(),
    cow1.get_num_legs(),
    cow1.get_colour()
)
```
<img width="1530" height="1022" alt="image" src="https://github.com/user-attachments/assets/7d2f1c8b-a74d-43f1-9ffe-50078d0c9560" />
<img width="1474" height="924" alt="image" src="https://github.com/user-attachments/assets/f8a563a8-0dae-4b66-96bb-d0c29b8bb6d0" />

```python
class animal:
    def __init__(self, respiration="air", reproduction="egg", food="meat"):
        self.respiration = respiration
        self.reproduction = reproduction
        self.food = food

    def get_respiration(self):
        return self.respiration

    def get_reproduction(self):
        return self.reproduction

    def get_food(self):
        return self.food


class cow(animal):
    def __init__(self, size, num_legs, colour):
        super().__init__()   # <-- inherit default parent attributes
        self.size = size
        self.num_legs = num_legs
        self.colour = colour

    def get_size(self):
        return self.size

    def get_num_legs(self):
        return self.num_legs

    def get_colour(self):
        return self.colour


cow1 = cow('big', 4, 'brown')
print(
    cow1.get_respiration(),
    cow1.get_reproduction(),
    cow1.get_food(),
    cow1.get_size(),
    cow1.get_num_legs(),
    cow1.get_colour()
)
```
<img width="558" height="100" alt="image" src="https://github.com/user-attachments/assets/3e7cc9e0-77b7-496c-8937-a1df845c0d0a" />
