Source:https://www.w3schools.com/python/python_tuples_update.asp
<img width="1828" height="942" alt="image" src="https://github.com/user-attachments/assets/c39b34ee-5446-4b86-af66-3dad0ebac69a" />

```python
x = ("apple", "banana", "cherry")
y = list(x)
y[1] = "kiwi"
x = tuple(y)

print(x)
```
<img width="1952" height="472" alt="image" src="https://github.com/user-attachments/assets/2733c3ac-4a0f-487d-939c-be510649440d" />
<img width="1992" height="490" alt="image" src="https://github.com/user-attachments/assets/15f6d605-dc75-473f-b23b-601adb71674e" />

```python
thistuple = ("apple", "banana", "cherry")
y = list(thistuple)
y.append("orange")
thistuple = tuple(y)
```
<img width="1906" height="480" alt="image" src="https://github.com/user-attachments/assets/97e97ae4-0a16-4107-a3f3-a1303a915735" />
<img width="1964" height="334" alt="image" src="https://github.com/user-attachments/assets/90396bab-3ec2-4baa-9712-fed18d998d86" />

```python
thistuple = ("apple", "banana", "cherry")
y = ("orange",)
thistuple += y

print(thistuple)
```
<img width="2024" height="344" alt="image" src="https://github.com/user-attachments/assets/56d823e0-ec30-4aa1-b4cf-f6d3e2c7db5e" />
<img width="1938" height="264" alt="image" src="https://github.com/user-attachments/assets/96fb8878-fdd6-4e2a-928c-0ecf90b44e83" />

# Remove Tuple
<img width="2030" height="670" alt="image" src="https://github.com/user-attachments/assets/dd3e9eea-fa05-4d71-bb88-64ef3a803afe" />

```python
thistuple = ("apple", "banana", "cherry")
y = list(thistuple)
y.remove("apple")
thistuple = tuple(y)
```
<img width="1712" height="416" alt="image" src="https://github.com/user-attachments/assets/860a54a5-7484-41e8-b875-3e9f65c776a0" />
<img width="830" height="320" alt="image" src="https://github.com/user-attachments/assets/7573182b-71f4-4847-a73c-2f69ff40b8f8" />

```python
thistuple = ("apple", "banana", "cherry")
del thistuple
print(thistuple) #this will raise an error because the tuple no longer exists
```
<img width="2322" height="422" alt="image" src="https://github.com/user-attachments/assets/88e560e7-330e-45d2-a0cd-0cf5e8bdb18f" />
