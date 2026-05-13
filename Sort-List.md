Source: https://www.w3schools.com/python/python_lists_sort.asp
<img width="1492" height="700" alt="image" src="https://github.com/user-attachments/assets/75a2f026-fb3c-41e4-bb29-844712eaa555" />

```python
thislist = ["orange", "mango", "kiwi", "pineapple", "banana"]
thislist.sort()
print(thislist)
```
<img width="1016" height="232" alt="image" src="https://github.com/user-attachments/assets/2b4f950e-1a01-4ed6-8e5f-747ba8e4f615" />
<img width="652" height="210" alt="image" src="https://github.com/user-attachments/assets/415b58e2-a61d-4b1f-b621-16a57d1493e1" />

```python
thislist = [100, 50, 65, 82, 23]
thislist.sort()
print(thislist)
```
<img width="698" height="206" alt="image" src="https://github.com/user-attachments/assets/0006c148-d0b0-4686-b283-256e2f940423" />
<img width="1334" height="436" alt="image" src="https://github.com/user-attachments/assets/a56248a2-6ced-4f6c-8e8e-b4809f98f805" />

```python
thislist = ["orange", "mango", "kiwi", "pineapple", "banana"]
thislist.sort(reverse = True)
print(thislist)
```
<img width="1036" height="228" alt="image" src="https://github.com/user-attachments/assets/4138fdd1-1577-40d0-abd7-228d60e46fcd" />
<img width="610" height="218" alt="image" src="https://github.com/user-attachments/assets/8030fd8d-7889-43db-a6d2-829e045a3be2" />

```python
thislist = [100, 50, 65, 82, 23]
thislist.sort(reverse = True)
print(thislist)
```
<img width="654" height="210" alt="image" src="https://github.com/user-attachments/assets/ef5df166-9f8c-4dc6-9f3b-7c577afaf1b2" />

# Customise Sort Function
<img width="1452" height="528" alt="image" src="https://github.com/user-attachments/assets/079e5156-bd0e-4231-84c2-9263e77c7cee" />

```python
def myfunc(n):
  return abs(n - 50)

thislist = [100, 50, 65, 82, 23]
thislist.sort(key = myfunc)
print(thislist)
```
<img width="786" height="314" alt="image" src="https://github.com/user-attachments/assets/9d8448c4-db01-43e4-82db-845407c9beda" />
<img width="1698" height="442" alt="image" src="https://github.com/user-attachments/assets/5120e270-6c58-4aae-bde7-cb092b6661bf" />

```python
thislist = ["banana", "Orange", "Kiwi", "cherry"]
thislist.sort()
print(thislist)
```
<img width="968" height="216" alt="image" src="https://github.com/user-attachments/assets/d58aa700-5948-4d78-a37b-7299405dea04" />
<img width="1158" height="386" alt="image" src="https://github.com/user-attachments/assets/cf8cd86e-405d-49a9-b3e4-aba4b8ea6738" />

```python
thislist = ["banana", "Orange", "Kiwi", "cherry"]
thislist.sort(key = str.lower)
print(thislist)
```
<img width="952" height="202" alt="image" src="https://github.com/user-attachments/assets/7ff164f7-89f9-4959-86a2-09240aacb4ac" />

<img width="1172" height="486" alt="image" src="https://github.com/user-attachments/assets/8ce0914c-ae6f-4094-8dca-e7515a3c7441" />

```python
thislist = ["banana", "Orange", "Kiwi", "cherry"]
thislist.reverse()
print(thislist)
```
<img width="842" height="196" alt="image" src="https://github.com/user-attachments/assets/911ef6fb-12ab-4fce-87c1-6ae1f9ee32d7" />
