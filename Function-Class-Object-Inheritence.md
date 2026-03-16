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

<img width="1714" height="924" alt="image" src="https://github.com/user-attachments/assets/0220912a-f05a-402b-947f-e4f767bc3cf3" />

```python
# Our existing object
motor_a = Motor("Servo", 3000)

# Define a new function (notice it doesn't HAVE to have 'self' here)
def flash_led():
    print("LED is flashing on this specific motor unit!")

# Attach it to the OBJECT, not the class
motor_a.alarm = flash_led

# Call it
motor_a.alarm() # Output: LED is flashing on this specific motor unit!
```

<img width="1552" height="330" alt="image" src="https://github.com/user-attachments/assets/e05aa084-44a5-4bd7-a53c-9c49943427e8" />

```python
import types

def boost_speed(self):
    self.max_speed += 500
    print(f"Speed boosted to {self.max_speed}!")

# Bind the function to the specific instance
motor_a.boost = types.MethodType(boost_speed, motor_a)

motor_a.boost() # This now works and can access self.max_speed!
```

<img width="1448" height="678" alt="image" src="https://github.com/user-attachments/assets/fd9a0f59-fe27-433c-a75b-069d3e813426" />
<img width="1578" height="970" alt="image" src="https://github.com/user-attachments/assets/98f59b39-6399-4421-a839-fa4c97326501" />

<img width="1504" height="236" alt="image" src="https://github.com/user-attachments/assets/77577d8c-11d7-4686-80cf-dbfec86c519a" />

```python
# motor_a is an instance of Motor
motor_a = Motor("Servo", 3000)

# Python allows this! It creates the 'alarm' variable inside motor_a right now.
motor_a.alarm = flash_led
```

<img width="888" height="202" alt="image" src="https://github.com/user-attachments/assets/9ca93db5-e42e-4217-8ed6-af315a12115e" />

```python
motor_b = Motor("Stepper", 500)
motor_b.alarm() # CRASH!
```

<img width="1434" height="532" alt="image" src="https://github.com/user-attachments/assets/fc50eff6-f4d0-4817-8adb-61d4b71eeb11" />

```python
# The Parent (General)
class Motor:
    def __init__(self, motor_type, max_speed):
        self.motor_type = motor_type
        self.max_speed = max_speed

# The Child (Specific) - It "Inherits" from Motor
class SmartMotor(Motor):
    def alarm(self):
        print(f"ALARM: {self.motor_type} overheating!")

# Usage:
super_motor = SmartMotor("Brushless", 5000)

super_motor.status() # Works! (Inherited from Motor)
super_motor.alarm()  # Works! (Specific to SmartMotor)
```

<img width="1504" height="236" alt="image" src="https://github.com/user-attachments/assets/0156da34-1be3-4a84-8c55-8a6f073dbc1d" />

<img width="1806" height="906" alt="image" src="https://github.com/user-attachments/assets/8118e70d-fdbb-44ee-a37a-773d8852298e" />
<img width="1504" height="850" alt="image" src="https://github.com/user-attachments/assets/30e1875f-8442-46b0-83e3-994170aec1d1" />

```python
# Parent Class
class Motor:
    def __init__(self, motor_type, max_speed):
        self.motor_type = motor_type
        self.max_speed = max_speed
    
    def status(self):
        print(f"This {self.motor_type} runs at {self.max_speed} RPM.")

# Child Class (Inherits everything from Motor)
class StepperMotor(Motor):
    def move_steps(self, steps):
        print(f"Moving {steps} steps on the {self.motor_type}.")

# Creating an instance of the Child
my_stepper = StepperMotor("NEMA17", 200)

my_stepper.status()      # Inherited from Parent!
my_stepper.move_steps(50) # Unique to Child!
```
<img width="1602" height="540" alt="image" src="https://github.com/user-attachments/assets/5bb0f91b-5895-4fee-aafa-d0e7de99eb73" />

<img width="1918" height="924" alt="image" src="https://github.com/user-attachments/assets/a2a83b02-0c82-4cdc-9d08-c1244379619a" />

<img width="1528" height="428" alt="image" src="https://github.com/user-attachments/assets/023f3d27-210f-4476-8aba-21fbae65ec3d" />

```python
# 1. We create the object
my_stepper = StepperMotor("NEMA17", 200)

# 2. Behind the scenes:
# - It calls the __init__ from 'Motor' (because StepperMotor doesn't have its own yet).
# - It sets self.motor_type = "NEMA17"

# 3. When you call:
my_stepper.move_steps(50)

# 4. Inside move_steps(self, steps):
# 'self' refers to 'my_stepper'. 
# Python finds 'motor_type' attached to that same 'my_stepper' object.
```
<img width="1574" height="520" alt="image" src="https://github.com/user-attachments/assets/97fdb896-446b-44f1-b1fc-e32c1b185be5" />
ddddddddddddddddddddddddddddddd
<img width="1468" height="700" alt="image" src="https://github.com/user-attachments/assets/7dafde08-d7b0-424a-ba71-54dd474dcf12" />

```python

# --- THE PARENT (The General Template) ---
class Device:
    def __init__(self, brand):
        self.brand = brand
        self.status = "OFF"

    def power_on(self):
        self.status = "ON"
        print(f"{self.brand} device is now powered ON.")

# --- THE CHILD (The Specific Version) ---
# Notice (Device) in the brackets below
class Fan(Device):
    def spin(self):
        if self.status == "ON":
            print("The fan blades are spinning!")
        else:
            print("Cannot spin. Power is OFF.")

# --- TESTING IT ---
my_fan = Fan("Dyson")

# Even though 'Fan' doesn't have 'power_on' written inside it,
# it STOLE (inherited) it from 'Device'.
my_fan.power_on() 
my_fan.spin()
```

<img width="1504" height="764" alt="image" src="https://github.com/user-attachments/assets/49545524-e616-44c9-a021-a624ee23fd19" />


```python
class Motor:
    def __init__(self, voltage):
        self.voltage = voltage

class Stepper(Motor):
    def __init__(self, voltage, step_angle):
        # 'super()' goes to the Parent (Motor) and runs its __init__
        super().__init__(voltage) 
        
        # Then we add the new stuff specific to the Stepper
        self.step_angle = step_angle

# Now this object has BOTH attributes
my_stepper = Stepper(12, 1.8)
print(f"Voltage: {my_stepper.voltage}V, Angle: {my_stepper.step_angle}°")
```

<img width="1570" height="466" alt="image" src="https://github.com/user-attachments/assets/f5284faa-4fd7-40a2-a3b3-e20fc4ab1929" />

<img width="1564" height="688" alt="image" src="https://github.com/user-attachments/assets/753d3123-0a05-41ca-8e29-906ec5c2d39f" />
<img width="1526" height="620" alt="image" src="https://github.com/user-attachments/assets/1145b54d-f260-456c-ae19-2f9d8bf05fe7" />
<img width="872" height="226" alt="image" src="https://github.com/user-attachments/assets/2d794bb1-e374-490a-9197-7f8fee1544d7" />

```python
def spin(self):
    if self.status == "ON":  # <--- WHERE DID STATUS COME FROM?
        print("The fan blades are spinning!")
```

<img width="1568" height="404" alt="image" src="https://github.com/user-attachments/assets/bbb46e72-eb28-4c40-88a1-c50bd0ef467e" />
<img width="1644" height="662" alt="image" src="https://github.com/user-attachments/assets/56adff4d-a319-4da7-a565-cfd265017ca8" />
<img width="1668" height="706" alt="image" src="https://github.com/user-attachments/assets/d521c806-398f-412e-a3f1-a9fc9db28f0f" />

```python
my_fan = Fan("Dyson")  # Status is "OFF" because it used the Parent's __init__
my_fan.power_on()      # <--- CALLING THE PARENT'S METHOD HERE
my_fan.spin()          # Now this works because status is "ON"
```

<img width="1544" height="508" alt="image" src="https://github.com/user-attachments/assets/cf70619c-dbb2-4ca0-bac5-14262aef45e1" />

```python
class Fan(Device):
    def spin(self):
        # We call the Parent's method right here!
        self.power_on() 
        print("The fan is now spinning automatically.")

# Now, the user doesn't have to call power_on manually
my_fan = Fan("Dyson")
my_fan.spin() # This one line turns it on AND spins it.
```

<img width="1586" height="834" alt="image" src="https://github.com/user-attachments/assets/c9b259bb-76e2-4f14-adb2-652b3ce26518" />

<img width="1476" height="202" alt="image" src="https://github.com/user-attachments/assets/cb4dcfde-824b-4e89-a2fa-0ac1b48f466c" />
<img width="1506" height="840" alt="image" src="https://github.com/user-attachments/assets/d917c246-d69f-46aa-aa6d-dcb4ddf94840" />

```python
class Device:
    def __init__(self, brand):
        self.brand = brand
        self.status = "OFF"

    def power_on(self):
        self.status = "ON"
        print(f"System: {self.brand} is now drawing power.")

class Fan(Device):
    def spin(self):
        # Instead of checking 'if', we just call the Parent's logic
        self.power_on() 
        print("The fan blades are spinning!")

# Testing the "Auto-Power"
my_fan = Fan("Dyson")
my_fan.spin()

```

<img width="1430" height="938" alt="image" src="https://github.com/user-attachments/assets/2bc3e934-9a38-4519-9f10-064ba430593a" />

```python
class Fan(Device):
    def spin(self):
        super().power_on() # Specifically tells Python: "Go to the Parent and run power_on"
        print("The fan blades are spinning!")
```
<img width="1536" height="402" alt="image" src="https://github.com/user-attachments/assets/93f458bb-01bf-40cd-ac2d-d3b8bc777412" />


# Source: https://www.w3schools.com/python/python_inheritance.asp

<img width="1808" height="470" alt="image" src="https://github.com/user-attachments/assets/26303cfc-d3f2-484a-8fe5-ca087be8d0c0" />

```python
class Person:
  def __init__(self, fname, lname):
    self.firstname = fname
    self.lastname = lname

  def printname(self):
    print(self.firstname, self.lastname)

#Use the Person class to create an object, and then execute the printname method:

x = Person("John", "Doe")
x.printname()
```

<img width="1908" height="522" alt="image" src="https://github.com/user-attachments/assets/98cda7f3-5259-4f5e-b208-c951b24de87e" />

```python
class Student(Person):
  pass
```

<img width="1786" height="540" alt="image" src="https://github.com/user-attachments/assets/27bbbb93-636a-4cbd-88ba-9cf70574c809" />

```python
x = Student("Mike", "Olsen")
x.printname()
```

# [Practice](https://github.com/igheyas/PythonTutorial/wiki/class_practice)



<img width="1728" height="956" alt="image" src="https://github.com/user-attachments/assets/7de71c74-dfa0-4880-bb9b-11c08cdde2ee" />
<img width="1554" height="564" alt="image" src="https://github.com/user-attachments/assets/2a122a61-3e1d-455b-8975-04d61b1f6feb" />

```python
class Parent:
    def __init__(self, txt):
        self.message = txt

class Child(Parent):
    pass # No __init__ here!

x = Child("Hello!") # This works perfectly because it defaults to Parent's __init__

```

<img width="1640" height="354" alt="image" src="https://github.com/user-attachments/assets/ca2d85ca-a605-4901-9c32-71d0a26c873b" />

```python
class Component:
    def __init__(self, part_number):
        self.part_number = part_number

class Resistor(Component):
    def __init__(self, part_number, resistance_value):
        # 1. Let the Parent handle the part number
        super().__init__(part_number) 
        
        # 2. Let the Child handle the specific resistance
        self.resistance_value = resistance_value

r1 = Resistor("RES-101", 1000)
print(r1.part_number)      # Works because of super()
print(r1.resistance_value) # Works because of Child's __init__
```

<img width="1542" height="794" alt="image" src="https://github.com/user-attachments/assets/740ab40d-6fac-4959-91e1-54ae65e77106" />
<img width="1448" height="216" alt="image" src="https://github.com/user-attachments/assets/ea8d18dc-4e23-4b09-bb93-0d46c404e9a3" />
<img width="1812" height="852" alt="image" src="https://github.com/user-attachments/assets/857e049e-a14b-47f4-b9a8-99f19386faf1" />
<img width="1490" height="328" alt="image" src="https://github.com/user-attachments/assets/11249bcf-6f0e-4616-9e9a-12ca2ee8c75c" />

```python
# --- THE PARENT (Handles the connection basics) ---
class SerialDevice:
    def __init__(self, port, baud_rate):
        self.port = port
        self.baud_rate = baud_rate
        self.is_open = False

    def connect(self):
        self.is_open = True
        print(f"Connected to {self.port} at {self.baud_rate} bps.")

# --- CHILD 1: A GPS Module ---
# It doesn't need a new __init__ because port/baud are enough.
class GPSModule(SerialDevice):
    def get_coordinates(self):
        if self.is_open:
            return "51.5074° N, 0.1278° W"
        return "Error: Port not open"

# --- CHILD 2: A Power Meter ---
# It also uses the Parent's __init__ but has different logic.
class PowerMeter(SerialDevice):
    def read_voltage(self):
        if self.is_open:
            return 230.5
        return 0.0

# --- TESTING ---
# Notice we still pass (port, baud) because it uses the Parent's __init__
my_gps = GPSModule("/dev/ttyUSB0", 9600)
my_meter = PowerMeter("COM3", 115200)

my_gps.connect()
print(f"GPS Location: {my_gps.get_coordinates()}")

my_meter.connect()
print(f"Voltage: {my_meter.read_voltage()}V")
```

<img width="1542" height="454" alt="image" src="https://github.com/user-attachments/assets/ff13f0c8-b468-489d-bce1-88b4c81ba82d" />

<img width="1318" height="226" alt="image" src="https://github.com/user-attachments/assets/b3fb8b57-634e-4d7d-b32a-73193e9d293a" />

```python
class Parent:
  def __init__(self, txt):
    self.message = txt

  def printmessage(self):
    print(self.message)

class Child(Parent):
  def __init__(self, txt):
    super().__init__(txt)

x = Child("Hello, and welcome!")

x.printmessage()

```

<img width="1636" height="828" alt="image" src="https://github.com/user-attachments/assets/8219c386-6c26-4cad-92ca-b150fea53ceb" />

