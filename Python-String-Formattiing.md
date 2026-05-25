Source: https://www.w3schools.com/python/python_string_formatting.asp
<img width="1664" height="642" alt="image" src="https://github.com/user-attachments/assets/0ecefe29-9e4b-4668-879c-2d09701ec7b4" />

# F-Strings
<img width="1442" height="620" alt="image" src="https://github.com/user-attachments/assets/129fbc71-645c-49b2-ba98-0df86cae6dca" />
<img width="1706" height="288" alt="image" src="https://github.com/user-attachments/assets/f30a66ff-1cc7-4775-bfa3-3628677455d7" />

# Placeholders and Modifiers
<img width="1868" height="554" alt="image" src="https://github.com/user-attachments/assets/0ca0ca0f-20bc-47ef-8834-4175013549f9" />

```python
price = 59
txt = f"The price is {price} dollars"
print(txt)

```

<img width="1668" height="326" alt="image" src="https://github.com/user-attachments/assets/be858163-f479-43f0-a429-4acc920ca5af" />

<img width="1864" height="518" alt="image" src="https://github.com/user-attachments/assets/0d8987bf-7a4c-41ca-a481-5a08bcd4d7ba" />

```python
price = 59
txt = f"The price is {price:.2f} dollars"
print(txt)
```
<img width="1746" height="268" alt="image" src="https://github.com/user-attachments/assets/f0f54550-79e7-4a55-8bc3-be2eba9ed801" />

<img width="1312" height="366" alt="image" src="https://github.com/user-attachments/assets/8b897d58-ee2f-4249-8206-b076ece6c7e9" />

```python
txt = f"The price is {95:.2f} dollars"
print(txt)

```
<img width="1750" height="204" alt="image" src="https://github.com/user-attachments/assets/00d7560e-20d1-41fc-902d-0915f1b4d37b" />

# Perform Operations in F-Strings
<img width="1346" height="606" alt="image" src="https://github.com/user-attachments/assets/e3d06414-08df-464c-a5dd-0de6e81a6343" />

```python
txt = f"The price is {20 * 59} dollars"
print(txt)
```
<img width="1798" height="274" alt="image" src="https://github.com/user-attachments/assets/c981297f-0ed7-4219-995c-aebd0ac18275" />
<img width="1026" height="416" alt="image" src="https://github.com/user-attachments/assets/4764516a-4b79-46e7-beee-c8c0c25b10db" />

```python
price = 59
tax = 0.25
txt = f"The price is {price + (price * tax)} dollars"
print(txt)
```
<img width="2016" height="316" alt="image" src="https://github.com/user-attachments/assets/9b977576-8f99-4890-b7e2-c7fd1ea9fdd9" />

<img width="1350" height="400" alt="image" src="https://github.com/user-attachments/assets/13a258ff-0a2c-432a-ab28-fe05884d60a1" />

```python
price = 49
txt = f"It is very {'Expensive' if price>50 else 'Cheap'}"

print(txt)
```
<img width="1564" height="350" alt="image" src="https://github.com/user-attachments/assets/eb569576-271b-4734-b05f-f7893eda150e" />

# Execute Functions in F-Strings
<img width="1440" height="480" alt="image" src="https://github.com/user-attachments/assets/ccb38957-b3ab-41ea-870e-ef64392dcf65" />

```python
fruit = "apples"
txt = f"I love {fruit.upper()}"
print(txt)
```
<img width="1530" height="234" alt="image" src="https://github.com/user-attachments/assets/5542c0bf-2c4c-4ccf-ab4a-4e7ff94b0e15" />

<img width="1830" height="392" alt="image" src="https://github.com/user-attachments/assets/fb0f337a-28c6-4a29-aa68-82daf8088548" />

```python
def myconverter(x):
  return x * 0.3048

txt = f"The plane is flying at a {myconverter(30000)} meter altitude"
print(txt)
```
<img width="1244" height="316" alt="image" src="https://github.com/user-attachments/assets/1582b568-949e-44ac-b487-d191e7d32c48" />

# More Modifiers
<img width="1872" height="662" alt="image" src="https://github.com/user-attachments/assets/ba49d58a-7ba4-4924-8551-0a1e3fedc703" />

```python
price = 59000
txt = f"The price is {price:,} dollars"
print(txt)
```

<img width="774" height="244" alt="image" src="https://github.com/user-attachments/assets/057b3f82-13f8-402e-8696-0fb67553715b" />
<img width="1896" height="1146" alt="image" src="https://github.com/user-attachments/assets/dfe5acfa-be04-4d54-9442-c73b76845d4e" />
<img width="1792" height="1238" alt="image" src="https://github.com/user-attachments/assets/441c5e0c-0b04-4c36-b6b5-884227608705" />
<img width="1000" height="196" alt="image" src="https://github.com/user-attachments/assets/c805a114-7303-4ad0-b87f-4e53b4c350c3" />

# Operator: ":<"

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use "<" to left-align the value:

txt = f"We have {49:<8} chickens."
print(txt)

```
<img width="1764" height="388" alt="image" src="https://github.com/user-attachments/assets/d71ce5ed-41b0-4bfa-b440-ea7dde19a068" />
<img width="1894" height="612" alt="image" src="https://github.com/user-attachments/assets/001cc1ff-d6be-4cce-bf6d-ffc177e185c8" />
<img width="1566" height="972" alt="image" src="https://github.com/user-attachments/assets/0ac2e4d0-df56-4da7-bc64-2ac1936c2614" />
<img width="830" height="1224" alt="image" src="https://github.com/user-attachments/assets/d9cc8408-5329-474d-9c30-68dc9437e021" />
<img width="820" height="534" alt="image" src="https://github.com/user-attachments/assets/87642863-2899-4efe-9636-b4880398d4d8" />
<img width="1368" height="986" alt="image" src="https://github.com/user-attachments/assets/5378828c-0d9f-4672-8823-5243714fd852" />
