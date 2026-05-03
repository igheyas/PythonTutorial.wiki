source: https://www.w3schools.com/python/numpy/numpy_ufunc_differences.asp
<img width="998" height="768" alt="image" src="https://github.com/user-attachments/assets/b3e4ba68-c9af-4b52-8e44-a7c4e132ed6f" />

```python
import numpy as np

arr = np.array([10, 15, 25, 5])

newarr = np.diff(arr)

print(newarr)
```
<img width="948" height="400" alt="image" src="https://github.com/user-attachments/assets/39a03bab-f04e-4e0d-a003-7debe2d52d6b" />

<img width="1896" height="572" alt="image" src="https://github.com/user-attachments/assets/1a9ed4d6-82ee-4021-bfb0-ccda541f0c3a" />

```python
import numpy as np

arr = np.array([10, 15, 25, 5])

newarr = np.diff(arr, n=2)

print(newarr)
```

<img width="778" height="384" alt="image" src="https://github.com/user-attachments/assets/af973b7e-131d-40a0-8fa2-e8c4297a55b3" />
<img width="1120" height="166" alt="image" src="https://github.com/user-attachments/assets/bfbc758e-1df9-4461-aa83-6d63d9b6661c" />

# More example

```python
import numpy as np

arr = np.array([[5,16,19],[14,17,88]])
newarr = np.diff(arr)

print(newarr)

```
<img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/3398e445-3212-4457-aec1-c3be41cb6583" />

```python
import numpy as np

def my_cal(x,y,z):
  c=x*y*z
  return c

my_cal=np.frompyfunc(my_cal,3,1)
print(my_cal([1,2,3,4],[5,6,7,8],[9,10,11,12]))
```
<img width="1188" height="350" alt="image" src="https://github.com/user-attachments/assets/c682b554-0630-40b7-b991-2eb51b931652" />
