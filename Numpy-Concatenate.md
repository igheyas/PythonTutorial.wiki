[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Rule1: In concatenation function when concatenation is done axis=0 wise, all blocks will be merged into one and the concatenated block will consists of all arrays from all blocks


Rule 2: In concatenate function when concatenation is done axis=1 wise, each block will become an array and it will consists of the corresponding array from all blocks. For example first concatenated array consists of first array from each block, the second concatenated array consists of the second array from each block and so on

<img width="1672" height="866" alt="image" src="https://github.com/user-attachments/assets/32b43417-722d-4ed5-8dcc-02e79a0c558e" />
<img width="1492" height="714" alt="image" src="https://github.com/user-attachments/assets/10a34eb0-abda-4bb4-adad-3591d5a2d251" />
<img width="1402" height="308" alt="image" src="https://github.com/user-attachments/assets/165f56c2-b833-45cd-9abc-59fdfde62463" />

```python
import numpy as np

arr1 = np.array([1, 2, 3])

arr2 = np.array([4, 5, 6])

arr = np.concatenate((arr1, arr2), axis=0)

print(arr)
```
<img width="1160" height="470" alt="image" src="https://github.com/user-attachments/assets/c0edb911-fa96-432d-9ece-76ab21b7e6ee" />

Here only axis 0 is possible in 1D arrays

```python
import numpy as np

arr1 = np.array([[1, 2, 3],[4,5,6]])

arr2 = np.array([[7, 15, 16],[20,28,21]])

arr = np.concatenate((arr1, arr2), axis=0)

print(arr)
```
<img width="1066" height="554" alt="image" src="https://github.com/user-attachments/assets/7125a2a5-2ad8-4ea0-b6ab-9eb254e52824" />

```python
import numpy as np

arr1 = np.array([[1, 2, 3],[4,5,6]])

arr2 = np.array([[7, 15, 16],[20,28,21]])

arr = np.concatenate((arr1, arr2), axis=1)

print(arr)
```
<img width="1066" height="476" alt="image" src="https://github.com/user-attachments/assets/0ef42efb-5112-4603-93e4-92062759247a" />

Here this is no axis=2