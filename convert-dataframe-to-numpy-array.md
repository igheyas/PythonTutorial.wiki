Source:https://www.geeksforgeeks.org/python/pandas-dataframe-to_numpy-convert-dataframe-to-numpy-array/
<img width="1662" height="468" alt="image" src="https://github.com/user-attachments/assets/6ecc05b3-da6f-41e0-9c8e-469ccc003dd2" />

```python

import pandas as pd
df = pd.DataFrame(
	[[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
	[10, 11, 12]],
	columns=['a', 'b', 'c'])
a = df.to_numpy()

print(type(a),a)
```

<img width="1204" height="510" alt="image" src="https://github.com/user-attachments/assets/c12d1fab-38ba-4f39-b1c1-24f7b9c0bca9" />


<img width="1790" height="1020" alt="image" src="https://github.com/user-attachments/assets/31f8d1fa-2393-4e3c-880d-e3434d49b958" />
<img width="1750" height="812" alt="image" src="https://github.com/user-attachments/assets/05caf0e6-9ccf-4ce2-bf06-653cadaccfb6" />
<img width="1598" height="794" alt="image" src="https://github.com/user-attachments/assets/50fd9154-5274-46ad-8999-f55a3f7541ad" />

Upload file and then put cursor next to the file in vertical panel of the google colab, click right and copy path and use the path

```python
import pandas as pd
v=pd.read_excel("/data1.xlsx")
print(v)
print(type(v))
v1=pd.DataFrame(v)
print(v1)
v2=v1.to_numpy()
print(v2)
```
<img width="934" height="996" alt="image" src="https://github.com/user-attachments/assets/d6e338dd-ee75-4b86-b4ba-f664a1411968" />

# Creating pandas dataframe with list

```python
import numpy as np
import pandas as pd
df = pd.DataFrame(
    [[1, 2, 3],
     [4, 5, 6.5],
     [7, 8.5, 9],
     [10, 11, 12]],
    columns=['a', 'b', 'c']
)
print(df)

```
<img width="834" height="572" alt="image" src="https://github.com/user-attachments/assets/2a5f1884-71d8-4cb9-9316-6fe515ce7ede" />


qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq
<img width="1666" height="520" alt="image" src="https://github.com/user-attachments/assets/6e0ecacb-cd3f-4c78-92d7-e38430581994" />

```python
import pandas as pd
df = pd.DataFrame(
	[[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
	[10, 11, 12]],
	columns=['a', 'b', 'c'])
a = df.to_numpy()

print(type(a),a)
```
<img width="764" height="542" alt="image" src="https://github.com/user-attachments/assets/9eadd204-2575-4a37-b62b-cc483996a09a" />
<img width="1676" height="974" alt="image" src="https://github.com/user-attachments/assets/a5abeb27-d160-479b-993d-d8f2b6a35a4d" />
<img width="1684" height="258" alt="image" src="https://github.com/user-attachments/assets/c7dbced3-4333-419d-9eef-a4a0b2d2e7ec" />

```python
import pandas as pd
df = pd.DataFrame(
	[[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
	[10, 11, 12]],
	columns=['a', 'b', 'c'])

a = df[['a', 'c']].to_numpy()
print(type(a),a)
```
<img width="1728" height="882" alt="image" src="https://github.com/user-attachments/assets/3a7a0c27-a992-4f9e-98c2-47c20b1fd8c2" />
<img width="1606" height="424" alt="image" src="https://github.com/user-attachments/assets/e7827a27-0017-44bd-8e7b-0ca7bff2c3ad" />

```python
import numpy as np
import pandas as pd
df = pd.DataFrame(
    [[1, 2, 3],
     [4, 5, 6.5],
     [7, 8.5, 9],
     [10, 11, 12]],
    columns=['a', 'b', 'c']
)

a = df.to_numpy()
print(a.dtype, a)
```
<img width="1636" height="644" alt="image" src="https://github.com/user-attachments/assets/6c174e35-19e6-420b-a8de-bba236011f87" />

```python
import pandas as pd
df = pd.DataFrame(
	[[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
	[10, 11, 12]],
	columns=['a', 'b', 'c'])

a = df.to_numpy(dtype='float32')
print(a.dtype,a)
```
<img width="1656" height="664" alt="image" src="https://github.com/user-attachments/assets/72a0e282-f502-457b-bed5-e7e9bca8b7be" />

```python
import pandas as pd

df = pd.DataFrame(
    [[1, 'apple', 3.5],
     [4, 'banana', 6],
     [7, 'cherry', 9.1],
     [10, 'date', 12]],
    columns=['id', 'fruit', 'value']
)

a = df.to_numpy(dtype='str')
print(a.dtype,a)
```
<img width="1584" height="480" alt="image" src="https://github.com/user-attachments/assets/8641a79b-ea5f-4b84-9d3c-ee744f762515" />

