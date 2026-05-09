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

