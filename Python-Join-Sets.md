Source:https://www.w3schools.com/python/python_sets_join.asp

<img width="1530" height="940" alt="image" src="https://github.com/user-attachments/assets/a17057ea-410a-45f5-9c7c-794ff01a9c0e" />
<img width="1612" height="484" alt="image" src="https://github.com/user-attachments/assets/857dd675-9f46-4343-901b-c3d0b306adb1" />

```python
set1 = {"a", "b", "c"}
set2 = {1, 2, 3}

set3 = set1.union(set2)
print(set3)

```
<img width="658" height="294" alt="image" src="https://github.com/user-attachments/assets/ed44fe9d-8a93-4bdd-b619-972ef1fde1a9" />
<img width="1580" height="358" alt="image" src="https://github.com/user-attachments/assets/97f0c3e7-8c2f-41c6-b144-7c6924eaf0d2" />
<img width="728" height="274" alt="image" src="https://github.com/user-attachments/assets/757fe30a-f4a1-43f1-92f2-0b8cc650a347" />

# Join Multiple Sets
<img width="1458" height="550" alt="image" src="https://github.com/user-attachments/assets/ccb3802f-2211-4eae-a9de-2eee9f63c75f" />

```python
set1 = {"a", "b", "c"}
set2 = {1, 2, 3}
set3 = {"John", "Elena"}
set4 = {"apple", "bananas", "cherry"}

myset = set1.union(set2, set3, set4)
print(myset)
```
<img width="2278" height="454" alt="image" src="https://github.com/user-attachments/assets/efdb57bc-98f4-4101-8d38-259ec0d7a50e" />
<img width="1248" height="356" alt="image" src="https://github.com/user-attachments/assets/6252d5e7-12d8-4b79-98bc-d82e3797de68" />

```python
set1 = {"a", "b", "c"}
set2 = {1, 2, 3}
set3 = {"John", "Elena"}
set4 = {"apple", "bananas", "cherry"}

myset = set1 | set2 | set3 |set4
print(myset)
```
<img width="2346" height="434" alt="image" src="https://github.com/user-attachments/assets/923e0cbd-7d50-46c0-8675-1e2753cd7341" />

# Join a Set and a Tuple

<img width="1404" height="572" alt="image" src="https://github.com/user-attachments/assets/8a8a9b4b-11f2-4639-aa86-5963e16e62f2" />

```python
x = {"a", "b", "c"}
y = (1, 2, 3)

z = x.union(y)
print(z)
```
<img width="1894" height="406" alt="image" src="https://github.com/user-attachments/assets/1d60f05b-90bb-4938-b8ae-aac53fad8ae0" />
<img width="1980" height="264" alt="image" src="https://github.com/user-attachments/assets/06a19072-dcf3-40a0-b123-dad3ccc19453" />
<img width="1418" height="560" alt="image" src="https://github.com/user-attachments/assets/329dfdc3-e846-440e-9d39-285af6621c27" />

```python
set1 = {"a", "b" , "c"}
set2 = {1, 2, 3}

set1.update(set2)
print(set1)
```
<img width="1846" height="358" alt="image" src="https://github.com/user-attachments/assets/63fa40ca-eb9d-4767-8c41-f5d9ec130116" />
<img width="1186" height="298" alt="image" src="https://github.com/user-attachments/assets/bfeb1a54-1761-4fc1-a1ec-2807ef72a9ab" />

# Data Intersection
<img width="1798" height="542" alt="image" src="https://github.com/user-attachments/assets/c85e15a1-8301-4c57-9c99-1d8409c749d9" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1.intersection(set2)
print(set3)
```
<img width="948" height="266" alt="image" src="https://github.com/user-attachments/assets/99a51160-9296-485f-b00d-c0aa0add7a2b" />

<img width="1736" height="318" alt="image" src="https://github.com/user-attachments/assets/9de54b9d-8740-42e3-bf32-b0f720701620" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1 & set2
print(set3)
```
<img width="776" height="288" alt="image" src="https://github.com/user-attachments/assets/69ee8a82-8c98-4111-ab57-5356b373056d" />
<img width="1970" height="642" alt="image" src="https://github.com/user-attachments/assets/c4489394-5bba-411c-a3d5-2b36b2160557" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set1.intersection_update(set2)

print(set1)
```
<img width="846" height="302" alt="image" src="https://github.com/user-attachments/assets/3738aab8-391f-47ca-8aca-e4043cd6c7df" />
<img width="1916" height="330" alt="image" src="https://github.com/user-attachments/assets/0d654164-6183-40b3-9935-edbbea16e9a3" />

```python

set1 = {"apple", 1,  "banana", 0, "cherry"}
set2 = {False, "google", 1, "apple", 2, True}

set3 = set1.intersection(set2)

print(set3)
```
<img width="908" height="324" alt="image" src="https://github.com/user-attachments/assets/af9ce4a3-974c-49ca-963a-1edad9aab39a" />

<img width="1674" height="362" alt="image" src="https://github.com/user-attachments/assets/b42c19c6-63f8-4d96-b61b-947d7564e32f" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1.difference(set2)

print(set3)
```
<img width="1090" height="302" alt="image" src="https://github.com/user-attachments/assets/1639d292-dbcb-4a17-9189-76743c0d8cf3" />
<img width="1308" height="262" alt="image" src="https://github.com/user-attachments/assets/b75d8376-b504-480e-906b-38336e1ac978" />
```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1 - set2
print(set3)
```

<img width="806" height="284" alt="image" src="https://github.com/user-attachments/assets/b6ddeb99-adea-477e-8d7a-379188e507f6" />
<img width="1902" height="492" alt="image" src="https://github.com/user-attachments/assets/90d4b831-3f2a-4e06-9083-14ee06ebcd27" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set1.difference_update(set2)

print(set1)
```
<img width="1628" height="372" alt="image" src="https://github.com/user-attachments/assets/f5528511-07b7-45cb-a990-9e78189c82a8" />

# Symmetric Difference
<img width="1266" height="368" alt="image" src="https://github.com/user-attachments/assets/416e354c-6de2-4215-9a3b-e996e3aa3531" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1.symmetric_difference(set2)

print(set3)
```
<img width="846" height="286" alt="image" src="https://github.com/user-attachments/assets/2b030fac-721a-4218-8bea-0da8c2ff0002" />
<img width="1384" height="284" alt="image" src="https://github.com/user-attachments/assets/e940630d-2231-4709-8830-61fafa0eb8f9" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set3 = set1 ^ set2
print(set3)
```
<img width="690" height="240" alt="image" src="https://github.com/user-attachments/assets/6c148ff8-5efe-4f07-8f4c-3c30797c1f00" />
<img width="1772" height="456" alt="image" src="https://github.com/user-attachments/assets/9bf1e19c-cc85-4e6f-9c28-ed6739325612" />

```python
set1 = {"apple", "banana", "cherry"}
set2 = {"google", "microsoft", "apple"}

set1.symmetric_difference_update(set2)

print(set1)
```
<img width="986" height="282" alt="image" src="https://github.com/user-attachments/assets/619b4030-10ce-48f1-bae0-52aaf39dcb53" />

