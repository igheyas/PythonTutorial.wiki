Rule1: hsplit creates required number of column arrays using the corresponding elements from each array. For example, the first column array consists of first elements from each array:
Rule 2: vsplit splits the list of arrays into blocks of arrays, each block consists of consecutive arrays in way so that required number of blocks are created.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15], [16, 17, 18]])

newarr = np.hsplit(arr, 3)

print(newarr)

```
<img width="2074" height="902" alt="image" src="https://github.com/user-attachments/assets/a857290b-fd62-4921-9340-52588aafc92d" />
