Source: https://www.w3schools.com/python/pandas/pandas_dataframes.asp
<img width="1944" height="628" alt="image" src="https://github.com/user-attachments/assets/960095db-1ada-40eb-93e5-5bdc131e8135" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df) 
```
<img width="832" height="712" alt="image" src="https://github.com/user-attachments/assets/b8facc14-3b82-493a-adbe-1f60239165d3" />
<img width="800" height="474" alt="image" src="https://github.com/user-attachments/assets/5bb9c7bc-4997-4ca5-8cb2-d9405dced406" />

<img width="1576" height="592" alt="image" src="https://github.com/user-attachments/assets/5ad6c80d-d23e-4f42-b83b-1d5cc953cb36" />

```python
#refer to the row index:
print(df.loc[0])
```
<img width="706" height="262" alt="image" src="https://github.com/user-attachments/assets/67837efa-208b-4dbe-947f-49e7e1cd5c5f" />
<img width="1128" height="1104" alt="image" src="https://github.com/user-attachments/assets/b27ce5c9-39d4-42de-a3de-b92f52935d74" />

```python
#use a list of indexes:
print(df.loc[[0, 1]])
```
<img width="542" height="264" alt="image" src="https://github.com/user-attachments/assets/cc1a11ed-ecce-4419-87ed-178d0b5a186e" />
<img width="1474" height="882" alt="image" src="https://github.com/user-attachments/assets/51d15a99-d321-4a43-9b38-8dd10e50860e" />
