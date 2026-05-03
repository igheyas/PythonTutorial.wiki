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

<img width="1104" height="448" alt="image" src="https://github.com/user-attachments/assets/cf8d4bf6-470c-4bfb-9f1c-f45e44f9af3a" />

```python
import numpy as np

print(type(np.add))
```

<img width="1620" height="326" alt="image" src="https://github.com/user-attachments/assets/5e0b48a9-9126-4c70-aa2a-3dce07e6627f" />

```python
import numpy as np

def myadd(x, y):
  return x+y

myadd = np.frompyfunc(myadd, 2, 1)

print(myadd([1, 2, 3, 4], [5, 6, 7, 8]))
print(type(myadd))
```
<img width="686" height="374" alt="image" src="https://github.com/user-attachments/assets/1e50cef5-56c3-405d-a3fd-15f586f24c5f" />
<img width="1420" height="266" alt="image" src="https://github.com/user-attachments/assets/97a81a1f-db9b-488f-9899-9d0d16ad12c5" />

```python
import numpy as np

print(type(np.concatenate))
```
<img width="912" height="264" alt="image" src="https://github.com/user-attachments/assets/56e9f5ca-8b19-4386-bb23-a8265ab136c1" />
<img width="1176" height="274" alt="image" src="https://github.com/user-attachments/assets/be8a90e1-2535-4fdc-926d-37b3d380de08" />

```python
import numpy as np

print(type(np.blahblah))
```
<img width="1552" height="876" alt="image" src="https://github.com/user-attachments/assets/e4b191c2-7742-460e-81cf-d7a990d0ec40" />
<img width="1636" height="264" alt="image" src="https://github.com/user-attachments/assets/15b34efe-aa6a-4c4d-bf27-096ba8e70ca8" />

```python
import numpy as np

if type(np.add) == np.ufunc:
  print('add is ufunc')
else:
  print('add is not ufunc')
```
<img width="804" height="384" alt="image" src="https://github.com/user-attachments/assets/928e3717-a6f3-451b-9ebb-7af62de1f721" />

# More Examples
```python
import numpy as np

def my_cal(x,y,z):
  c=x*y*z
  return c

my_cal=np.frompyfunc(my_cal,3,1)
print(my_cal([1,2,3,4],[5,6,7,8],[9,10,11,12]))
```
<img width="1188" height="350" alt="image" src="https://github.com/user-attachments/assets/c682b554-0630-40b7-b991-2eb51b931652" />

