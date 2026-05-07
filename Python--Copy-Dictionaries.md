Source: https://www.w3schools.com/python/python_dictionaries_copy.asp
<img width="2024" height="942" alt="image" src="https://github.com/user-attachments/assets/afa6caf7-15e8-48b7-8587-8bbccf14b539" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
mydict = thisdict.copy()
print(mydict)
```
<img width="1068" height="390" alt="image" src="https://github.com/user-attachments/assets/7aacbe68-6cef-444f-b422-d25a516a96d1" />
<img width="1216" height="364" alt="image" src="https://github.com/user-attachments/assets/0dba202e-8599-4ef0-966e-c357cf41c11d" />

```python
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
mydict = dict(thisdict)
print(mydict)
```
<img width="982" height="376" alt="image" src="https://github.com/user-attachments/assets/66747ac2-fb71-453d-a790-a70175250f78" />
