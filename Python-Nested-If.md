[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-If-Statement)

Source:https://www.w3schools.com/python/python_if_nested_if.asp
<img width="1336" height="622" alt="image" src="https://github.com/user-attachments/assets/d85384ee-2e77-4556-b4ac-50b4b065e4b4" />

```python
x = 41

if x > 10:
  print("Above ten,")
  if x > 20:
    print("and also above 20!")
  else:
    print("but not above 20.")

```
<img width="1698" height="472" alt="image" src="https://github.com/user-attachments/assets/bf72871d-c55a-484e-88f6-5a4983f53bf3" />
<img width="1244" height="160" alt="image" src="https://github.com/user-attachments/assets/45a26138-5bc8-47c7-b3cb-7b865702e2ce" />
<img width="1758" height="424" alt="image" src="https://github.com/user-attachments/assets/10594479-f03d-4104-bd8d-76a99e2e87b9" />

```python
age = 25
has_license = True

if age >= 18:
  if has_license:
    print("You can drive")
  else:
    print("You need a license")
else:
  print("You are too young to drive")

```
<img width="1944" height="408" alt="image" src="https://github.com/user-attachments/assets/6ca40481-b710-4de5-a7cc-51b32bf31298" />
<img width="1646" height="416" alt="image" src="https://github.com/user-attachments/assets/7c4d7505-d487-4323-8ee7-4ee3f7ac559b" />

```python
score = 85
attendance = 90
submitted = True

if score >= 60:
  if attendance >= 80:
    if submitted:
      print("Pass with good standing")
    else:
      print("Pass but missing assignment")
  else:
    print("Pass but low attendance")
else:
  print("Fail")
```
<img width="1688" height="524" alt="image" src="https://github.com/user-attachments/assets/273aa338-b2ec-4a4e-8b2e-740ddf3c324f" />
<img width="1666" height="444" alt="image" src="https://github.com/user-attachments/assets/63710e3f-8ca0-4e3d-9ff0-0e0d657cb194" />

```python
temperature = 25
is_sunny = True

if temperature > 20:
  if is_sunny:
    print("Perfect beach weather!")
```
<img width="1764" height="354" alt="image" src="https://github.com/user-attachments/assets/aaf29f5a-a9e1-4c57-bf80-6b4579050c61" />
<img width="680" height="206" alt="image" src="https://github.com/user-attachments/assets/847a8bd3-cba2-44b2-bda8-470093dccca8" />

```python
temperature = 25
is_sunny = True

if temperature > 20 and is_sunny:
  print("Perfect beach weather!")
```
<img width="1820" height="370" alt="image" src="https://github.com/user-attachments/assets/d23324c0-3f13-42ec-8336-86a60987a52f" />
<img width="1964" height="266" alt="image" src="https://github.com/user-attachments/assets/6739d962-bf05-46a9-953c-77e267b0dae6" />
<img width="776" height="344" alt="image" src="https://github.com/user-attachments/assets/c08f0df4-2c3f-49e4-8fd4-60af2c871658" />

```python
username = "Emil"
password = "python123"
is_active = True

if username:
  if password:
    if is_active:
      print("Login successful")
    else:
      print("Account is not active")
  else:
    print("Password required")
else:
  print("Username required")
```
<img width="1676" height="652" alt="image" src="https://github.com/user-attachments/assets/f243ca4e-1a86-4ca7-a7fe-310fe383d3c7" />
<img width="640" height="200" alt="image" src="https://github.com/user-attachments/assets/8bf3dc3e-7e90-4712-8cca-18d75fad4793" />

```python
score = 92
extra_credit = 5

if score >= 90:
  if extra_credit > 0:
    print("A+ grade")
  else:
    print("A grade")
elif score >= 80:
  print("B grade")
else:
  print("C grade or below")
```
<img width="1380" height="530" alt="image" src="https://github.com/user-attachments/assets/746cfc47-b1cd-4ed7-b2cb-ca4c920a213c" />
