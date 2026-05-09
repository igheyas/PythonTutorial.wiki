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
