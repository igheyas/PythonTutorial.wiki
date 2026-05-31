https://www.w3schools.com/python/python_dsa_binarysearch.asp
<img width="2050" height="1178" alt="image" src="https://github.com/user-attachments/assets/b012f345-179a-4fd6-8ee5-5eeabd8832cd" />
<img width="2024" height="470" alt="image" src="https://github.com/user-attachments/assets/a5b43e8d-ba0f-41fe-9c9d-0492e74fd7c9" />
<img width="1998" height="938" alt="image" src="https://github.com/user-attachments/assets/0478cf4a-118b-4823-88c2-7eef0cc9334c" />
<img width="1928" height="906" alt="image" src="https://github.com/user-attachments/assets/9232c920-974d-4ebd-8116-5f63dce439ff" />
<img width="2028" height="832" alt="image" src="https://github.com/user-attachments/assets/ac5d1d61-0811-4f9d-b911-9992038f7188" />

```python
def binarySearch(arr, targetVal):
  left = 0
  right = len(arr) - 1

  while left <= right:
    mid = (left + right) // 2

    if arr[mid] == targetVal:
      return mid

    if arr[mid] < targetVal:
      left = mid + 1
    else:
      right = mid - 1

  return -1

mylist = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
x = 11

result = binarySearch(mylist, x)

if result != -1:
  print("Found at index", result)
else:
  print("Not found")

```
<img width="1784" height="958" alt="image" src="https://github.com/user-attachments/assets/f9eaff39-79d5-42d3-bf3d-f89461e70231" />

# Explanation of Binary Search Code--Start
<img width="1892" height="1268" alt="image" src="https://github.com/user-attachments/assets/c516bed7-4199-4f43-bdb0-046657fbc6b7" />
<img width="1666" height="770" alt="image" src="https://github.com/user-attachments/assets/7b556062-5ab3-40e3-b91d-f3250b792d28" />
<img width="1670" height="742" alt="image" src="https://github.com/user-attachments/assets/9976b99c-de92-4d1b-819e-2dbb0cd481bc" />
<img width="1708" height="788" alt="image" src="https://github.com/user-attachments/assets/ad3cb569-37fb-4a4c-b254-6d02f6366ed4" />
<img width="1682" height="658" alt="image" src="https://github.com/user-attachments/assets/b00ea609-9cf1-44ae-a3a9-dc506babe934" />
<img width="1752" height="830" alt="image" src="https://github.com/user-attachments/assets/9c16abdb-b8ed-4074-826e-dd253d7b1ac6" />
<img width="1634" height="930" alt="image" src="https://github.com/user-attachments/assets/1c0b8a1b-3f78-4b1e-8bad-942375a578e4" />
<img width="1714" height="868" alt="image" src="https://github.com/user-attachments/assets/7c4fd62e-5af5-4c3a-9388-0458f3107177" />
<img width="1558" height="298" alt="image" src="https://github.com/user-attachments/assets/2ca9971a-d94e-4ff3-8694-f12f646e422e" />

# Explanation of Binary Search Code--End

# Binary Search Time Complexity
<img width="2062" height="810" alt="image" src="https://github.com/user-attachments/assets/6d729b4b-86f2-44d9-8a11-445db28ecfb7" />
<img width="1248" height="798" alt="image" src="https://github.com/user-attachments/assets/dcb11c1b-a1e7-4d01-9849-a4aa478a0f70" />
