Rule1: hsplit creates required number of column arrays using the corresponding elements from each array. For example, the first column array consists of first elements from each array:

Rule 2: vsplit splits the list of arrays into blocks of arrays, each block consists of consecutive arrays in way so that required number of blocks are created.




<img width="1800" height="788" alt="image" src="https://github.com/user-attachments/assets/0ef4a388-3a0f-431d-92aa-2a60cfd221c7" />
<img width="1586" height="1068" alt="image" src="https://github.com/user-attachments/assets/f0be256d-8468-4b16-9954-77e9930e0d73" />
<img width="1802" height="944" alt="image" src="https://github.com/user-attachments/assets/81206ef4-d3f1-4b4f-be71-b4b801f4842d" />
<img width="1716" height="992" alt="image" src="https://github.com/user-attachments/assets/2f61cee8-9221-4564-9374-96d2280e0fc6" />
<img width="1730" height="1064" alt="image" src="https://github.com/user-attachments/assets/45dfc7e1-b249-40ec-9048-ad45c45453c3" />
<img width="1558" height="906" alt="image" src="https://github.com/user-attachments/assets/13633bf1-26a3-4d02-a03e-062257ceea53" />
<img width="1786" height="700" alt="image" src="https://github.com/user-attachments/assets/e7fc915f-2b45-42ee-aa48-789a533114f2" />
<img width="1478" height="806" alt="image" src="https://github.com/user-attachments/assets/0f6292b5-4fc7-446a-b895-77a30e4dad8a" />
<img width="1432" height="972" alt="image" src="https://github.com/user-attachments/assets/e87ab538-b5f6-4256-9408-30a4fa7819ca" />
<img width="1736" height="162" alt="image" src="https://github.com/user-attachments/assets/1079f546-022b-4658-b028-57e5c8aa2b27" />
<img width="1796" height="888" alt="image" src="https://github.com/user-attachments/assets/06dde2c3-7405-4916-a7bd-65636224b8e7" />
<img width="1688" height="898" alt="image" src="https://github.com/user-attachments/assets/2b1a24cb-8806-4c70-a8f9-f4f26764496a" />
<img width="1738" height="702" alt="image" src="https://github.com/user-attachments/assets/4b0aac52-9e91-4846-b6d2-53f0a93b75f1" />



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
<img width="1772" height="1096" alt="image" src="https://github.com/user-attachments/assets/22527a40-a335-4397-8841-8ad6d6237cb5" />
<img width="1006" height="820" alt="image" src="https://github.com/user-attachments/assets/43335cd7-e4d7-407f-9efc-c3ac236ea673" />
<img width="1524" height="384" alt="image" src="https://github.com/user-attachments/assets/8c0be156-4c20-46db-ba00-bae9cc1064e4" />
<img width="1800" height="844" alt="image" src="https://github.com/user-attachments/assets/c00ba91b-8b68-4774-b152-2cd47023ae8f" />
<img width="1440" height="624" alt="image" src="https://github.com/user-attachments/assets/f793366e-385d-4e56-b96b-0e9a77e4f64b" />
<img width="1382" height="606" alt="image" src="https://github.com/user-attachments/assets/fca7780f-e6af-4874-abc2-b6b969e60753" />
<img width="1604" height="774" alt="image" src="https://github.com/user-attachments/assets/4d57761b-1f8e-4fb6-8f96-e996c45c9726" />
<img width="1872" height="890" alt="image" src="https://github.com/user-attachments/assets/27cd86d8-1d21-4cc5-ae3a-4e628cb0bd40" />
<img width="1344" height="570" alt="image" src="https://github.com/user-attachments/assets/ab7adc5e-3f78-4850-bbce-43f7ed6d428d" />
<img width="1618" height="898" alt="image" src="https://github.com/user-attachments/assets/943e4adf-943d-44ee-a020-4e2f58efb120" />


Rule 3: dsplit is like height and only works in 3D Arrays or in higher order. If in the orginal array, each row contains 3 elements, then we can determine the number of dsplits possible in the array:
Step1: check how many elements each row of the array has? Say it is 3. Now find all the number equal to or lower than 3 by which 3 is divisible. There are two numbers: 1 and 3. so we can split it by or 3. 
a) If we split the orginal array by 1,then it will create a list of array where each block will be split into a separate array in the list.
b) if we split the original array by 3, then it will return list of column arrays. 
 # In the list, the total number of column arrays will be equal to the specified maximum number of split (3) 
#In each column array, number of columns will be equal to the number of blocks.
# Each column will consists of the corresponding elements of row arraows in the same block. For example, First column in the first column array will have the first elements of all rows in the first block. Similarly, second column in the first column array will contain the first elements of all rows in the second block. Similarly the second column in first array will have first elements of all rows in the second block. In the same way second column in the second array will contain the second elements from the rows in the second block/

<img width="1426" height="580" alt="image" src="https://github.com/user-attachments/assets/5ed890d3-aae7-4bcf-aae8-c2704456661b" />

<img width="1556" height="604" alt="image" src="https://github.com/user-attachments/assets/b15279e0-b8b2-4835-84e1-98aed77dd025" />

<img width="1922" height="902" alt="image" src="https://github.com/user-attachments/assets/513cb6ea-6152-4653-9f3e-a8d69481a3bc" />
<img width="1774" height="730" alt="image" src="https://github.com/user-attachments/assets/902f23a1-2fd8-4c32-8a48-2f2232c605fb" />
<img width="1488" height="568" alt="image" src="https://github.com/user-attachments/assets/23b105f5-9fc2-48d9-b420-5f16540d3d3c" />
<img width="1600" height="576" alt="image" src="https://github.com/user-attachments/assets/fedad718-5b6e-40ae-8692-19444736c1a7" />
<img width="1224" height="638" alt="image" src="https://github.com/user-attachments/assets/4991a920-8f05-4106-ace9-fdae4aa9c47c" />


```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr, 3)

print(newarr)
```

<img width="1590" height="804" alt="image" src="https://github.com/user-attachments/assets/380a1ef7-4cb0-4253-9c74-8736da29b566" />

```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr,1)
print(arr)

print(newarr)
```
<img width="1510" height="728" alt="image" src="https://github.com/user-attachments/assets/db9e05a5-4540-4c29-8973-8f806c5a61d0" />

```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr,2)
print(arr)

print(newarr)
```
<img width="1600" height="714" alt="image" src="https://github.com/user-attachments/assets/5c90ec5a-f5c5-4a26-bcee-d5986c06587e" />

<img width="1732" height="758" alt="image" src="https://github.com/user-attachments/assets/17351c09-52a9-48dc-a51d-ebbbbebf5286" />
<img width="1546" height="590" alt="image" src="https://github.com/user-attachments/assets/d1191512-2579-4bbb-a3d5-a6a083817d57" />
<img width="1622" height="820" alt="image" src="https://github.com/user-attachments/assets/f5701e60-60aa-4374-bde1-d5fff76a59ea" />

<img width="1774" height="868" alt="image" src="https://github.com/user-attachments/assets/c8e9370e-bd72-40ed-936b-307b6bfca927" />
<img width="1282" height="718" alt="image" src="https://github.com/user-attachments/assets/028ab356-a0ac-4397-b8c4-a272fe928a17" />
<img width="1178" height="374" alt="image" src="https://github.com/user-attachments/assets/2a068214-3246-41a6-9d77-2614afc344ce" />
<img width="1156" height="656" alt="image" src="https://github.com/user-attachments/assets/1a76085b-db82-4ca4-bad2-59b4a4be5e0b" />
<img width="1348" height="994" alt="image" src="https://github.com/user-attachments/assets/f3be32a4-5c6a-4f17-af8d-abbd7e2b6e78" />
<img width="1742" height="608" alt="image" src="https://github.com/user-attachments/assets/0ef2294a-98ca-4f04-8caa-d61db0f9e6e9" />

