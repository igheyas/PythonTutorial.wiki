Source: https://www.w3schools.com/python/python_user_input.asp
<img width="1546" height="784" alt="image" src="https://github.com/user-attachments/assets/6715dc25-dbbc-40dc-9e43-2a5dfb2a4196" />

```python
print("Enter your name:")
name = input()
print(f"Hello {name}")
```
<img width="1630" height="442" alt="image" src="https://github.com/user-attachments/assets/2a02f9ee-1340-40cb-aed1-bf8a30a315e7" />
<img width="460" height="222" alt="image" src="https://github.com/user-attachments/assets/c8c71ede-6995-4734-ab7d-35df7aa8cfa4" />
<img width="1398" height="160" alt="image" src="https://github.com/user-attachments/assets/baa136c6-de84-44ff-9175-477f20768cc4" />

# Using prompt
<img width="1880" height="400" alt="image" src="https://github.com/user-attachments/assets/ef3bd098-2517-4c9e-b8a0-8e0ea035af1a" />

```python
name = input("Enter your name:")
print(f"Hello {name}")
```
<img width="1690" height="336" alt="image" src="https://github.com/user-attachments/assets/b1c43f84-4d36-460a-b96f-5673151c061d" />
<img width="978" height="612" alt="image" src="https://github.com/user-attachments/assets/d2cc7064-d227-4f0a-87bc-79edfed5053c" />

# Multiple Inputs
<img width="1648" height="372" alt="image" src="https://github.com/user-attachments/assets/6c236df8-887e-41ec-880b-beafaee90ff6" />

```python
name = input("Enter your name:")
print(f"Hello {name}")
fav1 = input("What is your favorite animal:")
fav2 = input("What is your favorite color:")
fav3 = input("What is your favorite number:")
print(f"Do you want a {fav2} {fav1} with {fav3} legs?")
```
<img width="2036" height="370" alt="image" src="https://github.com/user-attachments/assets/134af7e0-15ec-48c1-8cfb-faf559fccb6a" />
<img width="682" height="358" alt="image" src="https://github.com/user-attachments/assets/7828d3f4-970f-41e4-983a-fb1d362e2f26" />
<img width="1136" height="554" alt="image" src="https://github.com/user-attachments/assets/e9a946f4-ec45-4575-8dab-cebe9a15c9b2" />

# Input Number
<img width="1964" height="664" alt="image" src="https://github.com/user-attachments/assets/a66ff34d-14e1-4828-b1c9-3769ede6d0ee" />

```python
x = input("Enter a number:")

#find the square root of the number:
y = math.sqrt(float(x))

print(f"The square root of {x} is {y}")
```
<img width="1734" height="428" alt="image" src="https://github.com/user-attachments/assets/ab930384-56de-4930-bdc0-78caa242bfd5" />
<img width="1072" height="514" alt="image" src="https://github.com/user-attachments/assets/93f3e92e-8b5a-4211-b5b9-666e4f9a94d5" />

# Validate Input
<img width="2046" height="662" alt="image" src="https://github.com/user-attachments/assets/217e0bcd-b08e-471a-91e6-463161ab9f2c" />

```python
y = True
while y == True:
  x = input("Enter a number:")
  try:
    x = float(x);
    y = False
  except:
    print("Wrong input, please try again.")

print("Thank you!")
```
<img width="1990" height="614" alt="image" src="https://github.com/user-attachments/assets/fe427fa1-5057-41e2-92d0-5a90df3e52ae" />
<img width="1808" height="672" alt="image" src="https://github.com/user-attachments/assets/a3adb878-50b3-4153-9e1f-98f67558aaa6" />
<img width="1734" height="972" alt="image" src="https://github.com/user-attachments/assets/c51306b3-870b-4625-88ed-baf662199023" />
<img width="1730" height="680" alt="image" src="https://github.com/user-attachments/assets/0f0ff443-2d58-4019-bcc5-62b8f30a882d" />
<img width="1724" height="1142" alt="image" src="https://github.com/user-attachments/assets/9df44465-1e3a-4310-a927-f011a889173e" />
<img width="1940" height="1232" alt="image" src="https://github.com/user-attachments/assets/3e4899b2-fa67-45c6-9106-1bc8f94b79ff" />
<img width="1660" height="556" alt="image" src="https://github.com/user-attachments/assets/1749f37e-77b8-45b7-b574-990c931df46d" />
<img width="1568" height="424" alt="image" src="https://github.com/user-attachments/assets/4a1b5b70-1479-4b9e-9f77-fc20efbfc914" />
<img width="1740" height="848" alt="image" src="https://github.com/user-attachments/assets/c3fdcd6b-8224-4067-b4a8-3a421c03d399" />
<img width="1904" height="982" alt="image" src="https://github.com/user-attachments/assets/15a739b1-3fb2-4311-8c90-84258a9ab0d2" />
<img width="1756" height="1026" alt="image" src="https://github.com/user-attachments/assets/73373f31-8ef7-49fe-be2c-e9899825d307" />
<img width="1542" height="238" alt="image" src="https://github.com/user-attachments/assets/428fc10b-ed0f-497c-beac-ba5296cccdaa" />
