[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-If-Statement)

Source:https://www.w3schools.com/python/python_if_logical.asp
<img width="1456" height="658" alt="image" src="https://github.com/user-attachments/assets/1d7179d5-ffaf-4a9a-9c6c-ab3632acd277" />
<img width="1968" height="484" alt="image" src="https://github.com/user-attachments/assets/2e6908e0-c248-4cff-9d53-ead2dd1f8986" />

```python
a = 200
b = 33
c = 500
if a > b and c > a:
  print("Both conditions are True"
```
<img width="730" height="346" alt="image" src="https://github.com/user-attachments/assets/6554e186-9dc0-4de7-a0ed-a86e5ba4127d" />
<img width="1982" height="470" alt="image" src="https://github.com/user-attachments/assets/cbc39f42-f0b0-4356-b4ad-10265de520c6" />

```python
a = 200
b = 33
c = 500
if a > b or a > c:
  print("At least one of the conditions is True")
```
<img width="912" height="340" alt="image" src="https://github.com/user-attachments/assets/884dee96-1333-4ec6-b552-ec8f4a928a96" />

<img width="1532" height="416" alt="image" src="https://github.com/user-attachments/assets/2beab602-23ee-4f8c-bebf-04f0b009a3ab" />

```python
a = 33
b = 200
if not a > b:
  print("a is NOT greater than b")
```
<img width="930" height="298" alt="image" src="https://github.com/user-attachments/assets/405f5d7b-0990-4616-83a7-ef31435e58ed" />
<img width="1584" height="434" alt="image" src="https://github.com/user-attachments/assets/d5b6b894-d703-405c-9b20-e6b4f57d9519" />

```python
age = 25
is_student = False
has_discount_code = True

if (age < 18 or age > 65) and not is_student or has_discount_code:
  print("Discount applies!")
```
<img width="1108" height="386" alt="image" src="https://github.com/user-attachments/assets/4e5539e9-43fb-4526-8373-96c182b91d57" />
<img width="1570" height="724" alt="image" src="https://github.com/user-attachments/assets/1b7aa93d-b0b8-448d-b76b-81a52137b4ce" />
<img width="1654" height="542" alt="image" src="https://github.com/user-attachments/assets/38788459-c567-4fce-8b81-c7c056b920c9" />
<img width="1850" height="418" alt="image" src="https://github.com/user-attachments/assets/9daf8429-dbaf-4913-b0cb-c700f1c3fc90" />

```python
temperature = 25
is_raining = False
is_weekend = True

if (temperature > 20 and not is_raining) or is_weekend:
  print("Great day for outdoor activities!")
```
<img width="904" height="348" alt="image" src="https://github.com/user-attachments/assets/e130b45c-118a-451e-8419-b3776f7aded6" />
<img width="632" height="340" alt="image" src="https://github.com/user-attachments/assets/5a57299f-8e2c-4a8b-9954-f1e9c15ae0ff" />

```python
username = "Tobias"
password = "secret123"
is_verified = True

if username and password and is_verified:
  print("Login successful")
else:
  print("Login failed")
```
<img width="690" height="374" alt="image" src="https://github.com/user-attachments/assets/21875fe2-b58e-46e6-b942-95af0152ffac" />
<img width="1536" height="344" alt="image" src="https://github.com/user-attachments/assets/f70ac77b-d873-4ff4-8506-594a6a65d110" />
<img width="750" height="206" alt="image" src="https://github.com/user-attachments/assets/385c260e-b6e4-4b0c-9d6b-b247457e8c5d" />

```python
score = 85

if score >= 0 and score <= 100:
  print("Valid score")
else:
  print("Invalid score")
```
<img width="1562" height="340" alt="image" src="https://github.com/user-attachments/assets/2bef37ce-2583-4efa-9518-917c2fcf710c" />
