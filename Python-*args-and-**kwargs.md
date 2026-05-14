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
