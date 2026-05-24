Source:https://www.w3schools.com/python/python_json.asp

<img width="1446" height="800" alt="image" src="https://github.com/user-attachments/assets/b87210a0-b20e-4bda-b26c-7e5308d765b7" />
<img width="1486" height="654" alt="image" src="https://github.com/user-attachments/assets/fe3429a3-1553-4fea-949c-f883233fcfbc" />

```python
import json

# some JSON:
x =  '{ "name":"John", "age":30, "city":"New York"}'

# parse x:
y = json.loads(x)

# the result is a Python dictionary:
print(y["age"])

```
<img width="952" height="494" alt="image" src="https://github.com/user-attachments/assets/8c460993-9389-40ca-84ec-6e087e8cab98" />

<img width="1542" height="428" alt="image" src="https://github.com/user-attachments/assets/e042323f-1430-44a3-9393-e3164a34f7a8" />

```python
import json

# a Python object (dict):
x = {
  "name": "John",
  "age": 30,
  "city": "New York"
}

# convert into JSON:
y = json.dumps(x)

# the result is a JSON string:
print(y)
```
<img width="958" height="628" alt="image" src="https://github.com/user-attachments/assets/b4171848-3060-490b-8238-13bd6d954c3c" />


# Learning ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<img width="1528" height="1018" alt="image" src="https://github.com/user-attachments/assets/4985182f-b513-463c-9cf1-566c66ccbd27" />
<img width="1202" height="542" alt="image" src="https://github.com/user-attachments/assets/54607860-4aab-4ed1-924a-d8bb4564fe0b" />
<img width="1420" height="872" alt="image" src="https://github.com/user-attachments/assets/03705294-369e-49e0-be60-4f0759d177da" />
<img width="806" height="260" alt="image" src="https://github.com/user-attachments/assets/239b6cf5-5ed8-4a9b-a3c1-9acb5dd4d459" />

```python
import json

data = {
    "name": "Emil",
    "age": 25,
    "married": False,
    "cars": ["Ford", "BMW"]
}

json_string = json.dumps(data)
print(json_string)
→ '{"name": "Emil", "age": 25, "married": false, "cars": ["Ford", "BMW"]}'
print(type(json_string))
→ <class 'str'>   # it's a STRING now!
```
<img width="788" height="142" alt="image" src="https://github.com/user-attachments/assets/513c44e6-c043-4b4c-8498-4756943e52b1" />

```python
json_string = '{"name": "Emil", "age": 25}'

data = json.loads(json_string)
print(data)
→ {"name": "Emil", "age": 25}
print(type(data))
→ <class 'dict'>   # it's a DICT now!
print(data["name"])
→ "Emil"

```
<img width="1456" height="968" alt="image" src="https://github.com/user-attachments/assets/a2e8cc65-2819-463c-a71e-fc90b6d13329" />
<img width="1216" height="470" alt="image" src="https://github.com/user-attachments/assets/c7a6e5f9-9299-4efd-8d5c-79154520e80a" />
<img width="700" height="136" alt="image" src="https://github.com/user-attachments/assets/2d1cdbdf-0e4e-42a7-a05c-ab697414bea2" />

```python
data = {"name": "Emil", "age": 25}

with open("data.json", "w") as f:
    json.dump(data, f)
# creates data.json file containing JSON
```
<img width="600" height="108" alt="image" src="https://github.com/user-attachments/assets/9bb32b84-3e37-4b8e-9040-6614008a0d74" />

```python
with open("data.json", "r") as f:
    data = json.load(f)

print(data)         → {"name": "Emil", "age": 25}
print(type(data))   → <class 'dict'>
```
<img width="844" height="132" alt="image" src="https://github.com/user-attachments/assets/3d7d2cc3-5aa9-482c-be0a-ee09cf06bbb0" />

```python
data = {"name": "Emil", "age": 25, "cars": ["Ford", "BMW"]}

# Default — compact
json.dumps(data)
→ '{"name": "Emil", "age": 25, "cars": ["Ford", "BMW"]}'

# Pretty printed with indent
json.dumps(data, indent=4)
→ {
      "name": "Emil",
      "age": 25,
      "cars": [
          "Ford",
          "BMW"
      ]
  }

# Sort keys alphabetically
json.dumps(data, indent=4, sort_keys=True)
→ {
      "age": 25,
      "cars": ["Ford", "BMW"],
      "name": "Emil"
  }
```
<img width="996" height="96" alt="image" src="https://github.com/user-attachments/assets/cf0379cc-74d7-4ebd-9eac-6ffb14ebd5f2" />

```python
import json

# Simulating API response (comes as JSON string)
api_response = '{"status": "ok", "temperature": 15.5, "city": "London"}'

# Convert to Python dict
weather = json.loads(api_response)

# Now use it like a normal dict
print(weather["city"])          → "London"
print(weather["temperature"])   → 15.5

# Modify and convert back to JSON
weather["temperature"] = 16.0
updated = json.dumps(weather)
print(updated)
→ '{"status": "ok", "temperature": 16.0, "city": "London"}'
```
<img width="1440" height="716" alt="image" src="https://github.com/user-attachments/assets/fa5f076e-9016-43c9-82af-00d40a13ec92" />

