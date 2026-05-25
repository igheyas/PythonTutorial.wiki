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
<img width="1728" height="662" alt="image" src="https://github.com/user-attachments/assets/eeece547-80ad-44b2-8a0f-192b3e239a25" />
<img width="1344" height="240" alt="image" src="https://github.com/user-attachments/assets/fa2ded14-5a2f-47e9-91dd-501147eb0cce" />

```python
import json

print(json.dumps({"name": "John", "age": 30}))
print(json.dumps(["apple", "bananas"]))
print(json.dumps(("apple", "bananas")))
print(json.dumps("hello"))
print(json.dumps(42))
print(json.dumps(31.76))
print(json.dumps(True))
print(json.dumps(False))
print(json.dumps(None))
```

<img width="1834" height="604" alt="image" src="https://github.com/user-attachments/assets/5c174ec2-e785-42e0-a711-7d1932ad9bf8" />

<img width="1920" height="1070" alt="image" src="https://github.com/user-attachments/assets/fbc59e8c-0a1a-4f94-8de8-1f02a3184088" />

# Explanation: Teacher CP
<img width="2026" height="1086" alt="image" src="https://github.com/user-attachments/assets/914631f6-e3af-484c-9fe7-b5155f054499" />

<img width="1724" height="776" alt="image" src="https://github.com/user-attachments/assets/7758bb95-7e44-420a-bea5-59878d86ec70" />
<img width="864" height="628" alt="image" src="https://github.com/user-attachments/assets/5206e125-020d-497c-95d5-2b9733685efe" />
<img width="1242" height="726" alt="image" src="https://github.com/user-attachments/assets/99e3f62b-ec37-4d58-9ff1-27c4012265e1" />
<img width="1552" height="424" alt="image" src="https://github.com/user-attachments/assets/18489ff8-83e6-46e5-be6d-98a6067f5840" />
<img width="1134" height="852" alt="image" src="https://github.com/user-attachments/assets/d5fdae45-fa16-475a-ac7b-ae88e0859086" />
<img width="1616" height="694" alt="image" src="https://github.com/user-attachments/assets/9cfd3edc-f484-4207-beb7-971a6c44b51a" />
<img width="1288" height="916" alt="image" src="https://github.com/user-attachments/assets/1b9152e5-98da-4816-b836-f5e178d61872" />
<img width="1394" height="840" alt="image" src="https://github.com/user-attachments/assets/416ebe66-32d3-40a3-8ab8-85e5e0ebc096" />
<img width="1378" height="1018" alt="image" src="https://github.com/user-attachments/assets/0c6ed296-e8af-4ea3-a07e-a0ca6133d87e" />
<img width="928" height="288" alt="image" src="https://github.com/user-attachments/assets/a806a7b7-98f6-46a2-8087-9457ffe6280b" />
<img width="1736" height="932" alt="image" src="https://github.com/user-attachments/assets/108d711b-dfe5-46a1-b581-1d9b798b0f90" />
<img width="1258" height="506" alt="image" src="https://github.com/user-attachments/assets/4c9d2444-5c2c-4c18-8fbd-cb73aa24efab" />
<img width="1470" height="652" alt="image" src="https://github.com/user-attachments/assets/ff5adb5c-ea64-456b-ba3d-61953d888bb8" />
<img width="1456" height="816" alt="image" src="https://github.com/user-attachments/assets/cee710f6-4668-41a6-92ab-7a6f1f8ce719" />
<img width="1392" height="894" alt="image" src="https://github.com/user-attachments/assets/bf084030-1e70-4498-b743-92cdabfcead1" />
<img width="1452" height="794" alt="image" src="https://github.com/user-attachments/assets/d79e4634-c826-4431-9bc0-720164fa7608" />
<img width="1356" height="206" alt="image" src="https://github.com/user-attachments/assets/b8970b74-5444-43cf-9a9d-4272bdbf9e4d" />

<img width="1260" height="250" alt="image" src="https://github.com/user-attachments/assets/904d3446-f426-43b0-b709-616add5e8d49" />

```python
import json

x = {
  "name": "John",
  "age": 30,
  "married": True,
  "divorced": False,
  "children": ("Ann","Billy"),
  "pets": None,
  "cars": [
    {"model": "BMW 230", "mpg": 27.5},
    {"model": "Ford Edge", "mpg": 24.1}
  ]
}

print(json.dumps(x))

```
<img width="2046" height="494" alt="image" src="https://github.com/user-attachments/assets/d7dcd066-0410-4fdb-ba5d-7aea9b6914c0" />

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

