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
