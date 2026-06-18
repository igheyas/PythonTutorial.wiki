[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Rule1: In stacking if there is blocks--then in axis 0, all blocks will be concatenated. 

Rule2: In stacking, if there is blocks--then after axis 0 conversion, in axis 1 --each block will consists of corresponding arrays from each block.
For eaxample first block or layer 0 will consists of first array from each block, second block will consists of  second array from each block, third block consists of third arrays from each block.

Rule 3: after axis 1 conversion, if you need axis 2 conversion, then in each block columns will become rows.

<img width="896" height="448" alt="image" src="https://github.com/user-attachments/assets/8e00ebdf-14a9-4a1b-b35f-20e195752b2d" />

<img width="898" height="452" alt="image" src="https://github.com/user-attachments/assets/23d11957-2028-4be6-861b-b073d3bf2b89" />
<img width="1022" height="516" alt="image" src="https://github.com/user-attachments/assets/b33333f5-9079-422c-adf4-10c66f573b9a" />

Rule: hstack: it converts each blocks to an array where each blocks corresponding arrays are concatenated into one. That is first block consists of first array from each, second block's array after stacking consists of second arrays from each block--so on.

```python
import numpy as np
arr1=np.array([[1,2,4],[3,6,9]])
arr2=np.array([[5,3,4],[8,7,11]])
arr3=np.hstack((arr1,arr2))
print(arr3)
```

<img width="1120" height="376" alt="image" src="https://github.com/user-attachments/assets/8144fb30-fe5c-481a-8cfa-215b32b67701" />

# vstack will merge all blocks into one where all arrays will appear one after another

<img width="1772" height="918" alt="image" src="https://github.com/user-attachments/assets/f1603e5a-a07c-45d7-98cc-d4873c77123c" />
<img width="1772" height="918" alt="image" src="https://github.com/user-attachments/assets/715194f2-3412-40c4-b5e1-1efb99e01f3c" />
<img width="1504" height="334" alt="image" src="https://github.com/user-attachments/assets/a3aa244b-ba40-491f-b9cf-fb132c5160b1" />

```python
import numpy as np
arr1=np.array([[1,2,4],[3,6,9]])
arr2=np.array([[5,3,4],[8,7,11]])
arr3=np.vstack((arr1,arr2))
print(arr3)
```
<img width="974" height="426" alt="image" src="https://github.com/user-attachments/assets/2036b5aa-9e67-4cab-bbbb-16f4f5e6a0c6" />

# dstack rule: it will work in two steps:

step1: Each block will consists of corresponding arrays from each block. That is first block will consists of first arrays from each block, second block will consists of second arrays of each block and so on

Step2: In each block from step1, each corresponding elements from all arrays in the block will create an array. So first array in the block will contains of first elements from all arrays in the block, similarly second array will consists of second elements from all rows in the block

<img width="1426" height="776" alt="image" src="https://github.com/user-attachments/assets/a74d0fef-a497-4916-a730-8610efcd0e25" />

<img width="1528" height="642" alt="image" src="https://github.com/user-attachments/assets/9c031ef0-603c-44af-86dc-eec6397adc4a" />

```python
import numpy as np
arr1=np.array([[1,2,4],[3,6,9]])
arr2=np.array([[5,3,4],[8,7,11]])
arr3=np.dstack((arr1,arr2))
print(arr3)
```
<img width="924" height="500" alt="image" src="https://github.com/user-attachments/assets/0e4ebd82-3ceb-4900-81bf-41220e2d33b1" />

<img width="1652" height="840" alt="image" src="https://github.com/user-attachments/assets/b060e34e-d2e7-4729-bd21-b8edba9b8de6" />
<img width="1450" height="824" alt="image" src="https://github.com/user-attachments/assets/436dfd91-52c9-4e64-a591-0a6279604384" />
<img width="1532" height="970" alt="image" src="https://github.com/user-attachments/assets/2dd95678-eb75-4b2f-a4f2-cf84824c6ba3" />
<img width="1544" height="278" alt="image" src="https://github.com/user-attachments/assets/b9c9be16-08e2-41fd-8b57-a8293104feed" />
<img width="1738" height="716" alt="image" src="https://github.com/user-attachments/assets/cfa239dc-53d6-48c1-82df-06a6c940cdbb" />
<img width="1532" height="522" alt="image" src="https://github.com/user-attachments/assets/956c5601-7226-49ae-8256-c1526fabb128" />
<img width="1656" height="938" alt="image" src="https://github.com/user-attachments/assets/2d7ae3db-5f64-41fd-a581-98127b0c5b4d" />

```python
import numpy as np
a1=np.array([[[42,43,44],[52,53,56]],[[55,56,57],[61,62,63]]])
a2=np.array(([[[32,33,34],[62,63,67]],[[71,72,73],[77,78,79]]]))
a3=np.hstack((a1,a2))
print(a3)

```
<img width="1290" height="530" alt="image" src="https://github.com/user-attachments/assets/ae41ce92-f61f-4914-8c1e-e915616fae29" />

```python
import numpy as np
a1=np.array([[[42,43,44],[52,53,56]],[[55,56,57],[61,62,63]]])
a2=np.array(([[[32,33,34],[62,63,67]],[[71,72,73],[77,78,79]]]))
a3=np.vstack((a1,a2))
print(a3)
```
<img width="1142" height="582" alt="image" src="https://github.com/user-attachments/assets/dc67dc11-49b8-41c3-9e2b-b7fd0438cd58" />

```python
import numpy as np
arr1=np.array([[2,4,5],[6,8,9],[11,12,13],[14,15,16]])

arr2=np.array([[7,8,6],[3,1,5],[17,18,19],[20,21,22]])
x=np.hstack((arr1,arr2))
print(x)
```
<img width="1146" height="480" alt="image" src="https://github.com/user-attachments/assets/565eda21-d27e-4b34-8778-9d01cd6485f4" />

```python
import numpy as np
arr1=np.array([[[2,4,5],[6,8,9],[11,12,13],[14,15,16]],[[21,22,23],[24,25,26],[27,28,29],[30,31,32]]])

arr2=np.array([[[7,8,6],[3,1,5],[17,18,19],[20,21,22]],[[41,42,43],[44,45,46],[47,48,49],[50,51,52]]])
x=np.hstack((arr1,arr2))
print(x)
```
<img width="1736" height="922" alt="image" src="https://github.com/user-attachments/assets/7b608777-abc1-4185-9253-c9eb3eb18c0f" />

#in dstack dimension increases if individual rrays are 2D, otherwise does not change dimension.

<img width="1904" height="780" alt="image" src="https://github.com/user-attachments/assets/192ade8e-0481-4d4d-811e-3b6208d22b48" />

<img width="1478" height="906" alt="image" src="https://github.com/user-attachments/assets/31a3ee78-3bed-440f-8a3f-acfece62b739" />
<img width="1576" height="754" alt="image" src="https://github.com/user-attachments/assets/ed251b0e-d9c6-42d1-bcc0-e08556184946" />
<img width="1452" height="626" alt="image" src="https://github.com/user-attachments/assets/9952d73d-20e8-4a8b-ae67-e2ce300e522b" />
<img width="1408" height="636" alt="image" src="https://github.com/user-attachments/assets/240229cf-9955-4fbc-879d-60b7a5024005" />

```python
import numpy as np
a1=np.array([[[42,43,44],[52,53,56]],[[55,56,57],[61,62,63]]])
a2=np.array(([[[32,33,34],[62,63,67]],[[71,72,73],[77,78,79]]]))
a3=np.dstack((a1,a2))
print(a3)
```
<img width="1170" height="386" alt="image" src="https://github.com/user-attachments/assets/6e759a71-d5a6-40ab-8811-df9cd3db5458" />

```python
import numpy as np
arr1=np.array([[1,2,4],[3,6,9]])
arr2=np.array([[5,3,4],[8,7,11]])
arr3=np.dstack((arr1,arr2))
print(arr3)
```
<img width="984" height="456" alt="image" src="https://github.com/user-attachments/assets/27598f99-b217-4e68-b8f0-15c91449fc7d" />

###############################
# 0d array: after stacking will be 1d array--will be an array

```python
import numpy as np
a1=np.array(42)
a2=np.array(32)
a3=np.stack((a1,a2))
print(a3)
```
<img width="600" height="260" alt="image" src="https://github.com/user-attachments/assets/8d97ac73-9294-48a9-9d4a-f220141798bc" />

```python
import numpy as np
a1=np.array([42,43,44])
a2=np.array([32,33,34])
a3=np.stack((a1,a2), axis=0)
print(a3)
```
<img width="876" height="350" alt="image" src="https://github.com/user-attachments/assets/781254f2-f6b1-443f-b386-fba8f58fb724" />

Rule1: two 1D array stacking in axis=0 will create a matrix array or more precisely a 2D array.
Rule 2: If two 1D array is stacked in axis=1, then create ith row of a matrix by the ith element from each 1D array

```python
import numpy as np
a1=np.array([42,43,44])
a2=np.array([32,33,34])
a3=np.stack((a1,a2), axis=1)
print(a3)
```
<img width="700" height="354" alt="image" src="https://github.com/user-attachments/assets/c1db4aa9-0770-4fe7-b63d-8c9e884f7b98" />


# stackin two 2D arrays (or matrix)
Rule 1: In axis 0, each matrix will be block in new stacked matrix, no swapping.
Rule 2: In axis 1: ith block will consists of ith rows from each individual block to be stacked
Rule 3: In axis 2, ith block will consists of arrays with the elements of ith rows in each block. within ith rows of all blocks --each jth elements will form the jth row.

```python
import numpy as np
a1=np.array([[42,43,44],[52,53,56]])
a2=np.array(([32,33,34],[62,63,67]))
a3=np.stack((a1,a2), axis=0)
print(a3)

```
<img width="482" height="198" alt="image" src="https://github.com/user-attachments/assets/1d07873d-e80e-48f1-bea8-f7102d617441" />

```python
import numpy as np
a1=np.array([[42,43,44],[52,53,56]])
a2=np.array(([32,33,34],[62,63,67]))
a3=np.stack((a1,a2), axis=1)
print(a3)
```
<img width="782" height="406" alt="image" src="https://github.com/user-attachments/assets/4738f1af-9eac-4547-b84c-db617dca59c9" />

```python
import numpy as np
a1=np.array([[42,43,44],[52,53,56]])
a2=np.array(([32,33,34],[62,63,67]))
a3=np.stack((a1,a2), axis=2)
print(a3)

```
<img width="812" height="470" alt="image" src="https://github.com/user-attachments/assets/1f7778c0-1bd3-4e09-be82-41b3bac7e064" />

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=0)
print(ax)
```
<img width="1252" height="728" alt="image" src="https://github.com/user-attachments/assets/56994c08-44cb-44e3-b8ce-23b73c15f29c" />

