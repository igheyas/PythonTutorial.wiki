Source: https://www.w3schools.com/python/numpy/numpy_ufunc_summations.asp

<img width="1170" height="682" alt="image" src="https://github.com/user-attachments/assets/8e8a874a-29a7-45ab-a77f-606977cd16ae" />

```python
import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([1, 2, 3])

newarr = np.add(arr1, arr2)

print(newarr)
```
<img width="680" height="426" alt="image" src="https://github.com/user-attachments/assets/0c7eca7d-b6af-492d-910b-2bd477c078f2" />
<img width="722" height="318" alt="image" src="https://github.com/user-attachments/assets/7b56aa37-866f-4b0b-85a3-41a27c7e9e19" />

```python
import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([1, 2, 3])

newarr = np.sum([arr1, arr2])

print(newarr)
```
<img width="736" height="432" alt="image" src="https://github.com/user-attachments/assets/4472814e-d503-47db-9f62-94965d07230e" />
<img width="942" height="578" alt="image" src="https://github.com/user-attachments/assets/a18f48da-4a78-4876-89e5-d17777c55ddc" />

```python
import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([1, 2, 3])

newarr = np.sum([arr1, arr2], axis=1)

print(newarr)

```
<img width="800" height="404" alt="image" src="https://github.com/user-attachments/assets/6f835932-4025-4917-b833-5379bff1c34d" />
<img width="548" height="188" alt="image" src="https://github.com/user-attachments/assets/bb55261f-2201-456d-a94c-f96960eebb15" />
<img width="1666" height="988" alt="image" src="https://github.com/user-attachments/assets/1bb0958d-6be3-44f2-8235-495e1e61ecda" />
<img width="1092" height="902" alt="image" src="https://github.com/user-attachments/assets/6c22100c-cefe-4e9b-bccb-975559557187" />
<img width="1562" height="864" alt="image" src="https://github.com/user-attachments/assets/a67d709b-c99a-4088-85fd-665340382649" />
<img width="1470" height="462" alt="image" src="https://github.com/user-attachments/assets/65a35488-614d-4883-8922-29dbe3aa6e8d" />

```python
import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([1, 2, 3])

newarr = np.sum([arr1, arr2], axis=0)

print(newarr)

```
<img width="680" height="388" alt="image" src="https://github.com/user-attachments/assets/841d93a3-ab3c-434f-b658-92a190f4a8a8" />


<img width="1356" height="520" alt="image" src="https://github.com/user-attachments/assets/dfac097e-b091-40db-945f-ab5df24f520a" />

```python
import numpy as np

arr = np.array([1, 2, 3])

newarr = np.cumsum(arr)

print(newarr)
```

<img width="714" height="384" alt="image" src="https://github.com/user-attachments/assets/e38d3a5f-7270-43e8-95ae-73f4f39ceb97" />
<img width="510" height="202" alt="image" src="https://github.com/user-attachments/assets/3a24d1ba-38a3-40ac-ace0-a8cda6f7a37c" />
