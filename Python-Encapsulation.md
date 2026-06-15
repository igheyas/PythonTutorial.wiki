Source: https://www.w3schools.com/python/python_encapsulation.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1958" height="804" alt="image" src="https://github.com/user-attachments/assets/0c0677c1-cfe7-4f4b-a505-d41f54154dc6" />
<img width="1368" height="466" alt="image" src="https://github.com/user-attachments/assets/b3311a31-d4e4-40ea-8f49-1aa7ac8a6f56" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age # Private property

p1 = Person("Emil", 25)
print(p1.name)
print(p1.__age) # This will cause an error
```
<img width="2308" height="520" alt="image" src="https://github.com/user-attachments/assets/fcb0e861-1927-4597-bc76-19f5c9cdf9ad" />
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
<img width="1274" height="266" alt="image" src="https://github.com/user-attachments/assets/6309eaaa-dce7-4e98-b44a-61aacbc8ec42" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age # Private property
  def __str__(self):
    return f"The age: {self.__age}"

p1 = Person("Emil", 25)
print(p1.name)
print(p1) # This will cause an error
```
<img width="920" height="478" alt="image" src="https://github.com/user-attachments/assets/e67e6cff-6203-4a95-8e7a-5be91cfe98d8" />


bbbbbbbbbbbbbbbbbbbbbbbbb
<img width="1044" height="472" alt="image" src="https://github.com/user-attachments/assets/2b56de74-a523-4cfa-a425-944fcb1960ab" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age

  def get_age(self):
    return self.__age

p1 = Person("Tobias", 25)
print(p1.get_age())
```
<img width="1334" height="432" alt="image" src="https://github.com/user-attachments/assets/b29d20e6-cf6e-495d-b86e-8e8cbb2d7840" />
<img width="1230" height="586" alt="image" src="https://github.com/user-attachments/assets/32e144cd-587e-49cf-a521-5c1be0163550" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age

  def get_age(self):
    return self.__age

  def set_age(self, age):
    if age > 0:
      self.__age = age
    else:
      print("Age must be positive")

p1 = Person("Tobias", 25)
print(p1.get_age())

p1.set_age(26)
print(p1.get_age())
```
<img width="2042" height="924" alt="image" src="https://github.com/user-attachments/assets/b4634c49-6703-4998-97c6-34eaa7219e8c" />

<img width="1570" height="660" alt="image" src="https://github.com/user-attachments/assets/76315c66-9477-4d19-8849-e86b645f19eb" />

```python
class Student:
  def __init__(self, name):
    self.name = name
    self.__grade = 0

  def set_grade(self, grade):
    if 0 <= grade <= 100:
      self.__grade = grade
    else:
      print("Grade must be between 0 and 100")

  def get_grade(self):
    return self.__grade

  def get_status(self):
    if self.__grade >= 60:
      return "Passed"
    else:
      return "Failed"

student = Student("Emil")
student.set_grade(85)
print(student.get_grade())
print(student.get_status())
```

<img width="966" height="852" alt="image" src="https://github.com/user-attachments/assets/bbe9db88-e8c8-40f4-83f4-ca8a81fde38b" />
<img width="1634" height="1074" alt="image" src="https://github.com/user-attachments/assets/eedfcb71-a483-4cd8-afaa-9542052162e4" />

```python
class Person:
  def __init__(self, name, salary):
    self.name = name
    self._salary = salary # Protected property

p1 = Person("Linus", 50000)
print(p1.name)
print(p1._salary) # Can access, but shouldn't
```
<img width="794" height="364" alt="image" src="https://github.com/user-attachments/assets/c62dff77-c8d9-446f-a0ad-4fdfcc504395" />

<img width="1560" height="492" alt="image" src="https://github.com/user-attachments/assets/dc08bd4b-7c89-440c-868a-7357febef487" />
<img width="1890" height="240" alt="image" src="https://github.com/user-attachments/assets/61fde4b3-6711-4a4b-9f49-1c4dde2b0fb4" />

<img width="1902" height="1056" alt="image" src="https://github.com/user-attachments/assets/88e2d690-8541-4185-ad49-95ec13d9f8a5" />
<img width="1214" height="482" alt="image" src="https://github.com/user-attachments/assets/5478d74b-ceb8-4978-908f-277a79415002" />
<img width="1720" height="734" alt="image" src="https://github.com/user-attachments/assets/0b3ca13c-1eec-4c29-83c9-9e3ea6cdb001" />
<img width="1500" height="586" alt="image" src="https://github.com/user-attachments/assets/bad01af7-ea6e-47d2-8101-860a229cf772" />
<img width="1276" height="342" alt="image" src="https://github.com/user-attachments/assets/240f5b73-e7bf-4f21-886f-7ec83bf97476" />
<img width="1636" height="746" alt="image" src="https://github.com/user-attachments/assets/bacd3eff-4a1b-444f-a438-64ad49c645e9" />
<img width="1494" height="322" alt="image" src="https://github.com/user-attachments/assets/987a0050-ca90-434a-aff2-18863e2e24ed" />
<img width="1298" height="466" alt="image" src="https://github.com/user-attachments/assets/f5fe9023-cd5f-4328-bd6b-70f56def0e32" />

```python
class Calculator:
  def __init__(self):
    self.result = 0

  def __validate(self, num):
    if not isinstance(num, (int, float)):
      return False
    return True

  def add(self, num):
    if self.__validate(num):
      self.result += num
    else:
      print("Invalid number")

calc = Calculator()
calc.add(10)
calc.add(5)
print(calc.result)
# calc.__validate(5) # This would cause an error

```
<img width="836" height="744" alt="image" src="https://github.com/user-attachments/assets/e50866c5-57ab-4f41-8054-6859fffc5e63" />
<img width="1658" height="904" alt="image" src="https://github.com/user-attachments/assets/baa40ace-f993-438f-a1ae-2729627fb241" />
<img width="1886" height="666" alt="image" src="https://github.com/user-attachments/assets/c5f9a2ca-90cb-4a1a-960d-b50df8c75216" />
<img width="1450" height="678" alt="image" src="https://github.com/user-attachments/assets/f1ea0790-bf3b-4e39-9cda-f35c0f63db35" />
<img width="1312" height="842" alt="image" src="https://github.com/user-attachments/assets/eb705a66-0e89-416b-830d-8291fffa25f3" />
<img width="988" height="562" alt="image" src="https://github.com/user-attachments/assets/c9a32375-c487-492f-81c5-e3f52a1a4c3a" />
<img width="1410" height="784" alt="image" src="https://github.com/user-attachments/assets/82d8c8af-0f3f-4650-9537-d0ab25b77db5" />
<img width="698" height="180" alt="image" src="https://github.com/user-attachments/assets/975a19da-8877-40be-b6dc-300a352ada86" />

```python
__validate(42)       
# isinstance(42, (int,float)) = True
# not True = False
# condition fails → skip return False
# → return True ✅

__validate("hello")  
# isinstance("hello", (int,float)) = False
# not False = True
# condition passes → return False ✅

__validate(3.14)     
# isinstance(3.14, (int,float)) = True
# not True = False
# condition fails → skip return False
# → return True ✅
```
<img width="1316" height="846" alt="image" src="https://github.com/user-attachments/assets/b94755ee-dcdd-426b-9af0-0d5a2e9df73a" />
<img width="1754" height="1060" alt="image" src="https://github.com/user-attachments/assets/e4fca914-3fdc-4d06-aea8-3ab0371b424d" />
<img width="1656" height="920" alt="image" src="https://github.com/user-attachments/assets/88b18e47-7d00-4690-9fb9-bb5b326f641f" />
<img width="1266" height="1038" alt="image" src="https://github.com/user-attachments/assets/6659e40e-8e00-4ec2-9fb8-6c2710f9fcf4" />
<img width="1578" height="658" alt="image" src="https://github.com/user-attachments/assets/55e0399a-ebe0-4103-a634-8d727384a84b" />
<img width="1848" height="306" alt="image" src="https://github.com/user-attachments/assets/11bf91c2-e6ee-443d-bca5-78ccc8d327f4" />
<img width="1822" height="638" alt="image" src="https://github.com/user-attachments/assets/4fa47394-1d77-4807-a475-44bc10e53c20" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age

p1 = Person("Emil", 30)

# This is how Python mangles the name:
print(p1._Person__age) # Not recommended!
```
<img width="1458" height="502" alt="image" src="https://github.com/user-attachments/assets/d9f2bcd9-2400-4ed5-a424-7da38b01c4b9" />
<img width="1834" height="272" alt="image" src="https://github.com/user-attachments/assets/91c4d80a-962b-44a5-a7b2-4430b35dd1de" />


```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age

  def get_age(self):
    
    return self.__age

  def set_age(self, age):
    if age > 0:
      self.__age = age
    else:
      print("Age must be positive")

p1 = Person("Tobias", 25)
print(p1.get_age())

p1.set_age(26)
print(p1.get_age())
```
<img width="1016" height="834" alt="image" src="https://github.com/user-attachments/assets/b173f343-df73-49c0-a3da-6221d592c3d8" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.__age = age

  def get_age(self):
    self.__age=30
    return self.__age

  def set_age(self, age):
    if age > 0:
      self.__age = age
    else:
      print("Age must be positive")

p1 = Person("Tobias",25)
print(p1.get_age())

p1.set_age(26)
print(p1.get_age())
```
<img width="1088" height="830" alt="image" src="https://github.com/user-attachments/assets/dc066bee-d0a3-40b1-9834-9f013acae44f" />
<img width="1592" height="886" alt="image" src="https://github.com/user-attachments/assets/7de4f0bd-9e16-457f-b11b-168639c1f1c0" />
<img width="1476" height="480" alt="image" src="https://github.com/user-attachments/assets/b36e777b-10f8-4b4a-a962-31f3de66b75d" />
<img width="1226" height="832" alt="image" src="https://github.com/user-attachments/assets/42c6fbb0-e086-4abe-8ee9-2196117ae023" />
<img width="1576" height="804" alt="image" src="https://github.com/user-attachments/assets/0bf2009e-cfd6-4b6a-9bc7-f05b8fe9fcac" />
<img width="1834" height="868" alt="image" src="https://github.com/user-attachments/assets/e47f84e5-395e-43f6-92ba-981e87c4be7f" />
<img width="1600" height="708" alt="image" src="https://github.com/user-attachments/assets/d7d564c3-24bc-4aaa-85e0-1a121dcb6c74" />
<img width="1528" height="524" alt="image" src="https://github.com/user-attachments/assets/f52c94b6-da0e-431b-9722-715a3a5b7992" />
