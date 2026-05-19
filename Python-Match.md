Source: https://www.w3schools.com/python/python_match.asp
<img width="1520" height="886" alt="image" src="https://github.com/user-attachments/assets/ff24d384-1fe4-4876-bdf5-d2a3611abb94" />
<img width="1392" height="948" alt="image" src="https://github.com/user-attachments/assets/dead3d56-2cfa-4b01-aacc-a3bb003ecf8d" />

```python

day = 4
match day:
  case 1:
    print("Monday")
  case 2:
    print("Tuesday")
  case 3:
    print("Wednesday")
  case 4:
    print("Thursday")
  case 5:
    print("Friday")
  case 6:
    print("Saturday")
  case 7:
    print("Sunday")

```
<img width="730" height="676" alt="image" src="https://github.com/user-attachments/assets/7fef3f95-300e-429f-aae5-725010d9dad5" />

# Default Value
<img width="1952" height="398" alt="image" src="https://github.com/user-attachments/assets/baea13f2-889b-4756-baa3-990c4ba56379" />

```python
day = 4
match day:
  case 6:
    print("Today is Saturday")
  case 7:
    print("Today is Sunday")
  case _:
    print("Looking forward to the Weekend")
```
<img width="808" height="438" alt="image" src="https://github.com/user-attachments/assets/8036f071-931f-4df2-9418-83cf4a2f79d6" />
<img width="1806" height="192" alt="image" src="https://github.com/user-attachments/assets/d008782d-2b4b-4d9a-8dbc-561478f6a630" />

# Combine Values
<img width="1824" height="332" alt="image" src="https://github.com/user-attachments/assets/9f4fbf96-cb5c-4c2e-81ff-05c7fe4140cb" />

```python
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5:
    print("Today is a weekday")
  case 6 | 7:
    print("I love weekends!")
```
<img width="628" height="340" alt="image" src="https://github.com/user-attachments/assets/c94d7d14-5ddb-4b28-b1b4-fbd23bdd54ba" />

# If Statements as Guards
<img width="1536" height="378" alt="image" src="https://github.com/user-attachments/assets/b56f1290-284b-4b22-9b4d-b9af5eab2581" />

```python
month = 5
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5 if month == 4:
    print("A weekday in April")
  case 1 | 2 | 3 | 4 | 5 if month == 5:
    print("A weekday in May")
  case _:
    print("No match")
```
<img width="928" height="434" alt="image" src="https://github.com/user-attachments/assets/6fb4d8e4-ff61-4bc5-8a7c-c29d9efb4f5f" />

# Learning
## Teacher G
<img width="1964" height="966" alt="image" src="https://github.com/user-attachments/assets/a4618964-7e50-4a96-b337-019fa868dff4" />

```python
command = "left"

if command == "up":
    print("Moving north")
elif command == "down":
    print("Moving south")
elif command == "left":
    print("Moving west")
else:
    print("Unknown command")

```

<img width="772" height="490" alt="image" src="https://github.com/user-attachments/assets/2c249751-d4cc-4efb-bee5-d746bde33e10" />

<img width="724" height="164" alt="image" src="https://github.com/user-attachments/assets/db576183-4c30-4780-8756-56e14ca01b4c" />

```python
command = "left"

match command:
    case "up":
        print("Moving north")
    case "down":
        print("Moving south")
    case "left":
        print("Moving west")
    case _:  # The underscore means "anything else" (like the final else)
        print("Unknown command")
```
<img width="1300" height="482" alt="image" src="https://github.com/user-attachments/assets/f8ee8d3b-fc84-4a4d-b951-dbfd1acfa77c" />
<img width="1768" height="516" alt="image" src="https://github.com/user-attachments/assets/46bbb935-e749-4732-b9e8-9417a27ac1f9" />

```python
day = "Saturday"

match day:
    case "Monday" | "Tuesday" | "Wednesday" | "Thursday" | "Friday":
        print("Time to work! 💼")
    case "Saturday" | "Sunday":
        print("Weekend baby! 🎉")
```
<img width="1086" height="346" alt="image" src="https://github.com/user-attachments/assets/abbf9db5-af31-4c82-8500-4a5cc69ba776" />
<img width="1726" height="412" alt="image" src="https://github.com/user-attachments/assets/3c44a887-fbe0-423e-8ecd-484440ae24b2" />

```python
# Try changing this to ["move", "left"] or ["quit"]
action = ["move", "up"] 

match action:
    # Matches an empty list
    case []:
        print("No action provided.")
        
    # Matches a list with exactly one item: "quit"
    case ["quit"]:
        print("Goodbye!")
        
    # Matches a list with two items, where the first item MUST be "move"
    # Python automatically assigns the second item to the variable 'direction'!
    case ["move", direction]:
        print(f"Moving in direction: {direction}")
        
    case _:
        print("Command format not recognized.")
```
<img width="1422" height="760" alt="image" src="https://github.com/user-attachments/assets/3ebaaaa9-5c0c-4685-a1b8-32792b3eda9e" />
<img width="1636" height="432" alt="image" src="https://github.com/user-attachments/assets/098e9c8e-3711-42cd-b3ce-95eac1e90237" />

```python
match action:
    case ["move", direction] if direction in ["up", "down", "left", "right"]:
        print(f"Moving safely to the {direction}")
        
    case ["move", direction]:
        print(f"Danger! You cannot move to '{direction}'!")
```
<img width="1758" height="164" alt="image" src="https://github.com/user-attachments/assets/bda44dc1-68f2-428f-ad23-d96cabb1e50d" />
<img width="2058" height="892" alt="image" src="https://github.com/user-attachments/assets/f6076ff8-5c52-4455-8a44-96a5fc025269" />
<img width="1750" height="966" alt="image" src="https://github.com/user-attachments/assets/c33254e7-e645-4bc1-b9c4-940ac663e954" />
<img width="1620" height="216" alt="image" src="https://github.com/user-attachments/assets/85c26593-84b2-43b6-9e8a-1a48fcbf561a" />

```python
direction = "left"

# Checks if "left" is one of the strings inside the brackets
if direction in ["up", "down", "left", "right"]:
    print("This is a valid direction!")
else:
    print("Invalid direction!")
```
<img width="1418" height="218" alt="image" src="https://github.com/user-attachments/assets/85610ed4-4edb-48bd-bbed-df4ce20d95af" />

```python
email = "support@company.com"

# Checks if the text "@" exists anywhere inside the email string
if "@" in email:
    print("Looks like a valid email address.")
```
<img width="1806" height="270" alt="image" src="https://github.com/user-attachments/assets/240f40b7-efef-4352-a93f-b44d81101378" />

```python
banned_users = ["troll123", "spammer99"]
current_user = "happy_coder"

if current_user not in banned_users:
    print("Access granted! Welcome to the forum.")
```
<img width="934" height="290" alt="image" src="https://github.com/user-attachments/assets/40070ee9-ba88-4560-b8f7-92f7633a1bef" />
<img width="1762" height="926" alt="image" src="https://github.com/user-attachments/assets/62800f02-0fa2-49f1-b820-0610755f0d8a" />
