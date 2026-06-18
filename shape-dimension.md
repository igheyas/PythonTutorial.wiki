[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Case1: 0d array

```python
import numpy as np
a1=np.array(42)
a2=a1.shape
print(a2)
```
<img width="770" height="272" alt="image" src="https://github.com/user-attachments/assets/52667e3a-0ccb-46d5-a55a-351489e171d6" />

Case 2: iD array

```python
import numpy as np
a1=np.array([42, 55, 78])
a2=a1.shape
print(a2)
```
only one row in the array--no columns. Array contains 3 elements .
<img width="860" height="250" alt="image" src="https://github.com/user-attachments/assets/394c387e-9bd3-48eb-8e07-0e98d651dd42" />

# Case 3: a 2D array (matrix) containing both rows and columns
```python
import numpy as np
a1=np.array([[42, 55, 78],[44,77,89]])
a2=a1.shape
print(a2)
```
<img width="764" height="276" alt="image" src="https://github.com/user-attachments/assets/d53b3239-a7dc-4233-938b-0ae297a3ee48" />

Case 4: 3D array 

```python
import numpy as np
a1=np.array([[[1,2,4],[3,6,9]],[[10,11,12],[13,14,16]]])
a2=a1.shape
print(a2)
```
<img width="1236" height="278" alt="image" src="https://github.com/user-attachments/assets/f455cab5-037c-42b8-8158-3bddf412d715" />

Do here we have two blocks, 2 arrays in each block, 3 elements in each array
