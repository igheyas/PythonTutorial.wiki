source:https://www.w3schools.com/python/python_args_kwargs.asp
<img width="1732" height="726" alt="image" src="https://github.com/user-attachments/assets/dda84538-3bc4-415e-bfa9-3fcdfd1c4c16" />

# Arbitrary Arguments:* args
<img width="1886" height="568" alt="image" src="https://github.com/user-attachments/assets/dcf6a61b-cc69-4f16-8fe9-74c4727309f0" />

```python
def my_function(*kids):
  print("The youngest child is " + kids[2])

my_function("Emil", "Tobias", "Linus")
```
<img width="1004" height="262" alt="image" src="https://github.com/user-attachments/assets/8b0ee953-4cca-4140-8d3f-33519dd16a5b" />
<img width="1384" height="188" alt="image" src="https://github.com/user-attachments/assets/224dccaa-ef64-4082-89a6-11c87dcc0eb7" />
<img width="1652" height="542" alt="image" src="https://github.com/user-attachments/assets/817593ec-1920-4383-922c-1ff2809969ed" />

```python
def my_function(*args):
  print("Type:", type(args))
  print("First argument:", args[0])
  print("Second argument:", args[1])
  print("All arguments:", args)

my_function("Emil", "Tobias", "Linus")
```
<img width="978" height="452" alt="image" src="https://github.com/user-attachments/assets/098345e7-7b9d-483d-bc7b-86df63ec3015" />

# Using *args with Regular Arguments
<img width="1206" height="540" alt="image" src="https://github.com/user-attachments/assets/30c27032-e4ae-4212-9837-847a3be6de5d" />

```python
def my_function(greeting, *names):
  for name in names:
    print(greeting, name)

my_function("Hello", "Emil", "Tobias", "Linus")

```
<img width="826" height="312" alt="image" src="https://github.com/user-attachments/assets/c50b8459-0823-41b3-bf72-601c35a96399" />
<img width="1568" height="164" alt="image" src="https://github.com/user-attachments/assets/76e28a35-7585-427f-a245-4ea05f41c29d" />
<img width="1560" height="754" alt="image" src="https://github.com/user-attachments/assets/6d4b72df-87f1-44ea-b25c-a0b68803d61a" />
<img width="1334" height="872" alt="image" src="https://github.com/user-attachments/assets/571d10ff-2a68-48fc-898c-2abf7b98d169" />
<img width="1730" height="738" alt="image" src="https://github.com/user-attachments/assets/0b151758-85e2-4f5e-8208-7d08f11a6abd" />
<img width="1266" height="864" alt="image" src="https://github.com/user-attachments/assets/1f2eba05-59ec-4a12-8655-80db0ab17307" />
<img width="1570" height="896" alt="image" src="https://github.com/user-attachments/assets/f9204ccd-bbe4-4a68-9fca-26ec75b3f99f" />

