source: https://www.w3schools.com/python/numpy/numpy_ufunc.asp

<img width="1360" height="810" alt="image" src="https://github.com/user-attachments/assets/7b11ad94-058a-469c-af02-ceeaa8bf10b9" />
<img width="1156" height="632" alt="image" src="https://github.com/user-attachments/assets/cef961c2-b678-41db-89c9-747a70bfe203" />

```python
x = [1, 2, 3, 4]
y = [4, 5, 6, 7]
z = []

for i, j in zip(x, y):
  z.append(i + j)
print(z)

```

<img width="868" height="326" alt="image" src="https://github.com/user-attachments/assets/4262736a-019f-4062-a964-a74ae72b39cd" />
<img width="1156" height="272" alt="image" src="https://github.com/user-attachments/assets/3eb9ca1d-a60c-49bf-9206-cc36f24e22d1" />

```python
import numpy as np

x = [1, 2, 3, 4]
y = [4, 5, 6, 7]
z = np.add(x, y)

print(z)
```
<img width="514" height="296" alt="image" src="https://github.com/user-attachments/assets/c17bcf0f-3def-40c3-a63c-4add960a4ead" />
