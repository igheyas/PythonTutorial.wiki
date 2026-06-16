[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

Source:https://www.w3schools.com/python/python_scope.asp
<img width="1846" height="1018" alt="image" src="https://github.com/user-attachments/assets/a7118c61-df32-4db9-966e-3c708e7a8359" />

```python
def myfunc():
  x = 300
  print(x)

myfunc()
```
<img width="504" height="240" alt="image" src="https://github.com/user-attachments/assets/8ebd66f1-6846-4861-9680-20cbf519eb3b" />
# Function Inside Function
<img width="1936" height="486" alt="image" src="https://github.com/user-attachments/assets/99b94701-08a4-421b-ad4f-b90fdbd59b49" />

```python
def myfunc():
  x = 300
  def myinnerfunc():
    print(x)
  myinnerfunc()

myfunc()
```
<img width="456" height="304" alt="image" src="https://github.com/user-attachments/assets/8ac33da0-ef60-4fb9-bc4a-354701d0ddca" />

# Global Scope
<img width="1772" height="568" alt="image" src="https://github.com/user-attachments/assets/4ba62b24-de6d-4006-8f07-46eb2312fe8e" />

```python
x = 300

def myfunc():
  print(x)

myfunc()

print(x)
```
<img width="570" height="372" alt="image" src="https://github.com/user-attachments/assets/d3870a91-c438-4114-a066-41afe05672f2" />
<img width="720" height="336" alt="image" src="https://github.com/user-attachments/assets/a78ece92-a50a-4a35-93e9-b61a227b40a5" />

# Naming Variables
<img width="1870" height="470" alt="image" src="https://github.com/user-attachments/assets/bcc86fa0-595b-4581-82c4-e8c9ac359b68" />

```python
x = 300

def myfunc():
  x = 200
  print(x)

myfunc()

print(x)
```
<img width="534" height="470" alt="image" src="https://github.com/user-attachments/assets/b57d45bc-c084-459f-9cb4-daa0070db1d6" />

# Global Keyword
<img width="1768" height="558" alt="image" src="https://github.com/user-attachments/assets/58544328-af68-4086-99ad-17a93b2f981d" />

```python
def myfunc():
  global x
  x = 300

myfunc()

print(x)
```
<img width="526" height="338" alt="image" src="https://github.com/user-attachments/assets/6147149d-c883-41ff-920f-80ed19877a89" />
<img width="1714" height="380" alt="image" src="https://github.com/user-attachments/assets/cc5d22de-145a-4aca-a291-2b9d9d8aee8b" />

```python
x = 300

def myfunc():
  global x
  x = 200

myfunc()

print(x)
```
<img width="450" height="384" alt="image" src="https://github.com/user-attachments/assets/63a09705-2276-4398-a980-81171f956247" />
<img width="1762" height="862" alt="image" src="https://github.com/user-attachments/assets/98a0fb81-84b1-42c3-b45d-55a1f6366994" />
<img width="1178" height="260" alt="image" src="https://github.com/user-attachments/assets/48eb0496-fd96-43f0-89dc-dea9e52b378e" />
<img width="1434" height="682" alt="image" src="https://github.com/user-attachments/assets/cfca5d4a-7a6c-4353-a5d9-f289c631aa86" />
<img width="1404" height="702" alt="image" src="https://github.com/user-attachments/assets/d612d9de-96c4-4f16-814f-31c759deabc0" />
<img width="1462" height="632" alt="image" src="https://github.com/user-attachments/assets/d8bf67b9-c4eb-4c44-bd9d-92ce12926e73" />
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/412b258b-4273-4754-b6b9-344760219a06" />
<img width="1454" height="262" alt="image" src="https://github.com/user-attachments/assets/61eebc3e-4018-41c2-bc0e-4904fa96ca8b" />

# Nonlocal Keyword
<img width="1484" height="586" alt="image" src="https://github.com/user-attachments/assets/017ba225-7f15-463f-956b-34234880e3b8" />

```python
def myfunc1():
  x = "Jane"
  def myfunc2():
    nonlocal x
    x = "hello"
  myfunc2()
  return x

print(myfunc1())
```
<img width="734" height="422" alt="image" src="https://github.com/user-attachments/assets/ce2fbaa3-d923-41eb-bb25-df7783f66bd6" />
<img width="1558" height="1096" alt="image" src="https://github.com/user-attachments/assets/ccf24298-a137-4178-a50a-e41662bb8123" />
<img width="1046" height="520" alt="image" src="https://github.com/user-attachments/assets/04cd141d-6790-47b0-b47c-fc91da0a4203" />
<img width="1648" height="884" alt="image" src="https://github.com/user-attachments/assets/32c4c2f6-c917-4c4e-b9b8-4d588b14c757" />
<img width="1366" height="646" alt="image" src="https://github.com/user-attachments/assets/2cf63a05-c1ab-402e-b4a9-c22480eb91ac" />
<img width="1362" height="760" alt="image" src="https://github.com/user-attachments/assets/55e703ed-59a8-4c54-8105-300cfbb34892" />

# LGB Rule
<img width="2030" height="1084" alt="image" src="https://github.com/user-attachments/assets/e6a35328-414e-4fe3-a7a0-c89628e1d75e" />
<img width="1334" height="610" alt="image" src="https://github.com/user-attachments/assets/560554dc-67d9-4696-817f-9416251d8c39" />
<img width="1390" height="204" alt="image" src="https://github.com/user-attachments/assets/5862bfa4-cce8-4ee6-b08c-d44e47e169c4" />

```python
def outer():
    x = "outer"        # ← Enclosing variable

    def inner():
        print(x)       # not found locally → looks in enclosing → finds "outer" ✅

    inner()
```

<img width="1180" height="282" alt="image" src="https://github.com/user-attachments/assets/e3b007ab-c888-4554-a708-572ea1e86eec" />
<img width="1388" height="400" alt="image" src="https://github.com/user-attachments/assets/ae2be6a1-0385-43ed-b494-76909c903cb9" />

```python
x = "global"      # ← Global variable

def myfunc():
    print(x)      # not found locally → not enclosing → finds global ✅
```

<img width="1694" height="410" alt="image" src="https://github.com/user-attachments/assets/ab98e092-166a-4bb3-b616-eb83e3bebb85" />

<img width="1646" height="852" alt="image" src="https://github.com/user-attachments/assets/5970cc6c-e40a-47db-b69e-67308002fc6c" />
<img width="430" height="66" alt="image" src="https://github.com/user-attachments/assets/e591975c-c597-4b2d-ba66-cf92598fd1e8" />
<img width="1542" height="766" alt="image" src="https://github.com/user-attachments/assets/78d6a24f-411a-43a8-932f-1114cbfb9241" />

<img width="1404" height="784" alt="image" src="https://github.com/user-attachments/assets/277ad181-3ae4-4ac9-aaeb-af32b60f660f" />
<img width="1434" height="984" alt="image" src="https://github.com/user-attachments/assets/4b83d987-ec6c-41d6-942d-ffa9909bc8ad" />
<img width="1496" height="614" alt="image" src="https://github.com/user-attachments/assets/43e61d21-d18d-45fd-8fda-74bd85e82c18" />
<img width="1582" height="852" alt="image" src="https://github.com/user-attachments/assets/ffcc7273-4e60-484e-95eb-cc32dd0e9f09" />

<img width="1602" height="598" alt="image" src="https://github.com/user-attachments/assets/908116a1-8180-486b-b7b4-0c50dec9f8cd" />
<img width="1472" height="666" alt="image" src="https://github.com/user-attachments/assets/a803b38b-1609-49c5-a0dd-61d8951cda14" />
<img width="1452" height="678" alt="image" src="https://github.com/user-attachments/assets/d5fae052-9f11-4786-9917-474ff5181dc8" />
<img width="1420" height="614" alt="image" src="https://github.com/user-attachments/assets/3ea8f184-0b2a-4438-881f-7138d699f7e9" />
<img width="1550" height="770" alt="image" src="https://github.com/user-attachments/assets/bf182b01-0200-4661-ba1c-e3053a7a3a6e" />

<img width="1852" height="696" alt="image" src="https://github.com/user-attachments/assets/5b7c30e4-b40b-458a-b44f-0cc467261009" />

```python
x = "global"

def outer():
  x = "enclosing"
  def inner():
    x = "local"
    print("Inner:", x)
  inner()
  print("Outer:", x)

outer()
print("Global:", x)
```
<img width="1480" height="542" alt="image" src="https://github.com/user-attachments/assets/4f9d8b72-a5ea-480e-bbb0-b7ee0a962028" />

<img width="1318" height="446" alt="image" src="https://github.com/user-attachments/assets/6e9f648d-e0a1-45b9-b643-74d0bd9f3a35" />

# Explanation of the above error: Start
<img width="2046" height="910" alt="image" src="https://github.com/user-attachments/assets/a2c8dc0a-7ef8-4125-a451-3ef9ff97112b" />
<img width="1618" height="788" alt="image" src="https://github.com/user-attachments/assets/75213d4e-723c-413e-a213-f636f6ffb592" />
<img width="1560" height="622" alt="image" src="https://github.com/user-attachments/assets/56222d47-8786-4905-b38e-985cf2918fe0" />
<img width="1626" height="1066" alt="image" src="https://github.com/user-attachments/assets/58ff9cd1-78ba-43fb-a922-604dcb242fb5" />
<img width="1662" height="1036" alt="image" src="https://github.com/user-attachments/assets/5ccd2aa7-719a-43a7-bd0f-f36c63a09366" />
<img width="1548" height="832" alt="image" src="https://github.com/user-attachments/assets/c5882087-99a6-4281-924e-c06ca1a79fcf" />

# Explanation of the error: End