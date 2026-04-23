Rule1: hsplit creates required number of column arrays using the corresponding elements from each array. For example, the first column array consists of first elements from each array:

Rule 2: vsplit splits the list of arrays into blocks of arrays, each block consists of consecutive arrays in way so that required number of blocks are created.

Rule 3: dsplit is like height and only works in 3D Arrays or in higher order. dsplit creates specified number of  column arrays. each column array consists of corresponding elements from consecutive 

<img width="1524" height="842" alt="image" src="https://github.com/user-attachments/assets/d7494f89-f5e0-4567-952a-ada54dd4e4e0" />
<img width="1664" height="766" alt="image" src="https://github.com/user-attachments/assets/c40194a1-757b-4d85-9562-a0d68c0efb98" />
<img width="1454" height="276" alt="image" src="https://github.com/user-attachments/assets/ffa655c4-b62e-4465-baa0-65217e5e3fde" />
<img width="1800" height="788" alt="image" src="https://github.com/user-attachments/assets/0ef4a388-3a0f-431d-92aa-2a60cfd221c7" />
<img width="1586" height="1068" alt="image" src="https://github.com/user-attachments/assets/f0be256d-8468-4b16-9954-77e9930e0d73" />
<img width="1802" height="944" alt="image" src="https://github.com/user-attachments/assets/81206ef4-d3f1-4b4f-be71-b4b801f4842d" />
<img width="1716" height="992" alt="image" src="https://github.com/user-attachments/assets/2f61cee8-9221-4564-9374-96d2280e0fc6" />
<img width="1730" height="1064" alt="image" src="https://github.com/user-attachments/assets/45dfc7e1-b249-40ec-9048-ad45c45453c3" />
<img width="1558" height="906" alt="image" src="https://github.com/user-attachments/assets/13633bf1-26a3-4d02-a03e-062257ceea53" />


```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15], [16, 17, 18]])

newarr = np.hsplit(arr, 3)

print(newarr)

```
<img width="2074" height="902" alt="image" src="https://github.com/user-attachments/assets/a857290b-fd62-4921-9340-52588aafc92d" />

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15], [16, 17, 18]])

newarr = np.vsplit(arr, 3)

print(newarr)
```
<img width="1548" height="486" alt="image" src="https://github.com/user-attachments/assets/d4158800-0c4b-468e-84a1-10e85a3a7bd6" />

```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr, 3)

print(newarr)
```
<img width="1514" height="830" alt="image" src="https://github.com/user-attachments/assets/84e24e87-a007-41ac-9d94-6fc94d37fb64" />
