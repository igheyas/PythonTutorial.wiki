source: https://www.w3schools.com/python/numpy/numpy_ufunc_create_function.asp

<img width="1928" height="910" alt="image" src="https://github.com/user-attachments/assets/8fb92362-93b2-4094-8c8b-a332e1d8057d" />

```python
import numpy as np

def myadd(x, y):
  return x+y

myadd = np.frompyfunc(myadd, 2, 1)

print(myadd([1, 2, 3, 4], [5, 6, 7, 8]))
```
<img width="614" height="316" alt="image" src="https://github.com/user-attachments/assets/c0d75712-24be-45fd-9626-13ebc54187d8" />
<img width="1702" height="736" alt="image" src="https://github.com/user-attachments/assets/8878e133-c457-4312-a128-51e669b72c4d" />
<img width="1674" height="668" alt="image" src="https://github.com/user-attachments/assets/97eec20c-ef8d-405e-809e-1d722f031616" />
<img width="1374" height="1022" alt="image" src="https://github.com/user-attachments/assets/5d251670-afc0-4530-a41f-f2fd43a9a004" />
<img width="1840" height="984" alt="image" src="https://github.com/user-attachments/assets/b4a889c7-2c0c-4287-8bc6-b302ed77f5ba" />
