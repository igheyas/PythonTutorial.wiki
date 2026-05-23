Source: https://www.w3schools.com/python/python_range.asp
<img width="1908" height="1106" alt="image" src="https://github.com/user-attachments/assets/4d71ca3f-5208-4052-b524-0c6a8306a735" />
<img width="1948" height="920" alt="image" src="https://github.com/user-attachments/assets/52b4407a-2c14-4908-9693-bdc610a11502" />

```python
x = range(10)

#display x:
print(x)

#convert to list to display the content of x:
print(list(x))

```
<img width="1978" height="392" alt="image" src="https://github.com/user-attachments/assets/5b9afef4-6031-4335-8f6d-1cded90ea3de" />

# Call range() With Two Arguments
<img width="1910" height="850" alt="image" src="https://github.com/user-attachments/assets/f2df0d9e-6943-4770-a838-1fbb335e0853" />

```python
x = range(3, 10)

#display x:
print(x)

#convert to list to display the content of x:
print(list(x))

```
<img width="1682" height="314" alt="image" src="https://github.com/user-attachments/assets/78d74204-79c2-4df4-a4d4-e3ba3666ce37" />

# Call range() With Three Arguments
<img width="1962" height="868" alt="image" src="https://github.com/user-attachments/assets/27255533-a6ed-4132-b188-e4f2173f0a73" />

```python
x = range(3, 10, 2)

#display x:
print(x)

#convert to list to display the content of x:
print(list(x))

```
<img width="1654" height="432" alt="image" src="https://github.com/user-attachments/assets/c49ee784-3983-4ca3-9496-64ef6b7f4abd" />

# Using Ranges
<img width="1294" height="720" alt="image" src="https://github.com/user-attachments/assets/423c1560-bda5-45be-a67c-5d7c68d93019" />

```python
for x in range(10):
  print(x) 
```
<img width="1864" height="708" alt="image" src="https://github.com/user-attachments/assets/4a98c17f-446b-4756-95a1-7b70a1203651" />

# Using List to Display Ranges
<img width="1908" height="560" alt="image" src="https://github.com/user-attachments/assets/c5655507-a556-4a07-a4d2-3fcab12502d0" />

```python
print(list(range(5)))
print(list(range(1, 6)))
print(list(range(5, 20, 3)))

```
<img width="1782" height="398" alt="image" src="https://github.com/user-attachments/assets/968cc0d6-2003-4a64-b4f9-d88d10651066" />

# Slicing Ranges
<img width="1200" height="458" alt="image" src="https://github.com/user-attachments/assets/3cb4e224-63e0-4de7-bd02-5b8b4b1c2c5e" />

```python
r = range(10)
print(r[2])
print(r[:3])
```
<img width="1434" height="278" alt="image" src="https://github.com/user-attachments/assets/7bb4d194-eab9-42c4-b2a3-c04a1b6ea6d1" />
<img width="1700" height="796" alt="image" src="https://github.com/user-attachments/assets/af44be47-ca75-4b8b-9046-2b9d70bda3eb" />
<img width="1534" height="974" alt="image" src="https://github.com/user-attachments/assets/a4a8181a-ca66-4ef5-9e97-1726cc04e04b" />
<img width="1594" height="1058" alt="image" src="https://github.com/user-attachments/assets/f93def0a-5005-4f28-a24a-bdefa38d8f65" />
<img width="1130" height="682" alt="image" src="https://github.com/user-attachments/assets/dbdbfc44-f3fb-4c3e-b953-d2d57d6cf6fb" />
<img width="1148" height="966" alt="image" src="https://github.com/user-attachments/assets/6dd42631-3a98-40ae-b0f5-1f1d64b881c3" />
<img width="1184" height="688" alt="image" src="https://github.com/user-attachments/assets/0fb26b8c-41be-4542-8364-c1e69c2f97ca" />
<img width="1896" height="182" alt="image" src="https://github.com/user-attachments/assets/6f20d7ed-5a1e-422d-b8ae-a838575787c9" />

# Membership Testing
<img width="1074" height="440" alt="image" src="https://github.com/user-attachments/assets/f3aa930b-238f-4749-8d5c-865ff8d1d95f" />

```python
r = range(0, 10, 2)
print(list(r))
print(6 in r)
print(7 in r)
```
<img width="1534" height="356" alt="image" src="https://github.com/user-attachments/assets/f00d7687-c3c3-44d3-be00-0f95915ac787" />

<img width="1646" height="200" alt="image" src="https://github.com/user-attachments/assets/df1bcee6-e993-41e7-9506-5b0f7d833228" />

# Length
<img width="1410" height="476" alt="image" src="https://github.com/user-attachments/assets/b6a6df04-91e6-49d0-82f6-3528913a3212" />

```python
r = range(0, 10, 2)
print(list(r))
print(len(r))

```
<img width="1580" height="250" alt="image" src="https://github.com/user-attachments/assets/681b31f2-d2b0-4b47-bad9-be9823a9e366" />
