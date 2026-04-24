# Stacking vs concatenate in axis=0

```python
import numpy as np

arr1 = np.array([[3, 2, 4], [5, 0, 1]])
arr2 = np.array([[4, 5, 1], [3, 2, 6]])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="944" height="432" alt="image" src="https://github.com/user-attachments/assets/893d5120-3a6a-4fa6-822f-76c2554808a5" />

```python
import numpy as np

arr1 = np.array([[3, 2, 4], [5, 0, 1]])
arr2 = np.array([[4, 5, 1], [3, 2, 6]])
arr3=np.concatenate((arr1,arr2),axis=0)
print(arr3)
```
<img width="1006" height="408" alt="image" src="https://github.com/user-attachments/assets/9f612a26-94f2-4f92-8996-7270571f4fdf" />

# In case 1D Array

```python
import numpy as np

arr1=np.array([1,2,3])
arr2=np.array([4,5,6])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="832" height="348" alt="image" src="https://github.com/user-attachments/assets/8e14927b-cb9e-4d70-818c-b573988d06f0" />
<img width="794" height="326" alt="image" src="https://github.com/user-attachments/assets/3309bcf4-8d4a-48c9-9cb4-2ee2da4cee55" />

# 3D Array axis=0

```python
import numpy as np

arr1=np.array([[[2,5,7],[11,14,17]],[[22,25,26],[19,20,13]]])

arr2=np.array([[[32,35,37],[41,44,47]],[[52,55,56],[69,60,63]]])
arr3=np.concatenate((arr1,arr2),axis=0)
print(arr3)
```
<img width="1642" height="666" alt="image" src="https://github.com/user-attachments/assets/f1d1faad-82ef-41a5-a4b0-ec2fde3a1ef6" />

```python
import numpy as np
arr1=np.array([[[2,5,7],[11,14,17]],[[22,25,26],[19,20,13]]])

arr2=np.array([[[32,35,37],[41,44,47]],[[52,55,56],[69,60,63]]])
arr3=np.stack((arr1,arr2),axis=0)
print(arr3)
```
<img width="1410" height="696" alt="image" src="https://github.com/user-attachments/assets/e50235a3-d38d-4b43-9fd8-8c0188f21102" />

<img width="1958" height="720" alt="image" src="https://github.com/user-attachments/assets/8db889a3-04e6-42c3-9908-20967d292b74" />

<img width="1108" height="486" alt="image" src="https://github.com/user-attachments/assets/9b321ce7-a25e-415a-a688-0549443e1fad" />
<img width="1264" height="484" alt="image" src="https://github.com/user-attachments/assets/f93be39d-66c5-4503-9998-91f10fd35131" />
<img width="1630" height="654" alt="image" src="https://github.com/user-attachments/assets/5867923a-a64a-4383-94eb-8c896cd9cd8f" />
<img width="1676" height="352" alt="image" src="https://github.com/user-attachments/assets/6c9e1909-4e23-4960-8981-db1c63a2afa2" />
<img width="1624" height="954" alt="image" src="https://github.com/user-attachments/assets/bdfc2edd-ce8b-4877-891f-1bc80eeca08d" />
<img width="1478" height="542" alt="image" src="https://github.com/user-attachments/assets/365bb122-253d-4c2d-9347-a15f2b136ebb" />
<img width="1448" height="424" alt="image" src="https://github.com/user-attachments/assets/310f5743-cc76-49f9-8333-d131e947ef3c" />


# Axis=1

1D array has only one axis: axis=0
so axis=1 will not work

```python
import numpy as np
arr1=np.array([1,2,3])
arr2=np.array([4,5,7])
arr3=np.concatenate((arr1,arr2),axis=1)
print(arr3)
```
<img width="1318" height="594" alt="image" src="https://github.com/user-attachments/assets/c101948d-89e3-46d3-9873-6156d125985d" />

However, stacking is different. Since in stacking of arrays, increases a dimension, we can have axis=1, here corresponding elements of all 1D arrays creates a new array.

```python
import numpy as np
arr1=np.array([1,2,3])
arr2=np.array([4,5,7])
arr3=np.stack((arr1,arr2),axis=1)
print(arr3)
```
<img width="744" height="338" alt="image" src="https://github.com/user-attachments/assets/4fd34f5f-d00e-4109-a8c4-d2ae595e5835" />

# Now see axis=1, and 2D arrays

```python
import numpy as np
arr1=np.array([[1,2,3],[11,12,13]])
arr2=np.array([[4,5,7],[44,55,77]])
arr3=np.concatenate((arr1,arr2),axis=1)
print(arr3)
```
<img width="892" height="298" alt="image" src="https://github.com/user-attachments/assets/0ae0c48c-04b2-4030-a5e8-ef8e99dfe4e1" />

In 2D array each array is like a matrix. axis=0 is row and axis=1 is column.
So axis=0 shape of all individual array must be unchanged in the concatenated and only thing can be changed is column. So here corresponding rows in all all arrays will be concatenated to create one array --only the number of columns will increase.

# In stacking, the dimension will increase from 2D to 3D--so blocks will be created. In 3D stacked arrays ineach block have axis=0 as blocks, axis=1 as rows and axis 2 as columns. So if we have to change only axis 1 shape without changing axis=0, we cannot change block number. so here ith block will consists of ith arrays from each block.

```python
import numpy as np
arr1=np.array([[1,2,3],[11,12,13]])
arr2=np.array([[4,5,7],[44,55,77]])
arr3=np.stack((arr1,arr2),axis=1)
print(arr3)
```
<img width="792" height="414" alt="image" src="https://github.com/user-attachments/assets/8c190171-c17a-42b3-9383-b71a4eb13fed" />

# axis=1, 3D array

Note: now we have individual 3D arrays to concatenate at axis=1, then blocks are axis 0, rows in each block is axis=1; and elements in each row is column. So block number in individual arrays need to be the same in concatenated array. However number of rows can changed and number of columns nned to be the same. So ith block will consist of the i-th rows from all blocks

```python
import numpy as np
arr1=np.array([[[1,2,3],[11,12,13]],[[7,8,9],[17,18,19]]])
arr2=np.array([[[4,5,7],[44,55,77]],[[100,101,104],[201,206,211]]])
arr3=np.concatenate((arr1,arr2),axis=1)
print(arr3)
``` 
<img width="1256" height="560" alt="image" src="https://github.com/user-attachments/assets/69d52ce1-0869-4f6a-aec7-0a146c91aa78" />

See two arrays to join each have two blocks and each blocks have two arrays. In concatenated array ith block will consists of all rows of ith block in both individual arrays.

# Stacking two 3D indivual arrays to stack. In stacking one dimension will increase--stacked array will have 4 dimension. In 4 dimension, the first axis (axis=0) is number blocks which must the same as the individual array which is 2 in our case. The new dimension is subblocks in each block and this is axis 1. So in stacking, ith block in stacked array will consists of ith blocks from all individual array blocks as subblocks. For example first block in stacked block will consists of first blocks from individual arrays as subblocks --in the first block of the stacked module.


```python
import numpy as np
arr1=np.array([[[1,2,3],[11,12,13]],[[7,8,9],[17,18,19]]])
arr2=np.array([[[4,5,7],[44,55,77]],[[100,101,104],[201,206,211]]])
arr3=np.stack((arr1,arr2),axis=1)
print(arr3)
```
<img width="1218" height="630" alt="image" src="https://github.com/user-attachments/assets/5ea0a399-998b-4475-b051-f06fafaa8efc" />

# Now two 3D indivial arrays to be stacked in axis 2

```python
import numpy as np
arr1=np.array([[[1,2,3],[11,12,13]],[[7,8,9],[17,18,19]]])
arr2=np.array([[[4,5,7],[44,55,77]],[[100,101,104],[201,206,211]]])
arr3=np.stack((arr1,arr2),axis=2)
print(arr3)
```
<img width="1210" height="634" alt="image" src="https://github.com/user-attachments/assets/6e9bf5bb-d1b5-42ca-a091-a89aec424058" />

Rule 1: In stacking one dimension will increase. So first concatenate all blocks in array as subblocks as axis=0. The blocks of first array will consist of one sub-block and the blocks of array 2 will create another sub-block in the stacked array.
Rule 2: If change needs to done in axis one --create i-th block with corresponding ith sub-blocks from all blocks. For exis 2 create each 2D arrays with the corresponding rows from each subblock/ 
Rule2: axis 3--create arrays with corresponding elements from each block

```python
import numpy as np
arr1=np.array([[[1,2,3],[11,12,13]],[[7,8,9],[17,18,19]]])
arr2=np.array([[[4,5,7],[44,55,77]],[[100,101,104],[201,206,211]]])
arr3=np.stack((arr1,arr2),axis=3)
print(arr3)

```

<img width="1130" height="780" alt="image" src="https://github.com/user-attachments/assets/bb2deb20-3fd5-44b0-b111-b395c0124651" />

aaaaaaaaaaaaaaaaaaa
<img width="1076" height="182" alt="image" src="https://github.com/user-attachments/assets/3683890e-713c-48ab-ae55-887cbeb5d296" />

```python
from numpy import random

x = random.randint(100, size=(3, 5))

print(x)

```

<img width="786" height="336" alt="image" src="https://github.com/user-attachments/assets/995a811b-fb89-4032-92ef-6dc814b6684c" />
<img width="890" height="368" alt="image" src="https://github.com/user-attachments/assets/561c8d0a-d319-4fe4-af18-2f33605f4af6" />

```python

from numpy import random

x = random.rand(5)

print(x)
```
<img width="994" height="284" alt="image" src="https://github.com/user-attachments/assets/49c49f12-9700-429a-8a34-1ae4a2d7c1ee" />
<img width="882" height="164" alt="image" src="https://github.com/user-attachments/assets/1a72c365-2a13-454c-813d-106dcfc77439" />

```python
from numpy import random

x = random.rand(3, 5)

print(x)

```
<img width="1040" height="336" alt="image" src="https://github.com/user-attachments/assets/a9a57a13-d505-4c8d-9c89-2a1527587604" />
