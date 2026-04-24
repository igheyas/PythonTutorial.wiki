# Stacking vs concatenate in axis=0

```python
import numpy as np

arr1 = np.array([[3, 2, 4], [5, 0, 1]])
arr2 = np.array([[4, 5, 1], [3, 2, 6]])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="944" height="432" alt="image" src="https://github.com/user-attachments/assets/893d5120-3a6a-4fa6-822f-76c2554808a5" />

```python
import numpy as np

arr1 = np.array([[3, 2, 4], [5, 0, 1]])
arr2 = np.array([[4, 5, 1], [3, 2, 6]])
arr3=np.concatenate((arr1,arr2),axis=0)
print(arr3)
```
<img width="1006" height="408" alt="image" src="https://github.com/user-attachments/assets/9f612a26-94f2-4f92-8996-7270571f4fdf" />

# In case 1D Array

```python
import numpy as np

arr1=np.array([1,2,3])
arr2=np.array([4,5,6])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="832" height="348" alt="image" src="https://github.com/user-attachments/assets/8e14927b-cb9e-4d70-818c-b573988d06f0" />
<img width="794" height="326" alt="image" src="https://github.com/user-attachments/assets/3309bcf4-8d4a-48c9-9cb4-2ee2da4cee55" />

# 3D Array axis=0

```python
import numpy as np

arr1=np.array([[[2,5,7],[11,14,17]],[[22,25,26],[19,20,13]]])

arr2=np.array([[[32,35,37],[41,44,47]],[[52,55,56],[69,60,63]]])
arr3=np.concatenate((arr1,arr2),axis=0)
print(arr3)
```
<img width="1642" height="666" alt="image" src="https://github.com/user-attachments/assets/f1d1faad-82ef-41a5-a4b0-ec2fde3a1ef6" />

```python
import numpy as np
arr1=np.array([[[2,5,7],[11,14,17]],[[22,25,26],[19,20,13]]])

arr2=np.array([[[32,35,37],[41,44,47]],[[52,55,56],[69,60,63]]])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="1410" height="696" alt="image" src="https://github.com/user-attachments/assets/e50235a3-d38d-4b43-9fd8-8c0188f21102" />

<img width="1958" height="720" alt="image" src="https://github.com/user-attachments/assets/8db889a3-04e6-42c3-9908-20967d292b74" />

<img width="1108" height="486" alt="image" src="https://github.com/user-attachments/assets/9b321ce7-a25e-415a-a688-0549443e1fad" />
<img width="1264" height="484" alt="image" src="https://github.com/user-attachments/assets/f93be39d-66c5-4503-9998-91f10fd35131" />
<img width="1630" height="654" alt="image" src="https://github.com/user-attachments/assets/5867923a-a64a-4383-94eb-8c896cd9cd8f" />
<img width="1676" height="352" alt="image" src="https://github.com/user-attachments/assets/6c9e1909-4e23-4960-8981-db1c63a2afa2" />
<img width="1624" height="954" alt="image" src="https://github.com/user-attachments/assets/bdfc2edd-ce8b-4877-891f-1bc80eeca08d" />
<img width="1478" height="542" alt="image" src="https://github.com/user-attachments/assets/365bb122-253d-4c2d-9347-a15f2b136ebb" />
<img width="1448" height="424" alt="image" src="https://github.com/user-attachments/assets/310f5743-cc76-49f9-8333-d131e947ef3c" />
