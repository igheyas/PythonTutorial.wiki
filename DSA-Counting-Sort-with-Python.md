Source: https://www.w3schools.com/python/python_dsa_countingsort.asp
<img width="2024" height="886" alt="image" src="https://github.com/user-attachments/assets/ab60c687-ef55-4384-964e-9fcf9169eb99" />
<img width="1860" height="444" alt="image" src="https://github.com/user-attachments/assets/d09363c7-c574-4e4c-a8a3-76aa18116995" />
# Conditions for Counting Sort
<img width="2010" height="652" alt="image" src="https://github.com/user-attachments/assets/7b27aee5-aab8-4d5a-b530-796eeff95f2c" />
# Explanation of 3rd Point: Start
<img width="1714" height="570" alt="image" src="https://github.com/user-attachments/assets/6008172a-8f28-4b42-843f-16f8299ba4e1" />
<img width="1646" height="530" alt="image" src="https://github.com/user-attachments/assets/3905c273-2593-49f8-bb89-f924b613bc16" />
<img width="1750" height="702" alt="image" src="https://github.com/user-attachments/assets/b594808c-481b-47af-854a-2b08c36f6bef" />
<img width="1802" height="1064" alt="image" src="https://github.com/user-attachments/assets/6de58a83-7444-482a-9e71-1aa96d6ed2c9" />
<img width="1916" height="1124" alt="image" src="https://github.com/user-attachments/assets/1ab7aa9d-b3d8-4720-bc45-80882d5b06c9" />

# Explanation of 3rd Point: End

# Manual Run Through
<img width="1900" height="922" alt="image" src="https://github.com/user-attachments/assets/62a1d740-8374-4160-9477-4cbe10c9e585" />
<img width="2096" height="994" alt="image" src="https://github.com/user-attachments/assets/750fc509-8f3b-4853-a1f4-b06969d17e3f" />
<img width="2098" height="1002" alt="image" src="https://github.com/user-attachments/assets/b457df32-b71d-4cb6-95ce-8857d897df99" />
<img width="1166" height="432" alt="image" src="https://github.com/user-attachments/assets/2be09a2d-47e7-4822-8f9e-83e1b7227739" />

# Implement Counting Sort in Python
<img width="2034" height="878" alt="image" src="https://github.com/user-attachments/assets/16148c97-b88f-4a94-987f-4d9624b8b589" />

```python
def countingSort(arr):
  max_val = max(arr)
  count = [0] * (max_val + 1)

  while len(arr) > 0:
    num = arr.pop(0)
    count[num] += 1

  for i in range(len(count)):
    while count[i] > 0:
      arr.append(i)
      count[i] -= 1

  return arr

mylist = [4, 2, 2, 6, 3, 3, 1, 6, 5, 2, 3]
mysortedlist = countingSort(mylist)
print(mysortedlist)
```
<img width="1818" height="806" alt="image" src="https://github.com/user-attachments/assets/76eaa210-83da-4c23-b3c2-4ff4ce9bd5c6" />

# Explanation of the above code: start
<img width="1562" height="884" alt="image" src="https://github.com/user-attachments/assets/cd8e9624-071d-4b54-a023-12b944c917e2" />

<img width="1568" height="438" alt="image" src="https://github.com/user-attachments/assets/da351578-c83e-4ca2-8df2-68eed32d4ae8" />
<img width="1258" height="674" alt="image" src="https://github.com/user-attachments/assets/847b349a-00dd-46d6-ab12-0e128113099e" />
<img width="1630" height="840" alt="image" src="https://github.com/user-attachments/assets/036e0d7f-91e8-4a24-953f-5c4e4b10a7f2" />
<img width="1852" height="1134" alt="image" src="https://github.com/user-attachments/assets/e9790ba3-a0e2-4ef4-9fb8-4e3e8850597d" />
<img width="1354" height="682" alt="image" src="https://github.com/user-attachments/assets/54571b22-ffd6-4ccc-9834-675656d25d9b" />
<img width="1124" height="902" alt="image" src="https://github.com/user-attachments/assets/31f3cf94-7ac3-4878-a71e-c36fe5016341" />
<img width="1634" height="844" alt="image" src="https://github.com/user-attachments/assets/0a627318-fe40-404a-b487-39eeb7aa4f4e" />
<img width="1144" height="798" alt="image" src="https://github.com/user-attachments/assets/4fe3ed92-4bb6-463e-b5ac-9483e46b0968" />
<img width="1420" height="502" alt="image" src="https://github.com/user-attachments/assets/63f1a9a3-7677-490e-86fd-60bb927e50c1" />
<img width="1278" height="696" alt="image" src="https://github.com/user-attachments/assets/918fbed2-c71b-45f2-a2f3-0500d77ba3b2" />
<img width="1234" height="676" alt="image" src="https://github.com/user-attachments/assets/ba3ad9a7-2167-4129-b61f-ebb11209bd22" />

# Explanation of the above code: End
<img width="2062" height="644" alt="image" src="https://github.com/user-attachments/assets/4e1b8305-1e91-41c9-96bc-a0ef8ef53317" />
<img width="2058" height="1090" alt="image" src="https://github.com/user-attachments/assets/c7d1d363-8a4e-4cf0-a4b3-94ffe8eb4bf3" />

# Counting Sort Time Complexity
