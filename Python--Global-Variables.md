Source: https://www.w3schools.com/python/python_variables_global.asp
<img width="1874" height="908" alt="image" src="https://github.com/user-attachments/assets/53853bc0-4f10-4450-984e-5a45d972ad94" />

```python
x = "awesome"

def myfunc():
  print("Python is " + x)

myfunc()
```
<img width="612" height="302" alt="image" src="https://github.com/user-attachments/assets/66af206f-2817-4cb7-b723-60cc65df3067" />
<img width="1954" height="402" alt="image" src="https://github.com/user-attachments/assets/622e71fb-7ffd-4657-8616-a56f8c91b7fb" />

```python
x = "awesome"

def myfunc():
  x = "fantastic"
  print("Python is " + x)

myfunc()

print("Python is " + x)
```
<img width="672" height="444" alt="image" src="https://github.com/user-attachments/assets/79aa8e51-dd60-4841-9a2a-a3101f1bb607" />
<img width="954" height="486" alt="image" src="https://github.com/user-attachments/assets/0addbfa9-12c2-4bd1-89de-e5edd3518349" />
<img width="1896" height="788" alt="image" src="https://github.com/user-attachments/assets/fa34f91c-3cbb-4510-b4ad-0a0f2eef6f36" />

```python
x = "awesome"      # global variable

def myfunc():
    x = "fantastic"   # local variable (same name, different scope)
    print("Python is " + x)
    return x

myfunc()

print("Python is " + x)

```
<img width="1690" height="734" alt="image" src="https://github.com/user-attachments/assets/0f30342e-d05c-4be0-9e29-0d2ccc81d348" />
<img width="1630" height="890" alt="image" src="https://github.com/user-attachments/assets/6e08501d-a863-4f19-98a4-a87a61409558" />
<img width="1816" height="264" alt="image" src="https://github.com/user-attachments/assets/1305508f-9a15-4630-a117-f91e4e85824e" />

```python
x = "awesome"

def myfunc():
    return "fantastic"

x = myfunc()   # now global x changes
print(x)

```
<img width="1452" height="492" alt="image" src="https://github.com/user-attachments/assets/c09fd6b1-da4a-42a0-9c87-a5529740bf1e" />

```python
x = "awesome"

def myfunc():
    global x
    x = "fantastic"

myfunc()
print(x)

```
<img width="1566" height="682" alt="image" src="https://github.com/user-attachments/assets/6f62c6ad-5c73-4f82-b067-4c762147c20f" />
<img width="1408" height="608" alt="image" src="https://github.com/user-attachments/assets/de9957df-b284-418a-995f-d9ebef1ae29f" />
<img width="1502" height="566" alt="image" src="https://github.com/user-attachments/assets/857487a9-433b-4280-95a7-703629ebc746" />
<img width="1762" height="770" alt="image" src="https://github.com/user-attachments/assets/b7c75b2a-5de7-469b-8a6b-0c3227f4411e" />

```python
x = "awesome"

def myfunc():
    return "fantastic"

x = myfunc()   # update global x
print(x)

```
<img width="1426" height="706" alt="image" src="https://github.com/user-attachments/assets/762c6f53-2379-4db1-b45f-9260881708a9" />
<img width="1518" height="808" alt="image" src="https://github.com/user-attachments/assets/5f8c36af-61f8-4cb2-8a36-a006c52515eb" />
<img width="1122" height="680" alt="image" src="https://github.com/user-attachments/assets/bb2b9946-eb59-4f73-ab31-8a798df253ae" />
<img width="1704" height="762" alt="image" src="https://github.com/user-attachments/assets/1ef914e2-d182-411c-9d01-d1359347fd52" />
<img width="1334" height="766" alt="image" src="https://github.com/user-attachments/assets/06026023-ed0d-4c2f-b468-4a0274eafff5" />
<img width="1648" height="712" alt="image" src="https://github.com/user-attachments/assets/532769c1-7aca-4b86-95e0-17038bda88d9" />
