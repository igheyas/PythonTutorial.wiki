# Source: https://www.w3schools.com/python/pandas/default.asp


## other sources
Source1: https://www.datacamp.com/tutorial/pandas
Source2: https://www.kaggle.com/learn/pandas
#Source3: https://github.com/KeithGalli/complete-pandas-tutorial

[pandas Getting Started](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Getting-Started)

[Pandas Series](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Series)

[Pandas DataFrame](https://github.com/igheyas/PythonTutorial/wiki/Pandas-DataFrame-new)

[Pandas csv-file reading](https://github.com/igheyas/PythonTutorial/wiki/CSV-file-reading-new)

[JSON file reading](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Read-JSON)

[pandas analysing DataFrames](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Analysing-DataFrames)

[pandas cleaning data](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Cleaning-Data-New)

[Pandas cleaning empty cells](https://github.com/igheyas/PythonTutorial/wiki/Pandas-cleaning-Empty-Cells)

[Pandas: cleaning data format](https://github.com/igheyas/PythonTutorial/wiki/pandas-cleaning-data-of-wrong-format)

[Pandas: Fixing Wrong Data](https://github.com/igheyas/PythonTutorial/wiki/Pandas--Fixing-Wrong-Data)

[Pandas: Removing Duplicates](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Removing-Duplicates)

[Pandas: Data Correlation](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Data-Correlation)

[pandas Plotting](https://github.com/igheyas/PythonTutorial/wiki/Pandas-Plotting)

[converting pandas dataframe to numpty](https://github.com/igheyas/PythonTutorial/wiki/convert-dataframe-to-numpy-array)

[pandas data summary](https://github.com/igheyas/PythonTutorial/wiki/pandas-Summary)

[pandas1](https://github.com/igheyas/PythonTutorial/wiki/Pandas1)

<img width="1650" height="956" alt="image" src="https://github.com/user-attachments/assets/ac5e7029-b80f-4575-b633-7890a4689cb3" />

<img width="1668" height="748" alt="image" src="https://github.com/user-attachments/assets/8967bb5e-4b86-4f76-a6bd-f7637ecfb87b" />

<img width="1850" height="908" alt="image" src="https://github.com/user-attachments/assets/224538c2-a274-4f2c-a3a3-728a56e082ba" />
<img width="1978" height="878" alt="image" src="https://github.com/user-attachments/assets/18e3cc1a-3de3-445d-bc02-86e94b3dd0bc" />

<img width="1876" height="716" alt="image" src="https://github.com/user-attachments/assets/e4e914fe-19c2-402f-aa97-c64fe908ebb9" />

vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv
<img width="1320" height="404" alt="image" src="https://github.com/user-attachments/assets/488cf609-c17c-479c-acd2-6fb9e60bd811" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.to_string()) 
```

<img width="2278" height="876" alt="image" src="https://github.com/user-attachments/assets/412f1aba-a4e8-4820-b5f7-a5b640912e7c" />
<img width="1552" height="646" alt="image" src="https://github.com/user-attachments/assets/1038e21f-dc36-4f78-ab63-a0a8a721c663" />

<img width="1168" height="320" alt="image" src="https://github.com/user-attachments/assets/ff997051-3357-46f4-b0a3-4cd75118c863" />
<img width="1016" height="834" alt="image" src="https://github.com/user-attachments/assets/20567e9e-5c46-433b-9500-cd1f52ed72ba" />
<img width="842" height="708" alt="image" src="https://github.com/user-attachments/assets/d25fe83f-6094-4e45-a709-9da4daa5df1b" />
<img width="1032" height="658" alt="image" src="https://github.com/user-attachments/assets/f9fc69e7-e98c-4eee-bbf4-fe0f2b26c34a" />
<img width="1270" height="408" alt="image" src="https://github.com/user-attachments/assets/0a38bea1-e1bf-4197-aa89-be6a496b5957" />
<img width="814" height="718" alt="image" src="https://github.com/user-attachments/assets/550e66a1-f6cc-4400-8d5a-55e0b74e227c" />
<img width="1158" height="798" alt="image" src="https://github.com/user-attachments/assets/8853b906-3829-460a-bdbe-84f552480cc7" />

# Excel file reading

<img width="1438" height="496" alt="image" src="https://github.com/user-attachments/assets/34243237-ecef-4c96-812b-ac03641d4b28" />

```python
import pandas as pd

df = pd.read_excel(r"C:\Users\IAGhe\OneDrive\Desktop\Documents\data\d1.xlsx")

print(df)
```
<img width="1176" height="446" alt="image" src="https://github.com/user-attachments/assets/78347639-8e83-4750-95c1-dcc65be9133b" />
<img width="1128" height="594" alt="image" src="https://github.com/user-attachments/assets/90af850a-13f4-4e20-90fb-c8a94e4d66a6" />


```python
import pandas as pd

df = pd.read_excel("C:\\Users\\IAGhe\\OneDrive\\Desktop\\Documents\\data\\d1.xlsx")

print(df)
```
<img width="1708" height="480" alt="image" src="https://github.com/user-attachments/assets/7d9dc8a2-c051-4a35-8789-a8fe412a8951" />
<img width="608" height="118" alt="image" src="https://github.com/user-attachments/assets/ae654bd3-f3fa-4540-99ab-7d788692d71d" />

```python
import pandas as pd

df = pd.read_excel("C:/Users/IAGhe/OneDrive/Desktop/Documents/data/d1.xlsx")


print(df)

```

<img width="1274" height="478" alt="image" src="https://github.com/user-attachments/assets/aa1a8bc5-5888-4f88-98cc-d8542c1e40d1" />
<img width="1288" height="920" alt="image" src="https://github.com/user-attachments/assets/6f6a31b6-6cfb-4cf3-b5e5-ffe5e8372743" />

To run in google colub, first click to file in google colub:
<img width="1630" height="1008" alt="image" src="https://github.com/user-attachments/assets/22fb3f2a-2961-4dd6-abe6-7d70a4ec4bf4" />
Then select upload:
<img width="1026" height="828" alt="image" src="https://github.com/user-attachments/assets/8a591bee-51a1-498c-9897-7288ad6ada68" />
<img width="1100" height="456" alt="image" src="https://github.com/user-attachments/assets/f69d81c1-b703-45c7-9284-1f36685dbfae" />

<img width="1610" height="1024" alt="image" src="https://github.com/user-attachments/assets/43d3be02-5564-43a5-8def-923ada77587e" />
<img width="1106" height="676" alt="image" src="https://github.com/user-attachments/assets/e3c66d5a-c556-4f27-9ed6-a8aa7a6270a4" />
<img width="1116" height="682" alt="image" src="https://github.com/user-attachments/assets/2f23e3e0-e843-4464-93d3-021d7af1f56b" />
<img width="1118" height="842" alt="image" src="https://github.com/user-attachments/assets/4d5a8909-1d9a-4514-85e6-c77893ea06d8" />
<img width="800" height="1092" alt="image" src="https://github.com/user-attachments/assets/90da1db1-86fc-4903-b7c2-57baef3622a4" />
<img width="1136" height="618" alt="image" src="https://github.com/user-attachments/assets/aa34071b-d7ae-497a-994f-1fab9fb312f8" />
<img width="1042" height="302" alt="image" src="https://github.com/user-attachments/assets/b5849d45-d7f2-4757-a4a3-a1168e87e74a" />

# Pandas: Introduction
<img width="1796" height="1160" alt="image" src="https://github.com/user-attachments/assets/38540682-b0e9-46a4-9ef3-d08a344fe2bf" />
<img width="1846" height="828" alt="image" src="https://github.com/user-attachments/assets/2d9c4e8c-457d-4a9d-b716-a5c5e8c5c102" />

<img width="1722" height="782" alt="image" src="https://github.com/user-attachments/assets/b4ed0193-2b42-4e75-8fe9-a4d8b1b9a1f3" />
<img width="1472" height="546" alt="image" src="https://github.com/user-attachments/assets/ca621adf-4006-48c3-85ca-fa08808d2530" />

```python
import pandas

mydataset = {
  'cars': ["BMW", "Volvo", "Ford"],
  'passings': [3, 7, 2]
}

myvar = pandas.DataFrame(mydataset)

print(myvar)
```
<img width="812" height="582" alt="image" src="https://github.com/user-attachments/assets/e2b02d02-a63f-4cb2-be77-8fb35d701b72" />
<img width="1248" height="830" alt="image" src="https://github.com/user-attachments/assets/ee17adf8-15dc-48d0-a9ce-2a17e33b0827" />

```python
import pandas as pd

mydataset = {
  'cars': ["BMW", "Volvo", "Ford"],
  'passings': [3, 7, 2]
}

myvar = pd.DataFrame(mydataset)

print(myvar)
```

<img width="972" height="588" alt="image" src="https://github.com/user-attachments/assets/b08df669-cfd5-4d78-b40a-23c755e0b8aa" />
<img width="890" height="314" alt="image" src="https://github.com/user-attachments/assets/a37fed71-d881-46b4-b2a5-a8c3c0bfbef3" />

```python
import pandas as pd

print(pd.__version__)
```

<img width="1556" height="292" alt="image" src="https://github.com/user-attachments/assets/1e33398f-d7c3-4bb2-852a-56c041fe7423" />

Source: https://www.w3schools.com/python/pandas/pandas_series.asp

# Pandas Series

<img width="1028" height="676" alt="image" src="https://github.com/user-attachments/assets/a20a7d18-7c17-41dd-a447-ad9c257a1587" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a)

print(myvar)
```
<img width="1600" height="468" alt="image" src="https://github.com/user-attachments/assets/4b86136c-908f-46e7-84dd-1d6575823188" />
<img width="636" height="376" alt="image" src="https://github.com/user-attachments/assets/36042c72-1990-46f9-a0bb-a579b3dea9bd" />

<img width="1580" height="452" alt="image" src="https://github.com/user-attachments/assets/c5127b1e-ba97-4841-ae6c-825d00e9b2c5" />

```python
print(myvar[0])
```
<img width="1656" height="404" alt="image" src="https://github.com/user-attachments/assets/601b6c21-d21d-481c-9362-692f9e8050d4" />

<img width="922" height="582" alt="image" src="https://github.com/user-attachments/assets/387d6b72-903d-4cdf-b7d5-1461207ee010" />

<img width="832" height="376" alt="image" src="https://github.com/user-attachments/assets/12ff7a89-fbe4-4537-b621-3117f5800758" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a, index = ["x", "y", "z"])

print(myvar)
```
<img width="1452" height="442" alt="image" src="https://github.com/user-attachments/assets/a56516af-e12a-4b93-87f4-d1e1bcbf4172" />
<img width="932" height="372" alt="image" src="https://github.com/user-attachments/assets/018cb1bc-2cf3-4605-a1e9-3c59aef6f48c" />

<img width="1220" height="286" alt="image" src="https://github.com/user-attachments/assets/ac7f6f15-42be-4edb-8949-87cf0d5bc061" />

```python
print(myvar["y"])
```
<img width="1832" height="462" alt="image" src="https://github.com/user-attachments/assets/922265cb-67a7-4855-8d7f-03619ce5f285" />

# Key/Velue objects as Series
<img width="1140" height="402" alt="image" src="https://github.com/user-attachments/assets/e34ef1e1-95e7-47d6-b632-becc13a2ec3e" />



```python

import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories)

print(myvar)
```
<img width="1472" height="312" alt="image" src="https://github.com/user-attachments/assets/5fa7e69a-f914-4d9e-bb6a-bd701a166b0c" />
<img width="1814" height="420" alt="image" src="https://github.com/user-attachments/assets/f9ec6824-dfae-467c-8fa1-3649d355bbbb" />

```python
import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories, index = ["day1", "day2"])

print(myvar)
```
<img width="1798" height="432" alt="image" src="https://github.com/user-attachments/assets/220d9c63-c10e-4aa5-af4e-166581b56f04" />

# DataFrames
<img width="1156" height="454" alt="image" src="https://github.com/user-attachments/assets/a4e81ccc-97e9-44c1-9332-6d0823250355" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

myvar = pd.DataFrame(data)

print(myvar)
```
<img width="1670" height="404" alt="image" src="https://github.com/user-attachments/assets/17d472dc-b6c6-4cfa-a63f-710c82b33dd2" />

Source: https://www.w3schools.com/python/pandas/pandas_dataframes.asp

aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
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

# Cleaning data using pandas 
<img width="1312" height="230" alt="image" src="https://github.com/user-attachments/assets/809a4c43-7ed8-40c7-b6b6-a0b781671cc8" />

```python
df2.isnull().sum()
```
<img width="1280" height="540" alt="image" src="https://github.com/user-attachments/assets/87dc0d69-7f79-4e97-8b05-2a390e0f5bd3" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
g=v.isnull().sum()
print(g)
```
<img width="988" height="684" alt="image" src="https://github.com/user-attachments/assets/effe1b60-7935-4494-8672-554954c0ef6e" />
<img width="1712" height="1042" alt="image" src="https://github.com/user-attachments/assets/a9b9868e-51d3-437f-b645-4ac3616b6886" />
<img width="1620" height="594" alt="image" src="https://github.com/user-attachments/assets/d2f506a5-3690-44c1-a389-d0db39842266" />
<img width="1622" height="1014" alt="image" src="https://github.com/user-attachments/assets/f0ee839f-1511-491b-8b51-daa28a9aa1ce" />
<img width="1280" height="576" alt="image" src="https://github.com/user-attachments/assets/602260ce-4d4e-45fd-95ab-00ad4918540d" />
<img width="1446" height="710" alt="image" src="https://github.com/user-attachments/assets/4a18dd07-8882-4936-9168-cdf11e3984a7" />
