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

