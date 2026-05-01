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

<img width="2144" height="1252" alt="image" src="https://github.com/user-attachments/assets/7c0dfa2e-aa5f-47cd-9c5d-4d1a40132e9d" />
<img width="942" height="326" alt="image" src="https://github.com/user-attachments/assets/21508014-f516-469c-9b45-8edfa7a998b0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

x = df["Calories"].median()

df.fillna({"Calories": x}, inplace=True)
```

<img width="2342" height="1226" alt="image" src="https://github.com/user-attachments/assets/e3145a84-7a4a-4b33-abc2-9c7cfd920d5b" />
<img width="1036" height="360" alt="image" src="https://github.com/user-attachments/assets/413640ef-640f-472d-923a-436da3e9cba0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

x = df["Calories"].mode()[0]

df.fillna({"Calories": x}, inplace=True)
```
<img width="2354" height="1230" alt="image" src="https://github.com/user-attachments/assets/99b99e94-a6d0-4d2f-9311-c62dc8cd0fec" />
<img width="1688" height="1028" alt="image" src="https://github.com/user-attachments/assets/a31a999b-7113-422c-8717-414fdcd2d245" />
<img width="1588" height="502" alt="image" src="https://github.com/user-attachments/assets/5e66e217-5b59-43bf-9d76-0198fc38c4b9" />
<img width="1442" height="766" alt="image" src="https://github.com/user-attachments/assets/735f233d-00f3-44d5-aa91-87135e06174c" />
<img width="1332" height="380" alt="image" src="https://github.com/user-attachments/assets/aa83a7c7-e74f-416e-8d13-257a7c902fa2" />
<img width="1622" height="950" alt="image" src="https://github.com/user-attachments/assets/917e389f-6ed7-461f-ab54-2c3a995a531f" />
<img width="1450" height="646" alt="image" src="https://github.com/user-attachments/assets/e4e8fa6e-3c64-4490-aad7-2eea56c24c5e" />
<img width="1650" height="976" alt="image" src="https://github.com/user-attachments/assets/d24a3c1f-e273-4800-a3a7-fe99043a0e29" />
<img width="1502" height="648" alt="image" src="https://github.com/user-attachments/assets/8130cd83-a642-45bd-8801-13b308d1f559" />
<img width="1506" height="784" alt="image" src="https://github.com/user-attachments/assets/86dac98c-41d9-4a49-adf5-461d3a9254eb" />
