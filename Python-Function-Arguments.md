Source:https://www.w3schools.com/python/python_arguments.asp
<img width="1832" height="738" alt="image" src="https://github.com/user-attachments/assets/3c076d2e-9d00-4021-a6f5-8c6d9e353a36" />

```python
def my_function(fname):
  print(fname + " Refsnes")

my_function("Emil")
my_function("Tobias")
my_function("Linus")
```
<img width="760" height="376" alt="image" src="https://github.com/user-attachments/assets/e1800889-2f3a-4053-ac33-f7b38ad8f0e5" />

# Parameters Vs Arguments
<img width="1474" height="630" alt="image" src="https://github.com/user-attachments/assets/453596ab-0127-4d52-9638-2a0361338ab1" />

```python
def my_function(name): # name is a parameter
  print("Hello", name)

my_function("Emil") # "Emil" is an argument
```
<img width="996" height="258" alt="image" src="https://github.com/user-attachments/assets/f818ab67-bd74-4faa-a7c0-1896d0ca1fab" />

# Number of Arguments
<img width="1166" height="444" alt="image" src="https://github.com/user-attachments/assets/8373b699-3424-468d-9548-abd1ba947bae" />

```python
def my_function(fname, lname):
  print(fname + " " + lname)

my_function("Emil", "Refsnes")
```
<img width="774" height="232" alt="image" src="https://github.com/user-attachments/assets/9529a7c5-d693-43a7-befe-38b31925e9e1" />
<img width="1244" height="296" alt="image" src="https://github.com/user-attachments/assets/fd7a8375-aed1-4b7f-a721-2b4ff42623dc" />
<img width="1342" height="506" alt="image" src="https://github.com/user-attachments/assets/e848628b-1fe2-4659-a553-4ecd13bc7258" />

# Default Parameter Values
<img width="1508" height="330" alt="image" src="https://github.com/user-attachments/assets/896c1a73-5b0b-49c1-9697-9a49ff33019b" />

```python
def my_function(name = "friend"):
  print("Hello", name)

my_function("Emil")
my_function("Tobias")
my_function()
my_function("Linus")
```
<img width="892" height="436" alt="image" src="https://github.com/user-attachments/assets/f0febd7a-15d2-4761-b047-6122f1eae8d2" />
<img width="592" height="184" alt="image" src="https://github.com/user-attachments/assets/366601f7-e4e7-42ae-b55e-465b914d8393" />

```python
def my_function(country = "Norway"):
  print("I am from", country)

my_function("Sweden")
my_function("India")
my_function()
my_function("Brazil")
```
<img width="776" height="456" alt="image" src="https://github.com/user-attachments/assets/0f0433a7-9ce0-49ac-9e41-1e2b1753a7c1" />
