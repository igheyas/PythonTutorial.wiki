Source: https://www.w3schools.com/python/python_ref_keywords.asp

# Python and Keyword
<img width="1170" height="506" alt="image" src="https://github.com/user-attachments/assets/6d4ae76f-6c86-4133-8004-a33c9446979a" />

```python
x = (5 > 3 and 5 < 10)

print(x)
```
<img width="1390" height="338" alt="image" src="https://github.com/user-attachments/assets/9240e154-d6a8-488c-b170-e8760282eadf" />
<img width="832" height="270" alt="image" src="https://github.com/user-attachments/assets/0adc4e71-8e7d-4534-826d-32d419fe68ae" />

<img width="1550" height="786" alt="image" src="https://github.com/user-attachments/assets/dcdb1bb8-2934-441f-8153-e7b2309282cd" />

```python
if 5 > 3 and 5 < 10:
  print("Both statements are True")
else:
  print("At least one of the statements are False")

```
<img width="1610" height="372" alt="image" src="https://github.com/user-attachments/assets/a68fd261-cdae-4e46-a286-20a3dde57a9a" />

# Python as Keyword
<img width="1206" height="522" alt="image" src="https://github.com/user-attachments/assets/fd66f40a-ff1c-4372-ad1b-53d8e69f5cac" />

```python
import calendar as c

print(c.month_name[1])

```
<img width="1442" height="236" alt="image" src="https://github.com/user-attachments/assets/4307dd59-bdc1-4506-8849-735307e64711" />
<img width="2014" height="794" alt="image" src="https://github.com/user-attachments/assets/43195f90-13c0-48f3-82e1-6646e06c0422" />

# Python assert Keyword
<img width="1404" height="600" alt="image" src="https://github.com/user-attachments/assets/0413f7e0-98f6-4d3c-81e5-91e195aac4d7" />

<img width="1596" height="592" alt="image" src="https://github.com/user-attachments/assets/ba6a1807-1f13-48ef-9f01-ea3a311a748a" />

```python
x = "hello"

#if condition returns True, then nothing happens:
assert x == "hello"

#if condition returns False, AssertionError is raised:
assert x == "goodbye"
```
<img width="2266" height="442" alt="image" src="https://github.com/user-attachments/assets/fd84384a-e53a-4147-8872-fdca5c7e86f2" />

<img width="1848" height="952" alt="image" src="https://github.com/user-attachments/assets/aca2a33b-733f-45fc-ae62-17f7c8507554" />

```python
x = "welcome"

#if condition returns False, AssertionError is raised:
assert x != "welcome", "x should not be 'welcome'"
```
<img width="2252" height="366" alt="image" src="https://github.com/user-attachments/assets/3eef59ab-5962-4a51-8904-49a6725e2995" />


# Python async Keyword
<img width="1224" height="614" alt="image" src="https://github.com/user-attachments/assets/cc3c9a7b-3bc3-457e-b2dc-10095cdb702c" />

```python
import asyncio

async def greet():
  return "Hello"

async def main():
  msg = await greet()
  print(msg)

asyncio.run(main())
```
<img width="1474" height="580" alt="image" src="https://github.com/user-attachments/assets/5c6b21cb-28f9-4239-9886-0305025ff93e" />
<img width="1906" height="828" alt="image" src="https://github.com/user-attachments/assets/0eac406e-22b7-4fc4-8ac3-d7761397afda" />

```python
import asyncio

async def work():
  await asyncio.sleep(0)
  print("Done!")

asyncio.run(work())
```
<img width="1342" height="372" alt="image" src="https://github.com/user-attachments/assets/aa1ecdc0-53b1-4b3e-9683-2fc89e15ae3f" />

<img width="1298" height="392" alt="image" src="https://github.com/user-attachments/assets/099a23a7-0eba-4ea4-9ec7-e1c77314b19c" />

# Explanation asyncio: Start
<img width="1760" height="928" alt="image" src="https://github.com/user-attachments/assets/e8d9499a-eb85-449d-8760-55516dd18828" />
<img width="886" height="206" alt="image" src="https://github.com/user-attachments/assets/b35c3656-4641-42e9-bbd6-e3cf5e648144" />

```python
import asyncio

async def greet():
    return "Hello"

async def main():
    msg = await greet()
    print(msg)

asyncio.run(main())

```
<img width="1606" height="966" alt="image" src="https://github.com/user-attachments/assets/9e2e419d-66be-432f-a434-b360e41e9c0b" />
<img width="1352" height="216" alt="image" src="https://github.com/user-attachments/assets/67f36db6-d9b5-4c1a-a2e4-b6011cc94dfc" />

```python
async def greet():
    return "Hello"

```
<img width="1520" height="626" alt="image" src="https://github.com/user-attachments/assets/49a81bfa-037e-401d-8ed7-ca0e2d8e84ee" />

```python
msg = await greet()

```
<img width="1578" height="722" alt="image" src="https://github.com/user-attachments/assets/c928d671-cd40-437f-8de8-57090125b9ad" />
<img width="1440" height="308" alt="image" src="https://github.com/user-attachments/assets/e42d2121-c6b4-4526-8922-bfaf8c1b613b" />

```python
asyncio.run(main())

```
<img width="1494" height="592" alt="image" src="https://github.com/user-attachments/assets/0377a91d-1701-4cbe-a5bb-6eeda1cb436e" />
<img width="1486" height="628" alt="image" src="https://github.com/user-attachments/assets/ef39cb7d-6e6e-4337-93e8-f42fcafcd679" />
<img width="1620" height="816" alt="image" src="https://github.com/user-attachments/assets/5c795329-e665-4b88-b97b-0f4c670a1342" />
<img width="1622" height="1000" alt="image" src="https://github.com/user-attachments/assets/3c5189bd-e07d-4c6e-9dd0-15dda3b2c3c3" />
<img width="1488" height="964" alt="image" src="https://github.com/user-attachments/assets/9ae38b6f-d6e3-4c2c-954e-d5653e5aa81c" />
<img width="1730" height="836" alt="image" src="https://github.com/user-attachments/assets/2f0bd197-b34d-4d19-a85c-28477492bc6c" />

```python
async def greet():
    return "Hello"

```
<img width="1644" height="1036" alt="image" src="https://github.com/user-attachments/assets/7061865e-9e34-4df9-9d90-9f58c1c5b10f" />
<img width="1360" height="728" alt="image" src="https://github.com/user-attachments/assets/65b7ce2b-a81e-48a3-afd1-812b49b38c0d" />

```python
await download_file()

```
<img width="874" height="178" alt="image" src="https://github.com/user-attachments/assets/54481b32-a442-4069-9a62-5b077604691d" />

```python
await asyncio.sleep(5)

```
<img width="730" height="168" alt="image" src="https://github.com/user-attachments/assets/194ebd80-906f-462d-99ee-12f2975545e4" />

```python
await fetch_data_from_server()

```
<img width="1530" height="294" alt="image" src="https://github.com/user-attachments/assets/83576e37-3be6-4cad-80bf-00d948b481c6" />

```python
import asyncio

async def greet():
    await asyncio.sleep(3)   # pretend this is downloading a file
    return "Hello"

async def main():
    msg = await greet()
    print(msg)

asyncio.run(main())

```
<img width="1502" height="764" alt="image" src="https://github.com/user-attachments/assets/7cd88d3d-0812-42fb-bc8c-4731b81eec13" />
<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/371bd42c-27d0-4772-9da5-f7d8d4c7efae" />
<img width="1626" height="1082" alt="image" src="https://github.com/user-attachments/assets/ab1d1951-49ad-432a-a800-ddc8d88d4357" />
```python
def greet():
    msg = yield from some_async_operation()
    return msg

```
<img width="942" height="182" alt="image" src="https://github.com/user-attachments/assets/d797b0e6-ede1-4518-b4d8-6467bb288d3d" />

```python
async def greet():
    msg = await some_async_operation()
    return msg

```
<img width="1664" height="980" alt="image" src="https://github.com/user-attachments/assets/a7b447e8-d096-40b4-bd13-fcc9a56b6a2b" />
<img width="1298" height="708" alt="image" src="https://github.com/user-attachments/assets/4b0d48f3-7bcb-4e39-b8d2-0e6fe4958f4b" />
<img width="1528" height="832" alt="image" src="https://github.com/user-attachments/assets/fa8eb331-e049-4c94-a149-194e6739e5e5" />
<img width="1588" height="950" alt="image" src="https://github.com/user-attachments/assets/888c3909-8238-4577-b1fd-f63aff1769c6" />
<img width="1696" height="640" alt="image" src="https://github.com/user-attachments/assets/1278e203-0bea-4178-af91-d133eb969d2c" />
<img width="1518" height="698" alt="image" src="https://github.com/user-attachments/assets/35cdcf75-1b03-4dd5-b305-5e2357ea2bef" />
<img width="1030" height="480" alt="image" src="https://github.com/user-attachments/assets/9fd5ecf5-ea7d-4873-a832-12cbb3492ce2" />
<img width="1802" height="942" alt="image" src="https://github.com/user-attachments/assets/9417b724-5261-4b58-868f-09e71058f1f4" />
<img width="1836" height="634" alt="image" src="https://github.com/user-attachments/assets/54458b60-2775-45ce-b3e6-3a46598fef6c" />
<img width="1554" height="612" alt="image" src="https://github.com/user-attachments/assets/457a4d95-c52b-4c43-829b-359e63c5ddd0" />
<img width="1152" height="384" alt="image" src="https://github.com/user-attachments/assets/cfed4276-41b2-4d3c-9de1-c0c65bb8d777" />

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    print(f"{name} finished")

async def main():
    t1 = asyncio.create_task(task("Task 1", 2))
    t2 = asyncio.create_task(task("Task 2", 3))

    print("Both tasks started")
    
    await t1
    await t2

asyncio.run(main())

```
<img width="1292" height="934" alt="image" src="https://github.com/user-attachments/assets/bb2ebc5b-4989-4b07-9e25-1d91a9c1c91f" />

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name} done"

async def main():
    results = await asyncio.gather(
        task("A", 2),
        task("B", 3),
        task("C", 1)
    )
    print(results)

asyncio.run(main())

```
<img width="1584" height="726" alt="image" src="https://github.com/user-attachments/assets/a47c7f15-af45-482d-abea-f4c02ef8b71a" />
<img width="1586" height="1020" alt="image" src="https://github.com/user-attachments/assets/72d563fb-042e-4765-a091-19a8d3b77527" />
<img width="1412" height="210" alt="image" src="https://github.com/user-attachments/assets/feb40a18-ca65-4b3a-8da7-ac43b4e741af" />

```python
import asyncio

async def download(name, delay):
    print(f"Starting {name}")
    await asyncio.sleep(delay)   # pretend this is a real download
    print(f"Finished {name}")
    return name

async def main():
    results = await asyncio.gather(
        download("file1", 3),
        download("file2", 2),
        download("file3", 1)
    )
    print("All done:", results)

asyncio.run(main())

```
<img width="1462" height="548" alt="image" src="https://github.com/user-attachments/assets/fe5d61c4-819c-4cdf-be0f-735da6195f90" />
<img width="1776" height="856" alt="image" src="https://github.com/user-attachments/assets/1d407649-0373-4b2b-8328-e5b1b5622d06" />

```python
def add(a, b):
    return a + b

```
<img width="432" height="100" alt="image" src="https://github.com/user-attachments/assets/ac75d076-a2a0-4495-a3b1-dce40e23bcc2" />

```python
result = add(2, 3)

```
<img width="1438" height="350" alt="image" src="https://github.com/user-attachments/assets/92880997-6d11-493c-8320-7b2a52104222" />

```python
async def add(a, b):
    return a + b

```
<img width="476" height="126" alt="image" src="https://github.com/user-attachments/assets/5949a8f1-a09e-458a-93b2-4a92ccc2d145" />

```python
result = add(2, 3)

```
<img width="816" height="248" alt="image" src="https://github.com/user-attachments/assets/c8f65c6f-4920-43d9-b0cf-b952af9607f4" />

```python
result = await add(2, 3)

```
<img width="264" height="92" alt="image" src="https://github.com/user-attachments/assets/8f809944-0345-44fe-b366-5c7bcd016f84" />

```python
asyncio.run(add(2, 3))

```
<img width="1194" height="324" alt="image" src="https://github.com/user-attachments/assets/37bd061f-5d56-45d8-a4f1-bb712a45867d" />

```python
async def add(a, b):
    return a + b

```
<img width="1774" height="998" alt="image" src="https://github.com/user-attachments/assets/07ca0d03-5779-4294-9ec8-b46deae09b79" />

<img width="1626" height="298" alt="image" src="https://github.com/user-attachments/assets/38f9b651-37b7-4273-bf06-e0ecc87dd9dc" />

```python
def fetch_data():
    time.sleep(3)   # blocks the whole program
    return "done"

```
<img width="758" height="224" alt="image" src="https://github.com/user-attachments/assets/34731d0c-3b96-4821-b1e3-0eb8dd336b17" />

```python
import asyncio

async def fetch_data():
    await asyncio.sleep(3)   # non-blocking
    return "done"

```
<img width="1570" height="354" alt="image" src="https://github.com/user-attachments/assets/52d02826-1913-47dc-ba1e-f269ff9694d4" />

```python
async def fetch_data():
    await asyncio.sleep(3)
    return "done"

async def main():
    t1 = asyncio.create_task(fetch_data())
    t2 = asyncio.create_task(fetch_data())
    t3 = asyncio.create_task(fetch_data())

    results = await asyncio.gather(t1, t2, t3)
    print(results)

asyncio.run(main())

```
<img width="1772" height="868" alt="image" src="https://github.com/user-attachments/assets/6b0a07ea-1903-42bf-b6e1-bce1f89e6b6d" />

# Explanation asyncio: End

# Python await Keyword

<img width="1216" height="632" alt="image" src="https://github.com/user-attachments/assets/2a64c91d-7413-43df-8bfe-c24899ec2593" />

```python
import asyncio

async def greet():
  return "Hi"

async def main():
  msg = await greet()
  print(msg)

asyncio.run(main())
```
<img width="1546" height="496" alt="image" src="https://github.com/user-attachments/assets/8bf2725b-9b5e-453e-8ebb-74091bd9e543" />
<img width="1600" height="854" alt="image" src="https://github.com/user-attachments/assets/5b142cf4-de67-437c-9fc9-958b26a928ea" />

```python
import asyncio

async def one():
  return "one"

async def two():
  return "two"

async def main():
  a, b = await asyncio.gather(one(), two())
  print(a, b)

asyncio.run(main())
```
<img width="1620" height="616" alt="image" src="https://github.com/user-attachments/assets/25648ade-43db-44b8-aed0-1fe30e6b6402" />
<img width="582" height="268" alt="image" src="https://github.com/user-attachments/assets/cca8a0d6-28ca-4870-9e78-142c680c8a1c" />

# Python break Keyword
<img width="916" height="252" alt="image" src="https://github.com/user-attachments/assets/14406f99-395b-4404-9f5b-5f30f74ce06b" />

```python
for i in range(9):
  if i > 3:
    break
  print(i)
```
<img width="1350" height="372" alt="image" src="https://github.com/user-attachments/assets/83787cd8-bd37-4306-8f99-21f46b6edcdd" />
<img width="1432" height="730" alt="image" src="https://github.com/user-attachments/assets/791a112b-7fa1-4b50-bf77-6a46656de4bc" />

```python
i = 1
while i < 9:
  print(i)
  if i == 3:
    break
  i += 1
```
<img width="1510" height="562" alt="image" src="https://github.com/user-attachments/assets/fc37a530-9b84-4457-8d32-2c015e8aa1e4" />

# Python case Keyword
<img width="1278" height="620" alt="image" src="https://github.com/user-attachments/assets/4c9a18d4-578a-4fe0-8ceb-4429ff4121dc" />

```python
command = "start"
match command:
  case "start":
    print("Starting...")
  case "stop":
    print("Stopping...")
  case _:
    print("Unknown command")
```
<img width="1476" height="502" alt="image" src="https://github.com/user-attachments/assets/334dc5c3-ca18-462c-9f4f-ab11ec0aa74a" />
<img width="1930" height="978" alt="image" src="https://github.com/user-attachments/assets/94587e9f-a5d1-4650-b276-dcc4f182d4cd" />

```python
ext = "jpg"
match ext:
  case "jpg" | "jpeg":
    print("JPEG image")
  case "png":
    print("PNG image")
  case _:
    print("Other format")
```
<img width="1458" height="476" alt="image" src="https://github.com/user-attachments/assets/bfeb3f0b-a5aa-4308-94b3-36537556baf1" />

<img width="1172" height="254" alt="image" src="https://github.com/user-attachments/assets/9a5e8853-4418-449d-97c9-876a083abfb0" />
<img width="1370" height="382" alt="image" src="https://github.com/user-attachments/assets/32137bf0-30d5-403e-bbb8-b879ad7f506c" />

# Python class Keyword
<img width="1410" height="644" alt="image" src="https://github.com/user-attachments/assets/d180b78a-404c-4b7a-9b09-a15613fd9a9c" />

```python
class Person:
  name = "John"
  age = 36
```
<img width="1376" height="408" alt="image" src="https://github.com/user-attachments/assets/26b7bee5-1466-4820-9c54-0bf5a5d87a48" />
<img width="1826" height="812" alt="image" src="https://github.com/user-attachments/assets/43e6ab17-5f4a-4806-b6e3-a37d9d4d46a0" />
<img width="1306" height="332" alt="image" src="https://github.com/user-attachments/assets/c34bdb34-7c86-43ad-897b-7409d722f8d8" />

```python
class Person:
  name = "John"
  age = 36

p1 = Person()

print(p1.name)

```
<img width="1610" height="492" alt="image" src="https://github.com/user-attachments/assets/eefd24ab-6c21-448e-aad7-bd441ef80bf6" />

# Python continue Keyword
<img width="1472" height="636" alt="image" src="https://github.com/user-attachments/assets/9b61267b-890a-4763-9a8b-63c569b15676" />
<img width="1002" height="388" alt="image" src="https://github.com/user-attachments/assets/78a1861f-36b8-42c5-86d5-be6948c473d2" />

```python
for i in range(9):
  if i == 3:
    continue
  print(i)

````
<img width="1430" height="552" alt="image" src="https://github.com/user-attachments/assets/79acf0a7-6d7b-4f12-9c47-439adab5c35a" />
<img width="1956" height="794" alt="image" src="https://github.com/user-attachments/assets/6c75b009-1b83-4e50-b60e-a3306be9eeee" />

```python
i = 0
while i < 9:
  i += 1
  if i == 3:
    continue
  print(i)
```
<img width="1768" height="788" alt="image" src="https://github.com/user-attachments/assets/0896faa5-3899-4449-ab1f-3610d8fda9b9" />

# Python def Keyword
<img width="1212" height="674" alt="image" src="https://github.com/user-attachments/assets/a00a3954-2790-4bcd-a658-f4d7c9ee5e5f" />

```python
def my_function():
  print("Hello from a function")

my_function()
```
<img width="1618" height="480" alt="image" src="https://github.com/user-attachments/assets/e4e662a0-5be6-4d42-beed-8965367b3079" />
<img width="1290" height="332" alt="image" src="https://github.com/user-attachments/assets/d65a6b99-5b33-416b-ae0b-220ac74c853f" />

# Python del Keyword
<img width="1210" height="586" alt="image" src="https://github.com/user-attachments/assets/40ba2582-23e2-4755-9c70-fc70836c1ac5" />

```python
class MyClass:
  name = "John"

del MyClass

print(MyClass)
```
<img width="2266" height="576" alt="image" src="https://github.com/user-attachments/assets/a057c97a-0813-4dba-9648-c14fae059677" />
<img width="1950" height="752" alt="image" src="https://github.com/user-attachments/assets/cd7809c0-c779-406a-92a6-412823ee1725" />

```python
x = "hello"

del x

print(x)
```
<img width="2258" height="452" alt="image" src="https://github.com/user-attachments/assets/30453476-b916-475b-bb17-d6a59723446f" />
<img width="678" height="268" alt="image" src="https://github.com/user-attachments/assets/e60facb6-f74e-491d-9d06-9da64323d29d" />

```python
x = ["apple", "banana", "cherry"]

del x[0]

print(x)
```
<img width="1636" height="444" alt="image" src="https://github.com/user-attachments/assets/b1afe9b3-718f-4e60-804f-70be9b0f5191" />

# Python elif Keyword

<img width="1712" height="622" alt="image" src="https://github.com/user-attachments/assets/feba251b-8742-4735-adca-0610410a7146" />

```python
for i in range(-5, 5):
  if i > 0:
    print("YES")
  elif i == 0:
    print("WHATEVER")
  else:
    print("NO")
```
<img width="1430" height="624" alt="image" src="https://github.com/user-attachments/assets/7dfee9c2-36c9-4426-8b4b-ada85e13252f" />
<img width="1684" height="390" alt="image" src="https://github.com/user-attachments/assets/2e262aae-160e-4076-ac79-f543eb36b690" />

# Python else Keyword
<img width="1066" height="634" alt="image" src="https://github.com/user-attachments/assets/7f735b1f-b6ef-47c7-a786-0e4eed7ded4f" />

```python
x = 2
if x > 3:
  print("YES")
else:
  print("NO")
```
<img width="1292" height="400" alt="image" src="https://github.com/user-attachments/assets/4662e08f-c9e2-44d5-a965-5e1d89a60ec6" />
<img width="1918" height="886" alt="image" src="https://github.com/user-attachments/assets/e9538982-3185-4dca-9a59-afc019da0812" />

```python
x = 5

try:
  x > 10
except:
  print("Something went wrong")
else:
  print("The 'Try' code was executed without raising any errors!")

```
<img width="2246" height="638" alt="image" src="https://github.com/user-attachments/assets/2d45ff5d-4fcc-4fb4-a527-90f11306bdc6" />

# Python except Keyword
<img width="1256" height="588" alt="image" src="https://github.com/user-attachments/assets/e6c12553-58b2-46aa-9c0b-74f6a2335859" />
<img width="2208" height="564" alt="image" src="https://github.com/user-attachments/assets/2d4dae0b-bb9e-4cdf-8f04-437894c67fce" />
<img width="1934" height="896" alt="image" src="https://github.com/user-attachments/assets/ab3f3011-e1d9-46ff-a35b-7b929fc59021" />

```python
x = "hello"

try:
  x > 3
except NameError:
  print("You have a variable that is not defined.")
except TypeError:
  print("You are comparing values of different type")
```
<img width="2110" height="646" alt="image" src="https://github.com/user-attachments/assets/04a90056-54e7-403f-bae6-14ee78c0cd1d" />

```python
try:
  x = 1/0
except NameError:
  print("You have a variable that is not defined.")
except TypeError:
  print("You are comparing values of different type")
except:
  print("Something else went wrong")
```
<img width="1798" height="584" alt="image" src="https://github.com/user-attachments/assets/8bd4dd92-f895-42fe-a1a0-deebf142ba9b" />
<img width="976" height="196" alt="image" src="https://github.com/user-attachments/assets/377f51f9-6a88-4c4d-8f57-3ea7006572a3" />

```python
x = 1

try:
  x > 10
except NameError:
  print("You have a variable that is not defined.")
except TypeError:
  print("You are comparing values of different type")
else:
  print("The 'Try' code was executed without raising any errors!")
```
<img width="2232" height="890" alt="image" src="https://github.com/user-attachments/assets/fc132f13-83e9-4ac7-9bba-3cc25fbda45c" />

# Python False Keyword
<img width="1304" height="954" alt="image" src="https://github.com/user-attachments/assets/e3401781-1d92-49c2-8f23-ab3670f059e1" />
<img width="1646" height="388" alt="image" src="https://github.com/user-attachments/assets/c58eba74-4811-4734-9a9b-8a4a52a0c731" />
<img width="1636" height="838" alt="image" src="https://github.com/user-attachments/assets/e2a23dda-8988-4071-abae-3f4c687142e9" />

```python
print(5 > 6)

print(4 in [1,2,3])

print("hello" is "goodbye")

print(5 == 6)

print(5 == 6 or 6 == 7)

print(5 == 6 and 6 == 7)

print("hello" is not "hello")

print(not(5 == 5))

print(3 not in [1,2,3])
```
<img width="1706" height="702" alt="image" src="https://github.com/user-attachments/assets/107be19c-f675-49b3-bde4-0c0c4d0ee45c" />

# Python finally Keyword

<img width="1616" height="610" alt="image" src="https://github.com/user-attachments/assets/14637ff4-8d92-48eb-a795-6b19172f51c5" />

```python
try:
  x > 3
except:
  print("Something went wrong")
else:
  print("Nothing went wrong")
finally:
  print("The try...except block is finished")

```
<img width="1866" height="602" alt="image" src="https://github.com/user-attachments/assets/b2ba03fe-e723-49d3-8c3b-8707e7fa3473" />
<img width="1934" height="570" alt="image" src="https://github.com/user-attachments/assets/b9b39485-e4e2-4199-8c83-d9a807dfc6e3" />

# Python for Keyword
<img width="1380" height="646" alt="image" src="https://github.com/user-attachments/assets/19936bfa-803b-4d47-874f-03eb89900b46" />

```python
for x in range(1, 9):
  print(x)
```
<img width="1528" height="564" alt="image" src="https://github.com/user-attachments/assets/93cb20b7-658f-451c-984f-946cd4d49df9" />
<img width="1738" height="790" alt="image" src="https://github.com/user-attachments/assets/096dd760-459d-48e8-b4fc-70b5fd64807e" />

```python
fruits = ["apple", "banana", "cherry"]

for x in fruits:
  print(x)
```
<img width="1352" height="370" alt="image" src="https://github.com/user-attachments/assets/9c52abe3-4e81-418f-80e6-ed35ae603d18" />

# Python from Keyword
<img width="1856" height="630" alt="image" src="https://github.com/user-attachments/assets/33021ee8-71c0-4e2b-9ddf-6c5872eae167" />

```python
from datetime import time

x = time(hour=15)

print(x)
```
<img width="1424" height="408" alt="image" src="https://github.com/user-attachments/assets/7055add7-0ca4-4f04-9d60-d7c675062044" />
<img width="1512" height="362" alt="image" src="https://github.com/user-attachments/assets/361da5e4-e6b4-4516-8495-3ac3c04c6e36" />

# Python global Keyword
<img width="1312" height="608" alt="image" src="https://github.com/user-attachments/assets/b8622c15-bef9-4337-a938-802427984c63" />

```python
#create a function:
def myfunction():
  global x
  x = "hello"

#execute the function:
myfunction()

#x should now be global, and accessible in the global scope.
print(x)

```
<img width="1586" height="808" alt="image" src="https://github.com/user-attachments/assets/8cfcc515-536b-4cad-82fc-62cd0633b88b" />

<img width="1840" height="322" alt="image" src="https://github.com/user-attachments/assets/14055cbc-8b95-491d-a6a3-10834094a45b" />
# Python if Keyword
<img width="1156" height="614" alt="image" src="https://github.com/user-attachments/assets/39c705cf-0bd3-4919-a637-bdf1ea83bc37" />

```python
x = 5
if x > 3:
  print("YES")
```
<img width="1314" height="392" alt="image" src="https://github.com/user-attachments/assets/cabf93be-8376-4dcd-824e-b78e1b567459" />
<img width="1918" height="844" alt="image" src="https://github.com/user-attachments/assets/b8f7b656-33ea-4980-b0d4-77bbf08e32d9" />

```python
x = 5
if x > 6:
  print("YES")
else:
  print("NO")
```
<img width="1712" height="486" alt="image" src="https://github.com/user-attachments/assets/f9a75afc-0b65-4d34-ad4d-b4fe35aaf991" />

# Python import Keyword
<img width="1310" height="624" alt="image" src="https://github.com/user-attachments/assets/9a9d561c-704a-4142-9744-760655352fb4" />

```python
import datetime

x = datetime.datetime.now()
print(x)
```
<img width="2006" height="396" alt="image" src="https://github.com/user-attachments/assets/4a56a62d-e901-4f4c-b744-6761c97a579e" />
<img width="940" height="294" alt="image" src="https://github.com/user-attachments/assets/5cd79980-7c47-43ab-9cf2-98fbfd35227f" />

# Python in Keyword
<img width="1124" height="642" alt="image" src="https://github.com/user-attachments/assets/f106b386-3ed6-42dd-bbfd-cc4c5641a6c2" />

```python
fruits = ["apple", "banana", "cherry"]

if "banana" in fruits:
  print("yes")
```
<img width="1670" height="440" alt="image" src="https://github.com/user-attachments/assets/31b7ced3-e193-46a5-8140-3bcb524a7053" />
<img width="1540" height="692" alt="image" src="https://github.com/user-attachments/assets/1ea3fb9e-5b27-4dec-9eeb-4432c1a8060a" />

```python
fruits = ["apple", "banana", "cherry"]

for x in fruits:
  print(x)
```
<img width="1440" height="430" alt="image" src="https://github.com/user-attachments/assets/b3c85189-8c68-4081-98f3-615f5a2aa376" />

# Python is Keyword
<img width="1130" height="622" alt="image" src="https://github.com/user-attachments/assets/2446e795-39e2-461b-a58b-c6bdeaefaa8e" />

```python
x = ["apple", "banana", "cherry"]

y = x

print(x is y)
```
<img width="1488" height="528" alt="image" src="https://github.com/user-attachments/assets/be26bf72-0e07-40f2-8d5f-fc2b82d51691" />
<img width="1804" height="998" alt="image" src="https://github.com/user-attachments/assets/3f1fccf7-96f4-487d-8846-33283ae48322" />

```python
x = ["apple", "banana", "cherry"]

y = ["apple", "banana", "cherry"]

print(x is y)
```
<img width="1576" height="382" alt="image" src="https://github.com/user-attachments/assets/1510a6bd-9b06-48d6-8bdf-e4bcb3e44d18" />

# Python lambda Keyword
<img width="1562" height="680" alt="image" src="https://github.com/user-attachments/assets/90d1a47f-5de6-456e-9b61-e5ac72db9a38" />

```python
x = lambda a : a + 10

print(x(5))
```
<img width="1296" height="222" alt="image" src="https://github.com/user-attachments/assets/446995e4-2755-47ea-ab81-832007ddd420" />

<img width="1628" height="914" alt="image" src="https://github.com/user-attachments/assets/2cff577a-fe21-4466-89b4-e7b26dfbc0ed" />

```python
x = lambda a, b, c : a + b + c

print(x(5, 6, 2))
```
<img width="1222" height="270" alt="image" src="https://github.com/user-attachments/assets/d89f062c-fcc2-4a81-8ea5-c363c0b298b2" />

# Python match Keyword
<img width="1190" height="618" alt="image" src="https://github.com/user-attachments/assets/b4eabb25-10d4-4a5a-bf29-ea96fcf30243" />

```python
role = "editor"
match role:
  case "admin":
    print("Full access")
  case "editor":
    print("Edit content")
  case "viewer":
    print("Read-only")
```
<img width="1542" height="364" alt="image" src="https://github.com/user-attachments/assets/9b3e6da0-9e04-42a8-bf83-be9e1d3398d2" />
<img width="1922" height="804" alt="image" src="https://github.com/user-attachments/assets/6f86a743-77f5-4a3f-bc12-b958c90745aa" />
<img width="924" height="438" alt="image" src="https://github.com/user-attachments/assets/79420b0f-bdb5-4592-a0da-385c5ba784ac" />

```python
status = 404
match status:
  case 400 | 404:
    print("Client Error")
  case 200:
    print("OK")
  case 500:
    print("Server Error")
```
<img width="1800" height="388" alt="image" src="https://github.com/user-attachments/assets/b565cea2-0843-47e7-b575-82d67155fb4f" />
<img width="1084" height="266" alt="image" src="https://github.com/user-attachments/assets/6a19d514-6011-44d9-b9b6-f4c8d971c95f" />

```python
status = 201
match status:
  case 200:
    print("OK")
  case 201:
    print("Created")
  case _:
    print("Other")

```
<img width="1494" height="506" alt="image" src="https://github.com/user-attachments/assets/5541e2e3-3208-4521-9c7e-1af8b5362fe8" />
<img width="966" height="252" alt="image" src="https://github.com/user-attachments/assets/26a867a1-9495-44d8-b1f1-4c5023838dc2" />

```python
cmd = "quit"
match cmd:
  case "start":
    print("Starting...")
  case "stop":
    print("Stopping...")
  case _:
    print("Unknown command")
```
<img width="1552" height="536" alt="image" src="https://github.com/user-attachments/assets/e2fab71f-f2da-4e4e-9bb1-eec85084ac1c" />

<img width="1212" height="248" alt="image" src="https://github.com/user-attachments/assets/0e86c1c2-b079-4af1-8cec-79b8b26485d6" />

```python
n = 10
match n:
  case 0 | 1:
    print("Small")
  case x if x % 2 == 0:
    print("Even number:", x)
  case _:
    print("Odd number:", n)
```
<img width="1588" height="452" alt="image" src="https://github.com/user-attachments/assets/6612a7f1-a9c1-49d5-a85f-da8abef2604e" />

# Python None Keyword
<img width="1528" height="630" alt="image" src="https://github.com/user-attachments/assets/0cbd43e8-77e2-4e68-9f3a-4c87600d7ec5" />

```python
x = None

print(x)
```
<img width="1512" height="412" alt="image" src="https://github.com/user-attachments/assets/33e515c5-8384-4449-89a3-94c079082632" />
<img width="1890" height="878" alt="image" src="https://github.com/user-attachments/assets/ad3023df-dba0-458e-9318-a529b1fc0636" />

```python
x = None

if x:
  print("Do you think None is True?")
elif x is False:
  print ("Do you think None is False?")
else:
  print("None is not True, or False, None is just None...")
```
<img width="2136" height="518" alt="image" src="https://github.com/user-attachments/assets/ed87ef58-2423-4661-a7ec-2d8192736cb0" />

# Python nonlocal Keyword

<img width="1622" height="624" alt="image" src="https://github.com/user-attachments/assets/a2a1e2bc-ae4e-4832-a8b9-9c6742cf6a30" />

```python
def myfunc1():
  x = "John"
  def myfunc2():
    nonlocal x
    x = "hello"
  myfunc2()
  return x

print(myfunc1())
```
<img width="1618" height="472" alt="image" src="https://github.com/user-attachments/assets/411a6b04-3846-48f8-9504-9f15016f89a3" />
<img width="1816" height="864" alt="image" src="https://github.com/user-attachments/assets/d26231a0-4d1b-4b1c-adbe-369cfd6a05b9" />

```python
def myfunc1():
  x = "John"
  def myfunc2():
    x = "hello"
  myfunc2()
  return x

print(myfunc1())
```
<img width="1496" height="658" alt="image" src="https://github.com/user-attachments/assets/dc489a89-5125-4127-bf53-5f9470108c3c" />

# Python not Keyword

<img width="1060" height="646" alt="image" src="https://github.com/user-attachments/assets/9c3bcfc0-53a9-499e-924d-fc424588c450" />

```python
x = False

print(not x)
```
<img width="1680" height="304" alt="image" src="https://github.com/user-attachments/assets/c20f82fe-01ff-4f37-b105-b302f98ff209" />
<img width="1780" height="484" alt="image" src="https://github.com/user-attachments/assets/6837e171-00d5-4ba9-b2d5-c4b158d4894b" />

# Python or Keyword
<img width="1082" height="604" alt="image" src="https://github.com/user-attachments/assets/afaea9bb-a869-4a0b-b1cc-84bb0c6fab48" />

```python
x = (5 > 3 or 5 > 10)

print(x)
```
<img width="1802" height="498" alt="image" src="https://github.com/user-attachments/assets/7bc6db80-c8c7-4455-bcd2-cad3a3233d84" />
<img width="1794" height="888" alt="image" src="https://github.com/user-attachments/assets/2428f635-2c3c-4b39-bee3-9f6405cc9b73" />

```python
if 5 > 3 or 5 > 10:
  print("At least one of the statements are True")
else:
  print("None of the statements are True")
```
<img width="2024" height="442" alt="image" src="https://github.com/user-attachments/assets/51e1477d-f920-4db6-ab2d-4a2324a7e65f" />

# Python pass Statement
<img width="1142" height="622" alt="image" src="https://github.com/user-attachments/assets/7b322b96-2bd8-4eea-826b-9949b009da7a" />

```python
for x in [0, 1, 2]:
  pass
```
<img width="1942" height="396" alt="image" src="https://github.com/user-attachments/assets/9650c8a7-9c28-46da-a902-df4b80092a5f" />
<img width="1936" height="972" alt="image" src="https://github.com/user-attachments/assets/1ad84748-b158-4571-960a-6c8e81a4ff78" />

```python
def myfunction():
  pass
```
<img width="1638" height="448" alt="image" src="https://github.com/user-attachments/assets/ef75752d-434a-4f9f-aeb7-d82d49e659c8" />
<img width="1010" height="258" alt="image" src="https://github.com/user-attachments/assets/39b8751f-c10f-4f53-944b-33ece4854b0f" />

```python
class Person:
  pass
```
<img width="1580" height="410" alt="image" src="https://github.com/user-attachments/assets/bd2e4ddf-4833-4d0d-9314-b5bc3899e601" />
<img width="942" height="246" alt="image" src="https://github.com/user-attachments/assets/4a8c63d1-d18e-4f05-be29-133badb7859d" />

```python
a = 33
b = 200

if b > a:
  pass
```
<img width="1552" height="590" alt="image" src="https://github.com/user-attachments/assets/ee6c9068-72d4-48fd-8602-c4f81ff77a3d" />

# Python raise Keyword
<img width="1134" height="644" alt="image" src="https://github.com/user-attachments/assets/2d99569e-6a5f-40b2-b530-217c93098b5e" />

```python
x = -1

if x < 0:
  raise Exception("Sorry, no numbers below zero")
```
<img width="2234" height="388" alt="image" src="https://github.com/user-attachments/assets/e18c82eb-9107-4827-97da-a5e8fd22be8f" />
<img width="1556" height="794" alt="image" src="https://github.com/user-attachments/assets/ce65df13-fc2a-4653-85ca-ae066e0116b7" />

```python
x = "hello"

if not type(x) is int:
  raise TypeError("Only integers are allowed")
```
<img width="2244" height="554" alt="image" src="https://github.com/user-attachments/assets/010c6881-32da-480c-8324-3fd1b5e9a24d" />

# Python return Keyword
<img width="1216" height="646" alt="image" src="https://github.com/user-attachments/assets/f3ab99c0-eed0-45c4-83ee-f96bd7e288ad" />

```python
def myfunction():
  return 3+3

print(myfunction())
```
<img width="1392" height="486" alt="image" src="https://github.com/user-attachments/assets/dc71246a-fb58-4600-bc87-3473b2ce233f" />
<img width="1212" height="676" alt="image" src="https://github.com/user-attachments/assets/c7308203-b9dc-4d0b-afd7-905456236068" />

```python
def myfunction():
  return 3+3
  print("Hello, World!")

print(myfunction())
```
<img width="1426" height="420" alt="image" src="https://github.com/user-attachments/assets/8da88aa9-4b2b-42cd-a3eb-468682299b1d" />

# Python True Keyword
<img width="1134" height="840" alt="image" src="https://github.com/user-attachments/assets/dbba393d-f713-4bff-ae17-5eb879fed49e" />
<img width="1538" height="416" alt="image" src="https://github.com/user-attachments/assets/19e9bc37-c221-4432-ab75-3b0fb45dc633" />
<img width="1532" height="826" alt="image" src="https://github.com/user-attachments/assets/b6dd6aaa-b59c-468d-9caa-c6526de2c4a0" />

```python
print(5 < 6)

print(2 in [1,2,3])

print(5 is 5)

print(5 == 5)

print(5 == 5 or 6 == 7)

print(5 == 5 and 7 == 7)

print("hello" is not "goodbye")

print(not(5 == 7))

print(4 not in [1,2,3])

```
<img width="1466" height="910" alt="image" src="https://github.com/user-attachments/assets/9a6cd7ff-ed15-42fd-b678-4b2739324695" />

# Python try Keyword
<img width="1200" height="620" alt="image" src="https://github.com/user-attachments/assets/3996463f-b558-400c-bd3e-f53e04dd0a33" />

```python
try:
  x > 3
except:
  print("Something went wrong")
```
<img width="1980" height="888" alt="image" src="https://github.com/user-attachments/assets/1fb544ba-b1e4-4b95-bc72-5e66c718597f" />

```python
try:
  x > 3
except:
  Exception("Something went wrong")
```
<img width="2290" height="424" alt="image" src="https://github.com/user-attachments/assets/adb76cf6-0ad9-4fe1-ba7a-dc0653ed6a47" />

# Python while Keyword
<img width="1210" height="612" alt="image" src="https://github.com/user-attachments/assets/6c09cbcd-d75d-443b-acef-2c3350d4b580" />

```python
x = 0

while x < 9:
  print(x)
  x = x + 1

```
<img width="1470" height="614" alt="image" src="https://github.com/user-attachments/assets/331993a9-da12-425c-9541-d486006e20cc" />
<img width="1072" height="428" alt="image" src="https://github.com/user-attachments/assets/2f3aa984-9dd5-4df4-8c2c-a63654efe0d1" />
