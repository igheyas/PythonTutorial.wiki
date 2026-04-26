Source: https://www.w3schools.com/python/numpy/numpy_ufunc_simple_arithmetic.asp
<img width="1956" height="1118" alt="image" src="https://github.com/user-attachments/assets/cd7e8bb5-c52e-4adf-82cf-9269404fb32d" />

```python
import numpy as np

arr1 = np.array([10, 11, 12, 13, 14, 15])
arr2 = np.array([20, 21, 22, 23, 24, 25])

newarr = np.add(arr1, arr2)

print(newarr)

```

<img width="954" height="460" alt="image" src="https://github.com/user-attachments/assets/9b6db429-8aaf-4b31-8c8d-2086dc7ae9a0" />
<img width="1608" height="562" alt="image" src="https://github.com/user-attachments/assets/3af63766-8598-4b00-a417-3a531cdaadba" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([20, 21, 22, 23, 24, 25])

newarr = np.subtract(arr1, arr2)

print(newarr)
```
<img width="936" height="412" alt="image" src="https://github.com/user-attachments/assets/59cc601e-93a1-46bc-b60b-c0f66e8f139a" />

<img width="1260" height="208" alt="image" src="https://github.com/user-attachments/assets/27083e02-7774-4aeb-8255-2ca3f63e4d93" />
<img width="1780" height="444" alt="image" src="https://github.com/user-attachments/assets/8d27da06-124d-4b5f-959d-a8ef440d46e4" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([20, 21, 22, 23, 24, 25])

newarr = np.multiply(arr1, arr2)

print(newarr)
```
<img width="868" height="432" alt="image" src="https://github.com/user-attachments/assets/ec7da943-14a4-4197-9baa-0bc8e440a8db" />
<img width="1594" height="574" alt="image" src="https://github.com/user-attachments/assets/c27ac1c8-045f-4a6a-b8c1-f27924bd325b" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 5, 10, 8, 2, 33])

newarr = np.divide(arr1, arr2)

print(newarr)
```
<img width="1428" height="428" alt="image" src="https://github.com/user-attachments/assets/3ecc2842-ce99-414b-aeeb-34a88586d960" />
<img width="1818" height="588" alt="image" src="https://github.com/user-attachments/assets/3679a357-3371-4490-a3b9-10575d2d8ee0" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 5, 6, 8, 2, 33])

newarr = np.power(arr1, arr2)

print(newarr)
```
```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 5, 6, 8, 2, 33])
arr3=np.power(3,3)
newarr = np.power(arr1, arr2)

print(newarr)
print(arr3)
```
<img width="1352" height="538" alt="image" src="https://github.com/user-attachments/assets/a9f0e374-da24-4e0d-bca7-4c719cc45cbe" />

<img width="1970" height="612" alt="image" src="https://github.com/user-attachments/assets/437489fb-1c61-4443-87e9-1c03d4a56b5d" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 7, 9, 8, 2, 33])

newarr = np.mod(arr1, arr2)

print(newarr)
```
<img width="886" height="420" alt="image" src="https://github.com/user-attachments/assets/903b6cdd-6447-436e-9c5f-3e51f1125e0e" />
<img width="1754" height="472" alt="image" src="https://github.com/user-attachments/assets/d4a50a51-4291-4a61-9d01-bdbe86f7c1e9" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 7, 9, 8, 2, 33])

newarr = np.remainder(arr1, arr2)

print(newarr)
```
<img width="1068" height="422" alt="image" src="https://github.com/user-attachments/assets/d0609492-2d2d-4a54-9185-e88c10165af4" />
<img width="1880" height="408" alt="image" src="https://github.com/user-attachments/assets/15fae210-d626-4e4d-a232-d2bb9975243a" />

```python
import numpy as np

arr1 = np.array([10, 20, 30, 40, 50, 60])
arr2 = np.array([3, 7, 9, 8, 2, 33])

newarr = np.divmod(arr1, arr2)

print(newarr)
```
<img width="1304" height="446" alt="image" src="https://github.com/user-attachments/assets/7b0ed04e-0d6a-42c2-a0c2-3d8101ea9bf1" />
<img width="1822" height="346" alt="image" src="https://github.com/user-attachments/assets/f0933e1d-28cc-4718-907b-bb6fc9e0bf36" />
<img width="1846" height="432" alt="image" src="https://github.com/user-attachments/assets/a8a33018-a55e-4b2d-89c1-24a16a7cd832" />

```python
import numpy as np

arr = np.array([-1, -2, 1, 2, 3, -4])

newarr = np.absolute(arr)

print(newarr)
```
<img width="814" height="390" alt="image" src="https://github.com/user-attachments/assets/bf425340-dbe2-4f31-ab45-441c387caabf" />
