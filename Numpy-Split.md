[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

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

arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15], [16, 17, 18]])

newarr = np.vsplit(arr,6)

print(newarr)
```
<img width="1634" height="286" alt="image" src="https://github.com/user-attachments/assets/7e0406ba-c40a-46cf-9fb6-c66970147c31" />

```python
import numpy as np

arr = np.array([[1, 2, 3,111,122,133], [4, 5, 6,444,555,666], [7, 8, 9, 777, 888, 999], [10, 11, 12, 109,117,119], [13, 14, 15, 133, 144, 155], [16, 17, 18, 166, 177, 188]])

newarr = np.hsplit(arr,3)

print(newarr)

```

<img width="1984" height="980" alt="image" src="https://github.com/user-attachments/assets/12ab422c-2980-4442-a1ae-04047d4f9ccc" />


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

```python
import numpy as np
arr=np.array([[1,2],[3,4],[4,7]])
print(arr.ndim)
arr1=np.dsplit(arr,2)

print(arr1)
```
<img width="1454" height="774" alt="image" src="https://github.com/user-attachments/assets/c4f06f7a-3183-4568-b33c-792123326386" />

```python
import numpy as np
arr=np.array([[[22,23],[11,13]],[[44,45],[55,56]]])
print(arr.ndim)
print(arr.shape)
arr1=np.dsplit(arr,2)

print(arr1)
```
#Note: for dsplit array must be 3d (or higher)
<img width="1136" height="564" alt="image" src="https://github.com/user-attachments/assets/1a6e76ad-0856-41cd-a531-6c5769ec18b7" />

# hsplit

## 3d array
```python
import numpy as np
arr=np.array([[[22,23],[11,13]],[[44,45],[55,56]]])
print(arr.ndim)
print(arr.shape)
arr1=np.hsplit(arr,2)

print(arr1)
```
<img width="1090" height="442" alt="image" src="https://github.com/user-attachments/assets/78cc7bde-c87b-4ca9-98e8-2ad6f2449e3f" />

## 2D array

```python
import numpy as np
arr=np.array([[2,3],[11,12],[44,45],[55,56]])
print(arr.ndim)
print(arr.shape)
arr1=np.hsplit(arr,2)

print(arr1)
```
<img width="1118" height="512" alt="image" src="https://github.com/user-attachments/assets/3f34b630-2f79-40d4-bf87-d98a54070c5a" />

## 1D Array

```python
import numpy as np
arr=np.array([1,4,5,6,7,9])
print(arr.ndim)
print(arr.shape)
arr1=np.hsplit(arr,2)

print(arr1)
```
<img width="816" height="354" alt="image" src="https://github.com/user-attachments/assets/592b7361-12bf-46ef-b137-f65fb25f0dbd" />

# vsplit

## ID Array
### Example:1
```python
import numpy as np
arr=np.array([2,3,4,5,6,7,8,10,15,16])

arr1=np.vsplit(arr)

print(arr1)
```
<img width="1324" height="590" alt="image" src="https://github.com/user-attachments/assets/a945cc66-f14c-4bc9-9110-ecac4eb6400b" />
<img width="1748" height="936" alt="image" src="https://github.com/user-attachments/assets/15afceda-5610-497d-88be-f28be2aa70cd" />
<img width="1872" height="848" alt="image" src="https://github.com/user-attachments/assets/25b4f813-5ff8-4298-8bcc-af7afb1ff182" />
<img width="1546" height="824" alt="image" src="https://github.com/user-attachments/assets/13a442d7-f0bd-4988-803b-0b0a1a89b191" />

### Example 2

```python
import numpy as np
arr=np.array(([2,3,4,5,6,7,8,10,15,16]))

arr1=np.vsplit(arr,2)

print(arr1)
```
<img width="1518" height="720" alt="image" src="https://github.com/user-attachments/assets/fd79f6e5-0ffc-4ed5-ac46-d7a8d128901c" />
Rule: vsplit possible in 2D or higher dimensional arrays

# vsplit in 2D array

## Example:
```python
import numpy as np
arr=np.array(([[2,3,4,5],[6,7,8,10],[15,16,17,18],[20,21,24,25]]))

arr1=np.vsplit(arr,2)

print(arr1)
```
<img width="984" height="310" alt="image" src="https://github.com/user-attachments/assets/35b0105c-92fc-4c53-b988-1734119c33f2" />

### Example 2

```python
import numpy as np
arr=np.array(([[2,3,4,5],[6,7,8,10],[15,16,17,18],[20,21,24,25]]))

arr1=np.vsplit(arr,4)

print(arr1)
```
<img width="1438" height="280" alt="image" src="https://github.com/user-attachments/assets/b436d2f8-76aa-44af-8fe2-54985303bd45" />

## Example 3: Above I gave redundantly two round brackets: here I have corrected this

```python
import numpy as np
arr=np.array([[2,3,4,5],[6,7,8,10],[15,16,17,18],[20,21,24,25]])

arr1=np.vsplit(arr,4)

print(arr1)
```
<img width="1402" height="288" alt="image" src="https://github.com/user-attachments/assets/09d821ed-5ac2-4788-9a6b-112b8a74e992" />

# vsplit in 3D array
### Example 1

```python
import numpy as np
arr=np.array([[[4,5,6,7],[11,12,13,14]],[[22,24,26,29],[31,34,37,38]]])

arr1=np.vsplit(arr,2)

print(arr1)
```
<img width="1162" height="316" alt="image" src="https://github.com/user-attachments/assets/28aa36d3-7871-45f8-bfc4-5f9fec1c7cd9" />

### Example 2

```python
import numpy as np
arr=np.array([[[4,5,6,7],[11,12,13,14]],[[22,24,26,29],[31,34,37,38]]])

arr1=np.vsplit(arr,4)

print(arr1)
```
<img width="1496" height="716" alt="image" src="https://github.com/user-attachments/assets/66680ac2-101a-4961-a8bb-5f286383eac0" />

### Example 3

```python
import numpy as np
arr=np.array([[[4,5,6,7],[11,12,13,14]],[[22,24,26,29],[31,34,37,38]]])

arr1=np.vsplit(arr,1)
3
print(arr1)
```
<img width="980" height="352" alt="image" src="https://github.com/user-attachments/assets/8b1ad072-eaec-4fa5-af36-039ee03d4449" />

# dsplit

## 3d array

```python
import numpy as np
arr=np.array([[[22,23],[11,13]],[[44,45],[55,56]]])
print(arr.ndim)
print(arr.shape)
arr1=np.dsplit(arr,2)

print(arr1)
```

<img width="950" height="544" alt="image" src="https://github.com/user-attachments/assets/e696d19a-0b9c-479c-8d36-36510e12286a" />

### Example
Note: list of Numpy arrays does not have any shape: shape is only for single arrays

```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr, 3)

print(newarr)
print(newarr.shape)
```
<img width="1242" height="854" alt="image" src="https://github.com/user-attachments/assets/24a5ce22-3c7a-474d-a201-e67636931a31" />

### Example:
```python
import numpy as np

arr = np.array([[[2,3,1],[4,6,3]],[[3,5,2],[7,8,9]]])

newarr = np.dsplit(arr, 3)

print(newarr)
print(newarr[0].shape)
```
<img width="1308" height="956" alt="image" src="https://github.com/user-attachments/assets/72ca7e99-9744-474a-a99d-0c7c2b433b08" />

### Example

```python
import numpy as np

arr = np.array([[[2,3],[4,6]],[[3,5],[7,8]]])

newarr = np.dsplit(arr, 2)

print(newarr)
print(newarr[0].shape)
```
<img width="1184" height="790" alt="image" src="https://github.com/user-attachments/assets/5352526d-c925-4680-8671-1730d06951ea" />

# Split according to axis
Rule1: In 3d array, blocks are axis 0, rows in each block is axis 1, and element of each array is axis =2

below we have an array with three blocks--we want to split in one piece and in axis 0 or blocks--that means return the original array

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])

newarr = np.array_split(arr, 1, axis=0)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1714" height="752" alt="image" src="https://github.com/user-attachments/assets/aec2fc40-b250-4b8a-a857-a655843e86fa" />

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])

newarr = np.array_split(arr, 2, axis=0)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)

```
axis 0 and we want a list of two arrays
<img width="1690" height="678" alt="image" src="https://github.com/user-attachments/assets/b9dc358f-a70f-4579-b874-ea39e437b7c1" />

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])

newarr = np.array_split(arr, 3, axis=0)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
Now we have three 2D arrays
<img width="1612" height="580" alt="image" src="https://github.com/user-attachments/assets/d3b92ed4-2a58-4b1d-b2a2-2a8a2eeb5f6a" />

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])
print(arr.shape)

newarr = np.array_split(arr, 3, axis=0)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1950" height="672" alt="image" src="https://github.com/user-attachments/assets/66842bbe-185a-44f9-a891-c0a44508fa4b" />

see shape--first axis=0 has 3, so we have to split the array with number that will be either 3 or smaller than 3 but with which 3 will be completely divisible.
Other split arrays will have other dimensions same (that is number of rows and number of columns in 3D original array)--that is the number of rows and columns in split arrays will be same of the original array

Since original arrays shape is (3,2,3) if we want to split it in axis 1( number of rows), we have to either use 1 or for split in axis 1:

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])
print(arr.shape)

newarr = np.array_split(arr, 1, axis=1)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1832" height="802" alt="image" src="https://github.com/user-attachments/assets/bc8aa0f8-6edc-48fb-825b-8c30a0638ca1" />

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])
print(arr.shape)

newarr = np.array_split(arr, 2, axis=1)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1814" height="838" alt="image" src="https://github.com/user-attachments/assets/d1b36ae1-9322-4493-923c-803cd36e77ff" />

In axis 2, we have 3 in shape of the original array (3,2,3)
so column with splitting can be done by either 1 or 3 in axis=2

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])
print(arr.shape)

newarr = np.array_split(arr, 1, axis=2)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1678" height="810" alt="image" src="https://github.com/user-attachments/assets/77198dd2-08fd-4d8e-8482-09932e2a898d" />

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]]])
print(arr.shape)

newarr = np.array_split(arr, 3, axis=2)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(k)
```
<img width="1800" height="1160" alt="image" src="https://github.com/user-attachments/assets/bdec9287-0681-4b9a-ac59-2ce646be110c" />

Now when we work with axis 2, then axis 0 and 1 in the original array will be same in the list of split arrays.  
 the original arrays is shape is (3,2,3) meaning 3 blocks--in each blocks 2 rows and three columns. If we split it into axis 2 by 3--then we should have 3 arrays in the array list, based on shapes 3 blocks in each array, in each blocks we will have 2 arrays ( rows) and one column (i.e., each row with one element)--that we have. each array is a column array consists of one column. Here each corresponding column will consists or corresponding elements from each rows in the same block.

# Note: if we do not mention axis, the default axis is 0

<img width="1610" height="598" alt="image" src="https://github.com/user-attachments/assets/d7f854ed-dbdf-41b1-b25b-e7c47b8a5100" />
<img width="1464" height="600" alt="image" src="https://github.com/user-attachments/assets/2e03f5bc-3f7e-42cc-867b-332077e9f626" />

aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
Rule1: array=3D, axis=2, array_split--function, we want array number 3.
See shape if it is (6,2,3)--then each array should contain 6 array and 2 arrays--if the arrays contain one element make sure they are column vectors. the last element is number of elements in the list. How may arrays we have already selected which is 3. The number of elements in each array will be decided by number of specifiec. splits. For example in (6,2,3)--each array has (6X2x3) or 36 elements. Now if want two split or array, then each array will have 6 blocksX2 rows=12. So the number of elements in each row 36/24>1. So one block minimum number elements in each row is 1. Then total element gone:6*2*1=12. The remaining elements: 36-12=24. So remaining 24 elements in the first block. so total number of rows in one block=6*2=12. Each row has the number of elements equal to 24/12=2. So in first block each element will have 6 blocks with two rows and 2 elements in each row. 

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]],[[20,21,23],[24,25,26]],[[27,28,29],[30,31,31]],[[32,33,34],[35,36,37]]])
print(arr.shape)

newarr = np.array_split(arr,6, axis=2)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(newarr[0].shape)
print(k)
```
<img width="2086" height="1236" alt="image" src="https://github.com/user-attachments/assets/fa8dc367-eaaa-43f3-9c68-8c9f8e402972" />
<img width="1654" height="860" alt="image" src="https://github.com/user-attachments/assets/df1626c5-aac7-44c1-8d8c-43e518e59ba3" />
<img width="1652" height="208" alt="image" src="https://github.com/user-attachments/assets/4e83c5c5-09a2-4d18-9add-4aee5cc218f1" />
<img width="1580" height="922" alt="image" src="https://github.com/user-attachments/assets/7d520687-792d-4dd5-a479-cf29c4527b39" />
<img width="1528" height="722" alt="image" src="https://github.com/user-attachments/assets/cdca0ece-bf1e-4057-a29a-d34b04bc882b" />
<img width="1570" height="436" alt="image" src="https://github.com/user-attachments/assets/de7326a1-f3dc-4184-8357-1080b8e5c499" />

Example:

```python
import numpy as np

arr = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]], [[13, 14, 15], [16, 17, 18]],[[20,21,23],[24,25,26]],[[27,28,29],[30,31,31]],[[32,33,34],[35,36,37]]])
print(arr.shape)

newarr = np.array_split(arr,2, axis=2)
#print(f"arr:{arr}")
k=arr[1,1]
print(newarr)
print(newarr[0].shape)
print(k)
```
<img width="846" height="1286" alt="image" src="https://github.com/user-attachments/assets/8ab8d7d9-5326-48af-b76e-3f4151420077" />

Rule: since it is working in axis 2: only the shape element of axis 2 can be changed from orginal array.
axis:0--number of blocks(or matrix) in the array should be the same.
axis:1--number of rows will be the same of the original array
axis:2--number of columns can be changed to keep the number of elements in the rows. However since they are individual arrays: it is possible that arrays may vary in the number of elements in the rows. even some arrays can be completely empty. 

<img width="1790" height="864" alt="image" src="https://github.com/user-attachments/assets/73c77747-6cc6-46d9-8a9f-41c42937fa51" />
<img width="1794" height="486" alt="image" src="https://github.com/user-attachments/assets/bd72aadd-45ca-44ec-8e81-ca992e4e2252" />
<img width="1630" height="968" alt="image" src="https://github.com/user-attachments/assets/e274e70d-d810-4c03-a0be-8e362714dbdb" />
<img width="1786" height="458" alt="image" src="https://github.com/user-attachments/assets/b118a21b-160f-4a4b-97c2-c2212f45d7dd" />
