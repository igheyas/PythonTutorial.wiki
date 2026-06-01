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
