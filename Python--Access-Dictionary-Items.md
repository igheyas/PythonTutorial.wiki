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
