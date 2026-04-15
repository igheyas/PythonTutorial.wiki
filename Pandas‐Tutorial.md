# Source: https://www.w3schools.com/python/pandas/default.asp
<img width="1650" height="956" alt="image" src="https://github.com/user-attachments/assets/ac5e7029-b80f-4575-b633-7890a4689cb3" />
<img width="1668" height="748" alt="image" src="https://github.com/user-attachments/assets/8967bb5e-4b86-4f76-a6bd-f7637ecfb87b" />
<img width="1320" height="404" alt="image" src="https://github.com/user-attachments/assets/488cf609-c17c-479c-acd2-6fb9e60bd811" />


# Source: https://www.datacamp.com/tutorial/pandas


Source: https://www.datacamp.com/tutorial/pandas

<img width="1558" height="774" alt="image" src="https://github.com/user-attachments/assets/bd7366e6-6037-45ee-9e34-49d0a2b7b111" />
<img width="1528" height="814" alt="image" src="https://github.com/user-attachments/assets/bef69a6a-42bc-4b38-b598-41cfafd3b7be" />
<img width="1330" height="1098" alt="image" src="https://github.com/user-attachments/assets/d9100d3d-477a-4f52-8178-9df22c864281" />
<img width="1394" height="306" alt="image" src="https://github.com/user-attachments/assets/8d530f02-2e64-49c7-bcf1-aa2503844b1e" />

```python
import pandas as pd
```

<img width="1336" height="244" alt="image" src="https://github.com/user-attachments/assets/f987fbe9-1bcf-4ffe-a398-f9417afbe2cf" />

```python
df = pd.read_csv("diabetes.csv")
```

<img width="1352" height="328" alt="image" src="https://github.com/user-attachments/assets/ceee80df-bea8-44d8-adfe-279e23fcd304" />

```python
df = pd.read_csv("diabetes.txt", sep="\s")
```

<img width="1334" height="242" alt="image" src="https://github.com/user-attachments/assets/208eca9b-7e4e-4d6b-929a-cefb0aff93a8" />

```python
df = pd.read_excel('diabetes.xlsx')
```
<img width="1416" height="806" alt="image" src="https://github.com/user-attachments/assets/de6cb5e0-c1f0-4a0b-8cae-000df269cf24" />

```python
# Extracting the second sheet since Python uses 0-indexing
df = pd.read_excel('diabetes_multi.xlsx', sheet_name=1)
```

<img width="1402" height="288" alt="image" src="https://github.com/user-attachments/assets/d595ccb7-6522-4f1c-b47c-b66201c4b1e0" />

```python
df = pd.read_json("diabetes.json")
```

<img width="1332" height="318" alt="image" src="https://github.com/user-attachments/assets/f7131d8e-2290-441b-8347-c52f1a7c1bc0" />

```python
import sqlite3

# Establish a connection to an SQLite database
conn = sqlite3.connect("my_database.db")

# Read data from a table
df = pd.read_sql("SELECT * FROM my_table", conn)
```

<img width="1322" height="286" alt="image" src="https://github.com/user-attachments/assets/af96da47-db0c-47b7-9efa-86c0e8b6cc10" />

```python
df = pd.read_json("https://api.example.com/data.json")
```

<img width="1282" height="144" alt="image" src="https://github.com/user-attachments/assets/cc357067-5d3b-4da2-bd6d-bec72a417df5" />

```python
df.to_csv("diabetes_out.csv", index=False)

```

<img width="1142" height="190" alt="image" src="https://github.com/user-attachments/assets/d5e51392-cc3e-40be-ae7e-54ec402d09d1" />

```python
df.to_json("diabetes_out.json")
```
<img width="1298" height="396" alt="image" src="https://github.com/user-attachments/assets/efa516e8-06cd-472d-93aa-8456b88682ba" />

```python
df.to_csv('diabetes_out.txt', header=df.columns, index=None, sep=' ')
```
<img width="1254" height="214" alt="image" src="https://github.com/user-attachments/assets/706a41de-7741-4ea8-8590-cb0edf034f3a" />

```python
df.to_excel("diabetes_out.xlsx", index=False)
```

<img width="1554" height="664" alt="image" src="https://github.com/user-attachments/assets/f8553171-7d16-4544-bc3e-01bd03cb5631" />

```python
df.head()
```

<img width="1450" height="482" alt="image" src="https://github.com/user-attachments/assets/32ae4147-72c3-40e3-b09e-4ab02055e659" />

```python
df.tail(n = 10)
```

<img width="1402" height="616" alt="image" src="https://github.com/user-attachments/assets/bafa4697-9daf-488f-ab4e-176d397701ee" />

<img width="1484" height="256" alt="image" src="https://github.com/user-attachments/assets/8c9b888a-5637-4e0c-b32e-29d9a36352b4" />

```python
df.describe()
```

<img width="1480" height="760" alt="image" src="https://github.com/user-attachments/assets/ae40f4a3-e9cc-4acd-954a-c234e5056f94" />

```python
df.describe(percentiles=[0.3, 0.5, 0.7])
```

<img width="1538" height="530" alt="image" src="https://github.com/user-attachments/assets/a43398ac-a1c4-4512-8e40-c27144b19d76" />
