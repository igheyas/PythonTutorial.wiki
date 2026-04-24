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
