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

# Keyword Arguments
<img width="1054" height="454" alt="image" src="https://github.com/user-attachments/assets/f47e32de-49b8-4abf-8b20-2ea5ad18a329" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(animal = "dog", name = "Buddy")
```
<img width="884" height="300" alt="image" src="https://github.com/user-attachments/assets/99ed84d6-622a-4d15-8d09-482382acf670" />
<img width="1170" height="272" alt="image" src="https://github.com/user-attachments/assets/e0bc17e2-c2b8-40fa-9b2e-9bfd1b258fcb" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(name = "Buddy", animal = "dog")
```
<img width="820" height="298" alt="image" src="https://github.com/user-attachments/assets/4d5ce4a3-fe5d-453a-9cc1-8e7baf799f7e" />
<img width="1460" height="256" alt="image" src="https://github.com/user-attachments/assets/f1d12ceb-2802-406e-ba0a-408700cbdf17" />

# Positional Arguments
<img width="1646" height="454" alt="image" src="https://github.com/user-attachments/assets/d2525734-a664-424c-ab08-b8aad30c4de9" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("dog", "Buddy")
```
<img width="992" height="306" alt="image" src="https://github.com/user-attachments/assets/494d6517-124b-4e58-b572-8e888072d5e4" />
<img width="976" height="364" alt="image" src="https://github.com/user-attachments/assets/d11724eb-33e7-4cb2-873c-66c632d7465a" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("Buddy", "dog")
```
<img width="872" height="322" alt="image" src="https://github.com/user-attachments/assets/59fd43ac-a89e-4934-ac9f-7ad9b14deab4" />

# Mixing Positional and Keyword Arguments
<img width="1538" height="454" alt="image" src="https://github.com/user-attachments/assets/f1c5e659-496e-435a-8c11-bd26f3af2ef7" />

```python
def my_function(animal, name, age):
  print("I have a", age, "year old", animal, "named", name)

my_function("dog", name = "Buddy", age = 5)
```
<img width="1214" height="256" alt="image" src="https://github.com/user-attachments/assets/9bd23b7f-b15c-4e08-b8b9-4ae0a6e46caf" />
