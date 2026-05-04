Source: https://www.w3schools.com/python/python_encapsulation.asp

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
<img width="1274" height="266" alt="image" src="https://github.com/user-attachments/assets/6309eaaa-dce7-4e98-b44a-61aacbc8ec42" />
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
