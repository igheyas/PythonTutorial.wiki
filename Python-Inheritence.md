Source:https://www.w3schools.com/python/python_inheritance.asp
<img width="1556" height="760" alt="image" src="https://github.com/user-attachments/assets/28378984-74c3-4ece-af37-df27bfa0aca5" />
<img width="1608" height="194" alt="image" src="https://github.com/user-attachments/assets/0d00d200-78b0-40e5-b38c-f049ba469c0d" />

```python
class Person:
  def __init__(self, fname, lname):
    self.firstname = fname
    self.lastname = lname

  def printname(self):
    print(self.firstname, self.lastname)

#Use the Person class to create an object, and then execute the printname method:

x = Person("John", "Doe")
x.printname()
```
<img width="1192" height="466" alt="image" src="https://github.com/user-attachments/assets/0d155042-a433-4cd6-a0c5-c450ac485e42" />
<img width="1852" height="544" alt="image" src="https://github.com/user-attachments/assets/dec36912-a049-48a5-adff-32e63b678d11" />

```python
class Student(Person):
  pass
```
<img width="610" height="116" alt="image" src="https://github.com/user-attachments/assets/7564e191-fe65-4839-b795-af6b7868cf03" />
<img width="1868" height="536" alt="image" src="https://github.com/user-attachments/assets/723c3efc-90ec-48a1-9f2b-8fd37642a5ea" />

```python
x = Student("Mike", "Olsen")
x.printname()
```
<img width="534" height="164" alt="image" src="https://github.com/user-attachments/assets/215c57b3-23e1-4758-9022-3c71af72f3c6" />
<img width="1888" height="1162" alt="image" src="https://github.com/user-attachments/assets/1c1081af-4bc9-4a9b-aaa7-84e8cd4562f7" />
<img width="1978" height="652" alt="image" src="https://github.com/user-attachments/assets/c184dd63-63c5-4345-aa18-09df4ce95668" />

```python
class Student(Person):
  def __init__(self, fname, lname):
    Person.__init__(self, fname, lname)
```
<img width="1592" height="570" alt="image" src="https://github.com/user-attachments/assets/64c3131d-cd1e-4d24-b373-2f0dde1b17af" />
<img width="1890" height="238" alt="image" src="https://github.com/user-attachments/assets/8214db20-1aad-4ff9-b6d2-71a3c2bed707" />
<img width="1886" height="392" alt="image" src="https://github.com/user-attachments/assets/010d86d7-60f1-4849-a56c-508aba7a37ac" />

```python
class Student(Person):
  def __init__(self, fname, lname):
    super().__init__(fname, lname)
```
<img width="1534" height="676" alt="image" src="https://github.com/user-attachments/assets/d6f76dde-fbad-41dd-9854-07cd77125417" />
<img width="1906" height="552" alt="image" src="https://github.com/user-attachments/assets/c953c125-ab7b-48e6-baed-38ff5affb6eb" />

```python
class Student(Person):
  def __init__(self, fname, lname):
    super().__init__(fname, lname)
    self.graduationyear = 2019
```
<img width="1488" height="624" alt="image" src="https://github.com/user-attachments/assets/ed22d576-e0df-4986-a280-1e50f750ebce" />
<img width="1924" height="418" alt="image" src="https://github.com/user-attachments/assets/4b28d35c-2228-4529-a841-0ae4b1ab8594" />
