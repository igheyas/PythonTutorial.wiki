Source: https://www.w3schools.com/python/python_dsa_selectionsort.asp
<img width="1900" height="1014" alt="image" src="https://github.com/user-attachments/assets/68fa1df4-3a64-4014-b3e3-541d802354b2" />
<img width="1246" height="370" alt="image" src="https://github.com/user-attachments/assets/8523dbf8-51fe-48c0-aae9-9d5087ab8740" />
<img width="2028" height="1088" alt="image" src="https://github.com/user-attachments/assets/cdc074e0-151c-4c54-8eb6-e1e4c3b441af" />
<img width="1412" height="650" alt="image" src="https://github.com/user-attachments/assets/612e9aca-708c-431c-a5fa-5275760468be" />
<img width="1012" height="718" alt="image" src="https://github.com/user-attachments/assets/fefb6e1f-c581-4014-abd3-2ed51757f029" />

# Implement Selection Sort in Python
<img width="2036" height="712" alt="image" src="https://github.com/user-attachments/assets/59df1763-52a4-40f9-bb7a-abf1548370c6" />

```python
mylist = [64, 34, 25, 5, 22, 11, 90, 12]

n = len(mylist)
for i in range(n-1):
  min_index = i
  for j in range(i+1, n):
     if mylist[j] < mylist[min_index]:
       min_index = j
  min_value = mylist.pop(min_index)
  mylist.insert(i, min_value)

print(mylist)

```
<img width="1832" height="614" alt="image" src="https://github.com/user-attachments/assets/ea5af12d-7ecb-4e7b-9006-4a7355d2ffbb" />

# Selection Sort Shifting Problem
<img width="2016" height="780" alt="image" src="https://github.com/user-attachments/assets/841282c0-60b1-45b8-9e59-30445ef8c802" />
<img width="2016" height="490" alt="image" src="https://github.com/user-attachments/assets/bb60e291-7f16-4efa-ad3b-70b4c33af00e" />

# Solution: Swap Values!
<img width="2012" height="1074" alt="image" src="https://github.com/user-attachments/assets/1f7ecf5b-2935-48d9-8c60-1c0d7713fa57" />

<img width="1238" height="334" alt="image" src="https://github.com/user-attachments/assets/33acad71-efc1-48fb-b1f4-74642819c55d" />

```python
mylist = [64, 34, 25, 12, 22, 11, 90, 5]

n = len(mylist)
for i in range(n):
  min_index = i
  for j in range(i+1, n):
     if mylist[j] < mylist[min_index]:
       min_index = j
  mylist[i], mylist[min_index] = mylist[min_index], mylist[i]

print(mylist)
```
<img width="1732" height="560" alt="image" src="https://github.com/user-attachments/assets/1017db01-e092-4e93-b099-03f2752a3fee" />

# Explanation: Improved Selection Sort Code: Start
<img width="1690" height="358" alt="image" src="https://github.com/user-attachments/assets/31c862e5-5648-46a6-b96f-f58baaba664a" />
<img width="1062" height="634" alt="image" src="https://github.com/user-attachments/assets/1627ea2e-d9cf-425b-b86f-7eea229baa02" />
<img width="1174" height="562" alt="image" src="https://github.com/user-attachments/assets/3aee9fb1-3c02-43b6-860c-4b7e7ab3a3f0" />
<img width="1708" height="1038" alt="image" src="https://github.com/user-attachments/assets/4ddc6a0c-42f0-429b-83d6-caab0f3579a9" />
<img width="1374" height="948" alt="image" src="https://github.com/user-attachments/assets/dfa414e7-a812-4a5f-83c4-838f3913ca1e" />
<img width="988" height="1036" alt="image" src="https://github.com/user-attachments/assets/4e0de460-74ec-4310-a9a6-a2ba58b356ed" />
<img width="1358" height="586" alt="image" src="https://github.com/user-attachments/assets/0d0233ef-bebf-4561-8698-ca004bf20d61" />
<img width="1320" height="886" alt="image" src="https://github.com/user-attachments/assets/5b34410c-76b5-443a-887e-943020450efb" />
<img width="878" height="988" alt="image" src="https://github.com/user-attachments/assets/25feabbc-ae69-4a90-a827-4e168a96e3d1" />
<img width="1032" height="878" alt="image" src="https://github.com/user-attachments/assets/02488776-fee2-42e2-aea6-47da3a322655" />
<img width="1050" height="982" alt="image" src="https://github.com/user-attachments/assets/4a8d45ec-516b-447e-84b7-5c876ce1cd57" />
<img width="1306" height="854" alt="image" src="https://github.com/user-attachments/assets/95525add-ea80-4811-849b-a1f71df87564" />
<img width="1442" height="994" alt="image" src="https://github.com/user-attachments/assets/7c5e9757-eab4-4da7-9a34-a57c3cf9c0db" />
<img width="1582" height="986" alt="image" src="https://github.com/user-attachments/assets/e447cd5c-8c65-47d2-aec7-ab02634e77b6" />
<img width="1384" height="912" alt="image" src="https://github.com/user-attachments/assets/e8b7bfac-2f9b-4c94-9a07-a9335c852c9e" />
<img width="1262" height="828" alt="image" src="https://github.com/user-attachments/assets/af319996-ba2c-4408-b418-b76a071b773a" />
<img width="1598" height="1216" alt="image" src="https://github.com/user-attachments/assets/ee6ca942-a022-4b93-830a-ee81118dc938" />
<img width="990" height="982" alt="image" src="https://github.com/user-attachments/assets/709bcced-be05-4cf7-83e6-deeb624e6e46" />
<img width="1544" height="1010" alt="image" src="https://github.com/user-attachments/assets/d948e9d6-676b-4f1b-b97c-37afd9021427" />
<img width="1390" height="1012" alt="image" src="https://github.com/user-attachments/assets/625bb705-fff7-4a77-a738-ec9c754f4656" />
<img width="1612" height="1078" alt="image" src="https://github.com/user-attachments/assets/30a8d452-13b5-4be6-bfa8-1d09f7a29708" />
<img width="1858" height="1092" alt="image" src="https://github.com/user-attachments/assets/7519e1a9-2220-428c-b5ea-95d5ff15810c" />

# Explanation: Improved Selection Sort Code: End

# Selection Sort Time Complexity
<img width="1850" height="1192" alt="image" src="https://github.com/user-attachments/assets/faf8a118-e8ee-414f-991a-bad85143e617" />
