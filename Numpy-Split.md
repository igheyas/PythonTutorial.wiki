Rule1: hsplit creates required number of column arrays using the corresponding elements from each array. For example, the first column array consists of first elements from each array:
Rule 2: vsplit splits the list of arrays into blocks of arrays, each block consists of consecutive arrays in way so that required number of blocks are created.
Rule 3: dsplit is like height and only works in 3D Arrays or in higher order. dsplit creates specified number of  column arrays. each column array consists of corresponding elements from consecutive 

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
