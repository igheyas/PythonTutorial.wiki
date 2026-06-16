Source:https://www.w3schools.com/python/python_functions.asp

[1. Python Function Arguments](https://github.com/igheyas/PythonTutorial/wiki/Python-Function-Arguments)

2. [Python *args and **kwargs](https://github.com/igheyas/PythonTutorial/wiki/Python-*args-and-**kwargs)

3. [Python Scope](https://github.com/igheyas/PythonTutorial/wiki/Python-Scope)

4. [Python Decorator](https://github.com/igheyas/PythonTutorial/wiki/Python-Decorator)

5. [Python Lambda](https://github.com/igheyas/PythonTutorial/wiki/Python-Lambda)

6.[Python Recursion](https://github.com/igheyas/PythonTutorial/wiki/Python-Recursion)

7. [Python Generator](https://github.com/igheyas/PythonTutorial/wiki/Python-Generator)

8. [Function Practice](https://github.com/igheyas/PythonTutorial/wiki/Function-Practice_new)

<img width="1484" height="902" alt="image" src="https://github.com/user-attachments/assets/8da01fa0-0254-469a-823e-574b3aae1e91" />

```python
def my_function():
  print("Hello from a function")
```
<img width="1210" height="266" alt="image" src="https://github.com/user-attachments/assets/d7e7c446-1900-46e3-a7b1-3e488c23b331" />
<img width="880" height="292" alt="image" src="https://github.com/user-attachments/assets/95635afd-6f33-4ea0-94f5-6135be3c265c" />

```python
def my_function():
  print("Hello from a function")

my_function()
```
<img width="762" height="236" alt="image" src="https://github.com/user-attachments/assets/223361fe-10fb-46db-b7c5-7c3f6a3cd640" />
<img width="756" height="230" alt="image" src="https://github.com/user-attachments/assets/8168c078-9041-490d-91ce-46c3427d1fdc" />

```python
def my_function():
  print("Hello from a function")

my_function()
my_function()
my_function()
```
<img width="836" height="376" alt="image" src="https://github.com/user-attachments/assets/f24c5b33-906f-43d2-9671-149464e921d8" />

# Function Names
<img width="1338" height="520" alt="image" src="https://github.com/user-attachments/assets/d144f411-8453-4bbf-ab8a-e773e47bf96e" />
<img width="1380" height="576" alt="image" src="https://github.com/user-attachments/assets/729309c2-098e-4fd3-9503-39a980dce566" />
# Why use Functions
<img width="1900" height="426" alt="image" src="https://github.com/user-attachments/assets/6461367a-b232-47db-87c5-271de1daaecd" />

```python
temp1 = 77
celsius1 = (temp1 - 32) * 5 / 9
print(celsius1)

temp2 = 95
celsius2 = (temp2 - 32) * 5 / 9
print(celsius2)

temp3 = 50
celsius3 = (temp3 - 32) * 5 / 9
print(celsius3)
```
<img width="1380" height="434" alt="image" src="https://github.com/user-attachments/assets/ec00f76d-5848-4473-ad93-f4b28b0e3dc9" />
<img width="812" height="270" alt="image" src="https://github.com/user-attachments/assets/544267e0-a105-4b6d-913d-754087193b62" />

```python
def fahrenheit_to_celsius(fahrenheit):
  return (fahrenheit - 32) * 5 / 9

print(fahrenheit_to_celsius(77))
print(fahrenheit_to_celsius(95))
print(fahrenheit_to_celsius(50))
```
<img width="890" height="374" alt="image" src="https://github.com/user-attachments/assets/b2719370-05a2-4bd1-ae8d-c441df92ac6a" />
<img width="1396" height="460" alt="image" src="https://github.com/user-attachments/assets/7c95588a-4363-47ca-adac-25ae5c810c1a" />

```python
def get_greeting():
  return "Hello from a function"

message = get_greeting()
print(message)
```
<img width="712" height="274" alt="image" src="https://github.com/user-attachments/assets/c57f9f34-2d0d-4b1e-8553-415dfcbc91fb" />
<img width="646" height="256" alt="image" src="https://github.com/user-attachments/assets/62dde0d4-8d1f-4875-bf09-77f8e5a08e33" />

```python
def get_greeting():
  return "Hello from a function"

print(get_greeting())
```
<img width="762" height="238" alt="image" src="https://github.com/user-attachments/assets/e494658f-c46c-4ea2-b08d-14d0470c1e82" />
<img width="1042" height="120" alt="image" src="https://github.com/user-attachments/assets/a8b65be8-4e28-48ab-95b2-e321defdd9a3" />

# The Pass Statement
<img width="1738" height="286" alt="image" src="https://github.com/user-attachments/assets/a3fa7ab0-fb21-4712-b2a1-547036989662" />

```python
def my_function():
  pass
```
<img width="1872" height="550" alt="image" src="https://github.com/user-attachments/assets/00bc10e2-1f63-47e5-b5c8-423cbd3cb24b" />
<img width="1566" height="144" alt="image" src="https://github.com/user-attachments/assets/3dedc784-1d7e-43aa-ad38-9d821cc595d3" />
