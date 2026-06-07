Source: https://www.w3schools.com/python/python_ref_dictionary.asp
<img width="1078" height="432" alt="image" src="https://github.com/user-attachments/assets/28545494-c6e8-4e4c-ae34-b36af615f18a" />
<img width="1898" height="946" alt="image" src="https://github.com/user-attachments/assets/8485ae18-3cbc-496b-bc0d-60c41df8e12b" />

# Python Dictionary clear() Method
<img width="1336" height="538" alt="image" src="https://github.com/user-attachments/assets/2daf0078-541d-4cf3-bd54-f2c7b5ab4cd8" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

car.clear()

print(car)
```
<img width="1524" height="502" alt="image" src="https://github.com/user-attachments/assets/7dfa81bf-b52f-43ea-a022-9c5312be7b14" />
<img width="1118" height="668" alt="image" src="https://github.com/user-attachments/assets/0e833c2a-bbc1-455f-b046-1b4f99383cb4" />

# Python Dictionary copy() Method

<img width="1350" height="512" alt="image" src="https://github.com/user-attachments/assets/1f14b84f-9dd8-414d-9521-92a9873f7005" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.copy()

print(x)
```
<img width="2146" height="404" alt="image" src="https://github.com/user-attachments/assets/6592b0cf-c818-4818-9ce3-0035f65a6ebc" />
<img width="1068" height="702" alt="image" src="https://github.com/user-attachments/assets/50b77d5e-f3d0-4b78-ac32-fb57c54d8448" />

# Python Dictionary fromkeys() Method
<img width="1452" height="506" alt="image" src="https://github.com/user-attachments/assets/85396f46-d032-4e7a-a9cf-5a74a8aebdbf" />

```python
x = ('key1', 'key2', 'key3')
y = 0

thisdict = dict.fromkeys(x, y)

print(thisdict)
```
<img width="1784" height="258" alt="image" src="https://github.com/user-attachments/assets/440764e4-b9b2-4f93-8d16-61ba3aed4e43" />
<img width="1544" height="890" alt="image" src="https://github.com/user-attachments/assets/064a88d8-3c53-4225-8b46-7ff8087f8263" />
<img width="1086" height="344" alt="image" src="https://github.com/user-attachments/assets/a6be5422-5cee-4d10-b9a5-288aab1dbab0" />

```python
x = ('key1', 'key2', 'key3')

thisdict = dict.fromkeys(x)

print(thisdict)
```

<img width="1904" height="384" alt="image" src="https://github.com/user-attachments/assets/4b6f6a17-549c-4d24-8acb-77e35825576f" />

# Python Dictionary get() Method

<img width="1270" height="462" alt="image" src="https://github.com/user-attachments/assets/1cc9f14f-5083-457f-b758-635b47c64c32" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.get("model")

print(x)
```
<img width="1458" height="486" alt="image" src="https://github.com/user-attachments/assets/b92f8b3f-46c5-408a-b03f-21ca4fb735f4" />

<img width="1682" height="1252" alt="image" src="https://github.com/user-attachments/assets/b5cbbd2b-9568-4577-a25f-34b5c2784bdf" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.get("price", 15000)

print(x)
```
<img width="1694" height="578" alt="image" src="https://github.com/user-attachments/assets/6544fb7b-c0fa-48e2-b7e6-34341bfb7804" />

# Python Dictionary items() Method
<img width="1360" height="538" alt="image" src="https://github.com/user-attachments/assets/4ba3c2ae-9974-4eeb-b05f-a4829e6295de" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.items()

print(x)

```
<img width="2374" height="548" alt="image" src="https://github.com/user-attachments/assets/71c85890-08e6-4d26-8cd7-65d8c3bb73a2" />
<img width="1992" height="1132" alt="image" src="https://github.com/user-attachments/assets/03ff0923-27ae-49f1-a88b-e2f147b2fac3" />

```python

car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.items()

car["year"] = 2018

print(x)
```
<img width="2308" height="748" alt="image" src="https://github.com/user-attachments/assets/c91da793-8e9f-45c1-bf63-42334aaba20e" />

# Python Dictionary keys() Method
<img width="1456" height="530" alt="image" src="https://github.com/user-attachments/assets/48c4c252-55f4-43a3-b2d8-3c80dcac26be" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.keys()

print(x)
```

<img width="2094" height="456" alt="image" src="https://github.com/user-attachments/assets/78d66a3e-83e8-4e1b-986b-73d3c1e4a396" />

<img width="1702" height="1128" alt="image" src="https://github.com/user-attachments/assets/02b4167c-4bd8-4594-ae18-756e83ad1c03" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.keys()

car["color"] = "white"

print(x)

```
<img width="2066" height="476" alt="image" src="https://github.com/user-attachments/assets/5d1703ab-3f23-463c-835e-edf21b1af2cc" />

# Python Dictionary pop() Method
<img width="1542" height="508" alt="image" src="https://github.com/user-attachments/assets/45ccdabe-4c02-4cd0-a0f2-e8185f8bf96f" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

car.pop("model")

print(car)

```
<img width="1834" height="464" alt="image" src="https://github.com/user-attachments/assets/9f934363-a9ac-49df-a61a-9d92b666834b" />
<img width="1920" height="1150" alt="image" src="https://github.com/user-attachments/assets/2b984836-56f5-4077-bc2d-8a04c68cc972" />
<img width="1150" height="358" alt="image" src="https://github.com/user-attachments/assets/c287d882-13fa-4ade-9443-e44ab11944aa" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.pop("model")

print(x)

```
<img width="1460" height="468" alt="image" src="https://github.com/user-attachments/assets/d6ad4203-cbe5-45bd-922c-52217865552e" />


