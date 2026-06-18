[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Source: https://www.w3schools.com/python/numpy/numpy_array_filter.asp

<img width="1944" height="974" alt="image" src="https://github.com/user-attachments/assets/3e14c12e-639d-44ee-b9fb-5fad233131d8" />


```python
import numpy as np

arr = np.array([41, 42, 43, 44])

x = [True, False, True, False]

newarr = arr[x]

print(newarr)
```

<img width="730" height="420" alt="image" src="https://github.com/user-attachments/assets/d94489d9-ee45-4b1d-99cc-c49bee75b7e5" />
<img width="1624" height="242" alt="image" src="https://github.com/user-attachments/assets/836a00a2-506a-44e1-870f-a796d562b905" />
<img width="1690" height="402" alt="image" src="https://github.com/user-attachments/assets/2cc878df-bc87-4ad4-8e89-d80514e9fdcd" />

```python
import numpy as np

arr = np.array([41, 42, 43, 44])

# Create an empty list
filter_arr = []

# go through each element in arr
for element in arr:
  # if the element is higher than 42, set the value to True, otherwise False:
  if element > 42:
    filter_arr.append(True)
  else:
    filter_arr.append(False)

newarr = arr[filter_arr]

print(filter_arr)
print(newarr)
```
<img width="1326" height="772" alt="image" src="https://github.com/user-attachments/assets/f60743d4-ed84-4e3a-bfc6-9e16c83d13a6" />
<img width="1568" height="798" alt="image" src="https://github.com/user-attachments/assets/5ab83454-d19c-473b-b894-9b0fc4441388" />
<img width="1614" height="940" alt="image" src="https://github.com/user-attachments/assets/9a925e02-1b80-4074-a507-0aa6a5ae2af1" />
<img width="1518" height="600" alt="image" src="https://github.com/user-attachments/assets/f5090e2a-1a18-48fc-b006-6eac751bd4f7" />
<img width="1566" height="1040" alt="image" src="https://github.com/user-attachments/assets/23ba629f-a969-48ea-83d9-f0bc74e86c9f" />
<img width="992" height="214" alt="image" src="https://github.com/user-attachments/assets/5acc8205-4705-4862-9dd5-c2d407137220" />

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6, 7])

# Create an empty list
filter_arr = []

# go through each element in arr
for element in arr:
  # if the element is completely divisble by 2, set the value to True, otherwise False
  if element % 2 == 0:
    filter_arr.append(True)
  else:
    filter_arr.append(False)

newarr = arr[filter_arr]

print(filter_arr)
print(newarr)
```
<img width="1832" height="784" alt="image" src="https://github.com/user-attachments/assets/c22d9c74-64e2-4a4d-9ae5-1a156560bfbf" />

<img width="1534" height="468" alt="image" src="https://github.com/user-attachments/assets/559e401d-58cd-43e3-befc-b9c322babb19" />


```python
import numpy as np

arr = np.array([41, 42, 43, 44])

filter_arr = arr > 42

newarr = arr[filter_arr]

print(filter_arr)
print(newarr)
```

<img width="766" height="488" alt="image" src="https://github.com/user-attachments/assets/adf7fae0-3c0e-4e07-83cb-e4dc2bbcb626" />

<img width="1056" height="190" alt="image" src="https://github.com/user-attachments/assets/1bf74007-4ec9-437c-8404-ed65ca562f58" />

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6, 7])

filter_arr = arr % 2 == 0

newarr = arr[filter_arr]

print(filter_arr)
print(newarr)
```
<img width="976" height="474" alt="image" src="https://github.com/user-attachments/assets/b5101b97-6510-4fa1-b613-3c9de2e62cce" />

# Removing items from 1D array

```python
import numpy as np
arr1=np.array([2,4,5])

mask=[True,False,True]
newarr=arr1[mask]
print(newarr)
```
<img width="760" height="710" alt="image" src="https://github.com/user-attachments/assets/83224e4c-69c9-4502-a1c1-f189f866d03f" />

# Removing an array in 2D array

```python
import numpy as np
arr1=np.array([[2,4,5],[6,8,9]])
mask=[False,True]
newarr=arr1[mask]
print(newarr)

```
<img width="1086" height="364" alt="image" src="https://github.com/user-attachments/assets/41101913-4b7c-491f-bc12-5967a764c9a7" />

# remove an entire block

```python
import numpy as np
arr1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
mask=[True,False]
newarr=arr1[mask]
print(newarr)
```
<img width="1092" height="344" alt="image" src="https://github.com/user-attachments/assets/afae9d8b-9610-488c-8b34-4cfc88ef017f" />
<img width="1728" height="910" alt="image" src="https://github.com/user-attachments/assets/fb82acb4-3108-46b8-931f-185ca55caf6c" />

<img width="1092" height="554" alt="image" src="https://github.com/user-attachments/assets/bd75166e-b3e7-49d1-aeda-93ddb00dec57" />
<img width="1244" height="544" alt="image" src="https://github.com/user-attachments/assets/19dfdefd-935c-495b-aedb-6a2b61086a91" />
<img width="1732" height="1000" alt="image" src="https://github.com/user-attachments/assets/12548ae2-7d2a-49b2-b078-17090836ffd4" />
<img width="982" height="558" alt="image" src="https://github.com/user-attachments/assets/ee6e74c2-deae-4bc5-a678-1065d90c8dcd" />
<img width="1458" height="592" alt="image" src="https://github.com/user-attachments/assets/6880b3fb-d0d6-4609-adcb-66da95b76469" />
<img width="1470" height="400" alt="image" src="https://github.com/user-attachments/assets/d238c93c-af12-4a8b-953a-99e74ab62930" />
<img width="1010" height="902" alt="image" src="https://github.com/user-attachments/assets/1226601d-c9a9-485a-afc4-eea45fb04bb2" />
<img width="1546" height="552" alt="image" src="https://github.com/user-attachments/assets/8763ac2a-095b-45f8-a0e0-9b60a8d7c4f4" />
<img width="1584" height="790" alt="image" src="https://github.com/user-attachments/assets/8e7cd2a5-d2fa-4a6a-a844-0945c65bf546" />
