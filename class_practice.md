# Creation of class

```python
class Car:
    def __init__(self,colour, height, length, width,speed):
        self.colour=colour
        self.height=height
        self.length=length
        self.width=width
        self.speed=speed
    def car_colour(self):
        print(f"The colour of the car is {colour}")

```

# creation of object:

```python
my_car=Car("red",20,30,40,22)
my_car.car_colour()
```

<img width="1612" height="416" alt="image" src="https://github.com/user-attachments/assets/fd2a9330-3a00-4e26-bddd-e9bfe7043d3d" />

# Diagnosis:
<img width="1766" height="922" alt="image" src="https://github.com/user-attachments/assets/d9c9519d-69d9-47b8-afc5-3acf1e7e077a" />

<img width="1716" height="672" alt="image" src="https://github.com/user-attachments/assets/7ab49c7f-87ac-4db1-8c44-02816df3a0c1" />

```python
class Car:
    def __init__(self, colour, height, length, width, speed):
        self.colour = colour
        self.height = height
        self.length = length
        self.width = width
        self.speed = speed

    def car_colour(self):
        # Added 'self.' below
        print(f"The colour of the car is {self.colour}")

my_car = Car("red", 20, 30, 40, 22)
my_car.car_colour()
```
#Output
<img width="486" height="60" alt="image" src="https://github.com/user-attachments/assets/2a933ce7-b6c1-4ad5-9107-0d028c57b25f" />
