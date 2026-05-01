source: https://www.w3schools.com/python/pandas/pandas_cleaning_empty_cells.asp

<img width="1500" height="1006" alt="image" src="https://github.com/user-attachments/assets/3dd3403b-80be-4754-ba2c-4c4d9ac34d61" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

new_df = df.dropna()

print(new_df.to_string())
```
<img width="1380" height="510" alt="image" src="https://github.com/user-attachments/assets/3f93960e-4434-41cb-a320-84b490fb55d2" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

df.dropna(inplace = True)

print(df.to_string())
```
<img width="2426" height="1222" alt="image" src="https://github.com/user-attachments/assets/a95de4da-c6f2-42f1-94e0-867461093b5e" />
<img width="1754" height="166" alt="image" src="https://github.com/user-attachments/assets/7e954dd9-a8a8-4b52-9f7b-6d80ce724906" />
<img width="1120" height="496" alt="image" src="https://github.com/user-attachments/assets/3d6b9aa3-543d-4c3a-b1d7-3ceec00c4029" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

df.fillna(130, inplace = True)
```
<img width="2336" height="1236" alt="image" src="https://github.com/user-attachments/assets/9eabe54b-4e48-49bc-ace7-0c7eb21fb48f" />
<img width="1118" height="416" alt="image" src="https://github.com/user-attachments/assets/17ab5bd0-3c68-4e6b-81ca-6964146c9117" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

df.fillna({"Calories": 130}, inplace=True)
```

<img width="2288" height="1268" alt="image" src="https://github.com/user-attachments/assets/a8aadfa8-9770-4840-ae38-257b8e271568" />
<img width="1470" height="466" alt="image" src="https://github.com/user-attachments/assets/ce8c7288-814e-45a3-8d35-2667be1e6aa2" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

x = df["Calories"].mean()

df.fillna({"Calories": x}, inplace=True)
```