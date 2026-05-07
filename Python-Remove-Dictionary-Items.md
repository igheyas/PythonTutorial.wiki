Source: https://www.w3schools.com/python/python_dictionaries_remove.asp
<img width="1430" height="764" alt="image" src="https://github.com/user-attachments/assets/e93e700d-843c-427a-87d3-896e19217439" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
thisdict.pop("model")
print(thisdict)
```
<img width="898" height="384" alt="image" src="https://github.com/user-attachments/assets/68be5144-cb99-4151-933b-5d800a8d5205" />
<img width="1744" height="220" alt="image" src="https://github.com/user-attachments/assets/954ab349-0f95-4e24-af69-2421b4e2f8c2" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
thisdict.popitem()
print(thisdict)
```

<img width="976" height="400" alt="image" src="https://github.com/user-attachments/assets/1417af54-4871-4af2-8312-07ff5efaabbf" />

<img width="1004" height="206" alt="image" src="https://github.com/user-attachments/assets/95479ee5-6cad-45d6-954c-5b30cb2a19e6" />


```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
del thisdict["model"]
print(thisdict)
```
<img width="798" height="378" alt="image" src="https://github.com/user-attachments/assets/ca2acec1-5007-4043-9ced-29aa721cb567" />
<img width="1060" height="232" alt="image" src="https://github.com/user-attachments/assets/26055f80-bcab-4d62-a802-572f22909328" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
del thisdict
print(thisdict) #this will cause an error because "thisdict" no longer exists.
```
<img width="1550" height="668" alt="image" src="https://github.com/user-attachments/assets/a9d1a765-d19e-42ce-a204-924bc0563492" />

<img width="882" height="186" alt="image" src="https://github.com/user-attachments/assets/4ae5246d-ff5b-4777-b82a-4cff15e9ed5e" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
thisdict.clear()
print(thisdict)
```
<img width="686" height="388" alt="image" src="https://github.com/user-attachments/assets/0c475dc6-3410-42c7-a2db-27141d39bad9" />
