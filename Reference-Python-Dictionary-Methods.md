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

# Python Dictionary popitem() Method
<img width="1434" height="514" alt="image" src="https://github.com/user-attachments/assets/20a24379-8c3b-4608-8e96-0ce3e857238e" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

car.popitem()

print(car)

```
<img width="1872" height="458" alt="image" src="https://github.com/user-attachments/assets/4de5c805-80c8-4f85-97db-bd32498f8276" />
<img width="2058" height="834" alt="image" src="https://github.com/user-attachments/assets/0c7df79b-fdd6-48af-a806-188997f9dd81" />
<img width="1188" height="388" alt="image" src="https://github.com/user-attachments/assets/1155cda8-a575-4c85-baf0-1b8be619f71b" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.popitem()

print(x)
```
<img width="1580" height="534" alt="image" src="https://github.com/user-attachments/assets/76cc8b06-a486-467f-adc8-d7c256c10bcd" />

# Python Dictionary setdefault() Method
<img width="1534" height="546" alt="image" src="https://github.com/user-attachments/assets/67a83625-51da-4dd7-afe8-177c12f0fa5e" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.setdefault("model", "Bronco")

print(x)
```
<img width="1466" height="334" alt="image" src="https://github.com/user-attachments/assets/3e0ca198-fc75-436a-83e3-8d297f5ddb72" />
<img width="1686" height="1036" alt="image" src="https://github.com/user-attachments/assets/12f4fde2-8ab7-478a-8227-91e520e89021" />
<img width="1678" height="360" alt="image" src="https://github.com/user-attachments/assets/d3a88cad-dcdf-4ba3-b218-53bbe590625b" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.setdefault("color", "white")

print(x)
```
<img width="1468" height="446" alt="image" src="https://github.com/user-attachments/assets/4076db84-2425-48e2-bcf6-2f7d9ddc540c" />

# Python Dictionary update() Method

<img width="1470" height="532" alt="image" src="https://github.com/user-attachments/assets/e9c24659-79d0-4386-8e69-b5638c3f7902" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

car.update({"color": "White"})

print(car)

```
<img width="2330" height="630" alt="image" src="https://github.com/user-attachments/assets/9c8a6db4-87b2-4178-bb31-e82cf93a3eee" />
<img width="1976" height="840" alt="image" src="https://github.com/user-attachments/assets/51942aca-8a43-4e58-8a88-20e2988a4718" />

# Python Dictionary values() Method
<img width="1482" height="482" alt="image" src="https://github.com/user-attachments/assets/b972ca0c-0459-45f2-b0bc-a2fa9f1db028" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.values()

print(x)
```
<img width="1950" height="566" alt="image" src="https://github.com/user-attachments/assets/9fed9dc9-dbc0-4c02-b102-08a7e5092b2f" />
<img width="1802" height="1124" alt="image" src="https://github.com/user-attachments/assets/04b849b1-ff58-41de-a0d3-5df6e9bed0b9" />

```python
car = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}

x = car.values()

car["year"] = 2018

print(x)
```
<img width="1876" height="622" alt="image" src="https://github.com/user-attachments/assets/10d405ab-21fc-4bc2-a250-4dcc549b45f1" />

