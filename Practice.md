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
