<img width="1472" height="726" alt="image" src="https://github.com/user-attachments/assets/1d482f10-83c7-4b3a-b28d-45d212bc8209" />

```python

# 1. Defining the function
def calculate_voltage(current, resistance):
    voltage = current * resistance
    return voltage

# 2. Calling the function
result = calculate_voltage(0.02, 220) # 20mA through a 220 ohm resistor
print(f"The voltage is {result}V")
```

<img width="1670" height="928" alt="image" src="https://github.com/user-attachments/assets/ed37bef1-3352-4c6f-8cea-217c0c0002ab" />

<img width="1744" height="704" alt="image" src="https://github.com/user-attachments/assets/27908a52-4878-4796-b334-844af235f180" />


# define the function

```python
def calculator(number1, number2, operator):
    if operator == "+":
        return number1 + number2
    elif operator == "-":
        return number1 - number2
    elif operator == "*":
        return number1 * number2
    elif operator == "/":
        # We should check if number2 is zero to avoid a crash!
        if number2 != 0:
            return number1 / number2
        else:
            return "Error: Division by zero"
    else:
        return "Invalid Operator"

```

# Call the function

```python
# Now we call it:
result = calculator(10, 5, "/")
print(f"The result is: {result}")

```
<img width="414" height="68" alt="image" src="https://github.com/user-attachments/assets/203e923d-82d4-4367-ac67-4e50f2f40d3a" />

<img width="1602" height="880" alt="image" src="https://github.com/user-attachments/assets/4b8b67b3-cf08-482d-b9f9-021f8e2160ee" />


# Function without return:

<img width="666" height="246" alt="image" src="https://github.com/user-attachments/assets/7b4123f2-f54c-4e20-bb53-0361dc3b662e" />


# CLASS
<img width="1602" height="670" alt="image" src="https://github.com/user-attachments/assets/8e089512-050b-4ad6-9a6f-52f1f24a9eaf" />

<img width="1560" height="676" alt="image" src="https://github.com/user-attachments/assets/3e1355a5-9286-47aa-947f-e3d375416dda" />

```python
class Sensor:
    # 1. The Setup (Constructor)
    def __init__(self, sensor_id, sampling_rate):
        self.sensor_id = sensor_id        # Attaching data to the object
        self.sampling_rate = sampling_rate # Attaching data to the object

    # 2. A Method (Function inside a class)
    def display_config(self):
        print(f"Sensor ID: {self.sensor_id}")
        print(f"Sampling at: {self.sampling_rate} Hz")

# --- Using the Class ---

# We create two distinct "Instances" (Objects)
temp_sensor = Sensor("TEMP_01", 10)
pressure_sensor = Sensor("PRES_99", 50)

# We call the method
temp_sensor.display_config()
```
<img width="1504" height="868" alt="image" src="https://github.com/user-attachments/assets/8d994c4b-f21e-4061-bd8e-72f2226a2905" />
<img width="1504" height="142" alt="image" src="https://github.com/user-attachments/assets/94dd0142-fcc5-4e08-8c26-0bd80208ba94" />


```python
class Motor:
    def __init__(self, motor_type, max_speed):
        self.motor_type = motor_type
        self.max_speed = max_speed
        
    def status(self):
        # We add 'self.' so Python knows to look at the object's data
        print(f"This {self.motor_type} runs at {self.max_speed} RPM.")

    def addition(self, num1, num2): # Added 'self' here too!
        x = num1 + num2
        return x

# Testing again:
my_stepper = Motor("Stepper", 1200)
my_stepper.status() 
print(f"Math test: {my_stepper.addition(5, 10)}")
```
<img width="1082" height="520" alt="image" src="https://github.com/user-attachments/assets/4eb1ffc0-29e7-4b8d-9d31-4ac1aed9248f" />
<img width="1612" height="982" alt="image" src="https://github.com/user-attachments/assets/4ef68c25-f7ef-4aa3-8618-e23be18c1ce9" />
<img width="1450" height="670" alt="image" src="https://github.com/user-attachments/assets/71467966-1b53-45de-97fc-8f05ceabecb8" />

<img width="1726" height="682" alt="image" src="https://github.com/user-attachments/assets/e489788e-a78b-48f5-9bfc-f8d8c688a42e" />

cccccccccccccccccccccccccccccccccc

# Create Object
<img width="1552" height="516" alt="image" src="https://github.com/user-attachments/assets/07554e35-b7ef-4d0b-b4ed-937eb1f5afa4" />

```python
# We use the SAME class (blueprint) to create two DIFFERENT objects
motor_a = Motor("Servo", 3000)
motor_b = Motor("Stepper", 500)

# They live in different spots in memory
motor_a.status()  # Output: This Servo runs at 3000 RPM.
motor_b.status()  # Output: This Stepper runs at 500 RPM.

# Changing one does NOT change the other
motor_a.max_speed = 4000 

print(f"Motor A speed: {motor_a.max_speed}") # 4000
print(f"Motor B speed: {motor_b.max_speed}") # 500 (Still the same!)
```

<img width="1710" height="938" alt="image" src="https://github.com/user-attachments/assets/57e48e42-ec47-4db5-8c36-369361bc1fe4" />

