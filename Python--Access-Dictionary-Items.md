Source:https://www.w3schools.com/python/python_dictionaries_access.asp

<img width="1504" height="818" alt="image" src="https://github.com/user-attachments/assets/65848517-cf31-45d3-9b6a-6041f0fd7af4" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
x = thisdict["model"]

```

<img width="760" height="424" alt="image" src="https://github.com/user-attachments/assets/88a894b9-4e7b-4e82-b7bc-90ecea86b9fd" />

<img width="1102" height="320" alt="image" src="https://github.com/user-attachments/assets/3f1b08ab-a6fc-4c51-a166-93a4d089658c" />

```python
x = thisdict.get("model")

```

<img width="1600" height="416" alt="image" src="https://github.com/user-attachments/assets/98499874-2ed0-46cf-9d15-0e465a9b6216" />

<img width="1306" height="470" alt="image" src="https://github.com/user-attachments/assets/293a05d0-74f0-4d0b-bcc2-47bbfd170625" />

```python
x = thisdict.keys()
```

<img width="1952" height="524" alt="image" src="https://github.com/user-attachments/assets/6bcdeaaa-99ff-4ca7-9572-cfe742260c47" />

<img width="1948" height="352" alt="image" src="https://github.com/user-attachments/assets/092653b4-7272-4b46-b37c-e1aea42aa574" />

```python
car = {
"brand": "Ford",
"model": "Mustang",
"year": 1964
}

x = car.keys()

print(x) #before the change

car["color"] = "white"

print(x) #after the change
```
<img width="2240" height="698" alt="image" src="https://github.com/user-attachments/assets/e6c674a2-4720-4ffc-b9d6-2d93541b9c16" />

<img width="1242" height="438" alt="image" src="https://github.com/user-attachments/assets/ff085599-f648-4dcd-9890-dd7b307c74b0" />

```python
x = thisdict.values()
```
<img width="1944" height="560" alt="image" src="https://github.com/user-attachments/assets/7c6c74f4-3ac8-4994-ab44-8cad0b3e3987" />

<img width="1952" height="354" alt="image" src="https://github.com/user-attachments/assets/a00f775b-0751-4870-9fcc-72cd5f14b4a5" />

```python
car = {
"brand": "Ford",
"model": "Mustang",
"year": 1964
}

x = car.values()

print(x) #before the change

car["year"] = 2020

print(x) #after the change
```
<img width="866" height="648" alt="image" src="https://github.com/user-attachments/assets/e54ccf23-75b4-43ff-b9b0-e4e33535aec2" />
<img width="1986" height="666" alt="image" src="https://github.com/user-attachments/assets/b8cde3a7-1c70-4999-832c-d1475031e314" />
<img width="1466" height="234" alt="image" src="https://github.com/user-attachments/assets/c94e3fd9-d731-4b79-b917-36491426dcf8" />

```python
car = {
"brand": "Ford",
"model": "Mustang",
"year": 1964
}

x = car.values()

print(x) #before the change

car["color"] = "red"

print(x) #after the change
```
<img width="944" height="638" alt="image" src="https://github.com/user-attachments/assets/34867fce-edc3-486f-a994-8d761e5435b3" />
<img width="2124" height="652" alt="image" src="https://github.com/user-attachments/assets/afbfcc7d-114a-44a0-963c-1bc0fd158243" />
<img width="1244" height="462" alt="image" src="https://github.com/user-attachments/assets/806714ab-9770-4aac-b4a2-d56ee71bb0d6" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = thisdict.items()

print(x)
```
<img width="2304" height="544" alt="image" src="https://github.com/user-attachments/assets/ceaf9562-9f89-4121-8f74-e247ec35a478" />

<img width="1916" height="406" alt="image" src="https://github.com/user-attachments/assets/6d00979e-70e1-473e-9447-fd0a3cc64680" />

```python
car = {
"brand": "Ford",
"model": "Mustang",
"year": 1964
}

x = car.items()

print(x) #before the change

car["year"] = 2020

print(x) #after the change
```
<img width="1486" height="636" alt="image" src="https://github.com/user-attachments/assets/75346f85-a61a-486b-806c-35d352b985da" />
<img width="1492" height="212" alt="image" src="https://github.com/user-attachments/assets/b6e7b583-ced6-4f95-9cb2-c36fdfca6b51" />

```python
car = {
"brand": "Ford",
"model": "Mustang",
"year": 1964
}

x = car.items()

print(x) #before the change

car["color"] = "red"

print(x) #after the change
```
<img width="1634" height="642" alt="image" src="https://github.com/user-attachments/assets/03eac9fd-fb91-43ce-9bba-82833a1e169e" />
<img width="1406" height="462" alt="image" src="https://github.com/user-attachments/assets/05c018a5-c674-4618-b952-4c3d44deb343" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
if "model" in thisdict:
  print("Yes, 'model' is one of the keys in the thisdict dictionary")
```

<img width="2234" height="468" alt="image" src="https://github.com/user-attachments/assets/5656d15a-6498-457b-8e3c-38f2683bcfcf" />
