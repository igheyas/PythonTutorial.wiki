Source: https://www.w3schools.com/python/python_dsa_linearsearch.asp
<img width="1518" height="1242" alt="image" src="https://github.com/user-attachments/assets/233cc0e4-edab-4365-95f6-11de1c5809c7" />
<img width="1832" height="630" alt="image" src="https://github.com/user-attachments/assets/2ffdd714-bfe7-4410-b3ec-6406a32f5017" />

# Implement Linear Search in Python
<img width="1572" height="438" alt="image" src="https://github.com/user-attachments/assets/3dee7322-5a02-4bda-ae91-8e69dd979d72" />

```python
mylist = [3, 7, 2, 9, 5, 1, 8, 4, 6]

if 4 in mylist:
  print("Found!")
else:
  print("Not found!")

```
<img width="1530" height="334" alt="image" src="https://github.com/user-attachments/assets/04c85ef1-76d5-4d15-b711-6772fc858572" />
<img width="1534" height="324" alt="image" src="https://github.com/user-attachments/assets/7485d927-fdf2-44c4-bcee-f05a46a3cce2" />

```python
def linearSearch(arr, targetVal):
  for i in range(len(arr)):
    if arr[i] == targetVal:
      return i
  return -1

mylist = [3, 7, 2, 9, 5, 1, 8, 4, 6]
x = 4

result = linearSearch(mylist, x)

if result != -1:
  print("Found at index", result)
else:
  print("Not found")
```
<img width="1660" height="662" alt="image" src="https://github.com/user-attachments/assets/b5549878-7453-41c5-8782-a38860a85197" />

# Explanation of the Code: Start
<img width="2028" height="1054" alt="image" src="https://github.com/user-attachments/assets/272add54-56ea-4c90-9847-dedd575e56b7" />
<img width="1628" height="522" alt="image" src="https://github.com/user-attachments/assets/02d07539-a70c-40fc-ac8a-947251a713f8" />
<img width="1592" height="1102" alt="image" src="https://github.com/user-attachments/assets/9a883c0a-c3c8-49e9-82a3-fe9d913b57d1" />
<img width="1302" height="1120" alt="image" src="https://github.com/user-attachments/assets/21d80c1e-036c-4255-89df-6257ebe19a7d" />
<img width="1732" height="1082" alt="image" src="https://github.com/user-attachments/assets/c7f1930e-2f50-4603-a31f-a26ddd80401f" />
<img width="1402" height="1014" alt="image" src="https://github.com/user-attachments/assets/a4c31a9e-0f40-417b-843b-f685933e8cd9" />
<img width="944" height="696" alt="image" src="https://github.com/user-attachments/assets/82f16c19-61d7-48aa-9cfe-acffa397fb76" />
<img width="1392" height="826" alt="image" src="https://github.com/user-attachments/assets/8823efa4-9538-4417-b5b5-0b0db6457336" />
<img width="1828" height="886" alt="image" src="https://github.com/user-attachments/assets/66f245e1-477b-4d89-8c74-bb844788508c" />

# Explanation of the Code: End
<img width="1828" height="416" alt="image" src="https://github.com/user-attachments/assets/52f681bb-732a-439e-8765-7030944e5d51" />
<img width="2064" height="968" alt="image" src="https://github.com/user-attachments/assets/5743e61c-93ec-453b-89d2-de6d13e96c5f" />
