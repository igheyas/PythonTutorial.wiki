source: https://www.w3schools.com/python/pandas/pandas_ref_dataframe.asp
# Pandas DataFrame abs() Method


<img width="1462" height="500" alt="image" src="https://github.com/user-attachments/assets/7ce68d88-656e-427e-986d-4c550f3434a4" />

```python
import pandas as pd

data = [[-50, 40, 30], [-1, 2, -2]]
df = pd.DataFrame(data)

print(df.abs())
```
<img width="1632" height="398" alt="image" src="https://github.com/user-attachments/assets/7278eef7-6931-416c-be01-6c07c9af4be0" />
<img width="1630" height="1024" alt="image" src="https://github.com/user-attachments/assets/7da8d093-076d-4487-a717-b9fc9b8fa1f1" />

# Pandas DataFrame add() Method
<img width="1370" height="538" alt="image" src="https://github.com/user-attachments/assets/253efa9b-9a48-4ef6-ab8c-6d7122d0e96b" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.add(15))
```
<img width="1786" height="600" alt="image" src="https://github.com/user-attachments/assets/775ceedf-3c6e-4fb5-abf0-17cd96450852" />
<img width="2034" height="1328" alt="image" src="https://github.com/user-attachments/assets/8654bde4-08cf-4a58-b0ed-d257f6a1e80d" />
<img width="666" height="276" alt="image" src="https://github.com/user-attachments/assets/8ab51eba-b076-421f-8b21-1d1071778d2f" />

# Pandas DataFrame all() Method
<img width="1344" height="508" alt="image" src="https://github.com/user-attachments/assets/05d1b5e5-2986-425b-b65f-920469676eb9" />

```python
import pandas as pd

data = [[True, False, True], [True, True, True]]
df = pd.DataFrame(data)

print(df.all())
```
<img width="1504" height="442" alt="image" src="https://github.com/user-attachments/assets/86f5a187-d0b5-412e-a3c0-0d57757dcfd3" />
<img width="1892" height="814" alt="image" src="https://github.com/user-attachments/assets/e47adf37-6906-4d26-b36d-97d1059c2909" />
<img width="2028" height="1082" alt="image" src="https://github.com/user-attachments/assets/a4d2ea65-3bec-4bed-a5b0-1f9037d63b2d" />

# Pandas DataFrame any() Method
<img width="1346" height="540" alt="image" src="https://github.com/user-attachments/assets/ef420622-903d-44fe-9c36-98881150d3eb" />

```python
import pandas as pd

data = [[True, False, True], [True, False, False]]
df = pd.DataFrame(data)

print(df.any())
```
<img width="1558" height="432" alt="image" src="https://github.com/user-attachments/assets/020b774b-6ba3-48b0-9b47-4e84abf63eb5" />
<img width="1572" height="790" alt="image" src="https://github.com/user-attachments/assets/10ea19e1-8c2c-499e-a4af-9aaa999f1f95" />
<img width="1954" height="834" alt="image" src="https://github.com/user-attachments/assets/582f8b57-6997-4ede-ba7b-8c9e0013376d" />

# Pandas DataFrame append() Method
<img width="1558" height="516" alt="image" src="https://github.com/user-attachments/assets/cbc3a5b7-a56f-4111-a2ac-ad9460f28ea8" />

```python
import pandas as pd

data1 = {
  "age": [16, 14, 10],
  "qualified": [True, True, True]
}
df1 = pd.DataFrame(data1)

data2 = {
  "age": [55, 40],
  "qualified": [True, False]
}
df2 = pd.DataFrame(data2)

newdf = df1.append(df2)

```
<img width="1668" height="612" alt="image" src="https://github.com/user-attachments/assets/ae4ce80b-a997-41a0-b506-650f1c0e4ddf" />
<img width="1658" height="798" alt="image" src="https://github.com/user-attachments/assets/75db6f5c-b161-4ac1-9837-881caa6041a6" />
<img width="2016" height="666" alt="image" src="https://github.com/user-attachments/assets/86c5a76d-869d-4994-abdd-ac5baeffb187" />

# Pandas DataFrame assign() Method

<img width="1434" height="528" alt="image" src="https://github.com/user-attachments/assets/6830817f-b12d-4960-869c-4f7a51aa77a5" />

```python
import pandas as pd

data = {
  "age": [16, 14, 10],
  "qualified": [True, True, True]
}
df = pd.DataFrame(data)

newdf = df.assign(name = ["Emil", "Tobias", "Linus"])
```
<img width="1838" height="624" alt="image" src="https://github.com/user-attachments/assets/ff3ea343-340b-42e3-905b-63fcf92f169f" />
<img width="1742" height="1194" alt="image" src="https://github.com/user-attachments/assets/0569f078-f615-4851-8057-762730a6d6b1" />

# Pandas DataFrame astype() Method

<img width="1426" height="530" alt="image" src="https://github.com/user-attachments/assets/a65fa7b8-266c-478d-9889-f39eb716c05f" />

```python
import pandas as pd

data = {
  "Duration": [50, 40, 45],
  "Pulse": [109, 117, 110],
  "Calories": [409.1, 479.5, 340.8]
}

df = pd.DataFrame(data)

newdf = df.astype('int64')
```
<img width="1822" height="598" alt="image" src="https://github.com/user-attachments/assets/73e73fab-1e27-47b0-b041-b493343714c1" />
<img width="1992" height="1026" alt="image" src="https://github.com/user-attachments/assets/4c69fbb8-d074-4678-85a9-2823691243e5" />
<img width="2002" height="990" alt="image" src="https://github.com/user-attachments/assets/f64fb69c-93d7-4b80-955f-2cb992f050dc" />

# Pandas DataFrame at Property
<img width="1358" height="584" alt="image" src="https://github.com/user-attachments/assets/cfee8c6f-a57e-4f0c-949d-27dd84ba7af7" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)
print(df.at[1, "firstname"])
```
<img width="1070" height="508" alt="image" src="https://github.com/user-attachments/assets/bdaa2aa1-3e45-4ca4-a5e9-deb6d6666236" />

<img width="1292" height="684" alt="image" src="https://github.com/user-attachments/assets/50e732ea-2b6c-49e9-b8ed-5fc5f681812a" />
<img width="1508" height="786" alt="image" src="https://github.com/user-attachments/assets/2c85e536-605e-4b0a-855e-f5293718a420" />

# Pandas DataFrame axes Property

<img width="1424" height="606" alt="image" src="https://github.com/user-attachments/assets/52a037f6-ac28-4b4e-a38d-8a9c14ee2756" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.axis)
```
<img width="1102" height="124" alt="image" src="https://github.com/user-attachments/assets/a87dc94e-6bcf-4630-9735-65d7755ef148" />

<img width="1400" height="670" alt="image" src="https://github.com/user-attachments/assets/7d11b54d-89c6-4dbd-bdfd-4b70e58f22bb" />

# Pandas DataFrame bfill() Method

<img width="1280" height="566" alt="image" src="https://github.com/user-attachments/assets/191a1320-3b9d-4358-be91-50d5ff2ac54c" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.bfill()
```
<img width="2356" height="1230" alt="image" src="https://github.com/user-attachments/assets/067d52c1-0005-4c41-8488-9a70cc594ba4" />
<img width="1934" height="470" alt="image" src="https://github.com/user-attachments/assets/a2d3d698-58de-4694-a4f9-63ffcf15ef90" />
<img width="1892" height="814" alt="image" src="https://github.com/user-attachments/assets/af9a983e-a3eb-4723-b5d9-c3497f1a9ae7" />
<img width="1062" height="242" alt="image" src="https://github.com/user-attachments/assets/aaeaf24f-edfe-4b0b-90a5-20ab49f4007f" />

# Pandas DataFrame bool() Method
<img width="1190" height="454" alt="image" src="https://github.com/user-attachments/assets/457af58e-63f3-4949-ae9c-533b591cb332" />

```python
import pandas as pd

data = {
  "myval": [True]
}

df = pd.DataFrame(data)

print(df.bool())
```
<img width="1462" height="374" alt="image" src="https://github.com/user-attachments/assets/b0fe44f8-9e9e-4569-aeea-095aea9973f5" />

<img width="1890" height="960" alt="image" src="https://github.com/user-attachments/assets/7a35b7d5-4760-4856-a340-7867ad383690" />

# Pandas DataFrame columns Property

<img width="1652" height="672" alt="image" src="https://github.com/user-attachments/assets/dc80c2ea-d6fc-4163-be40-fe154e6a50bf" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.columns)
```
<img width="2278" height="560" alt="image" src="https://github.com/user-attachments/assets/2b34b297-db8d-4dfd-afcf-965ab1758d70" />
<img width="1500" height="830" alt="image" src="https://github.com/user-attachments/assets/d9ff84a4-9104-4eb6-98ba-9620f1bde19f" />

# Pandas DataFrame corr() Method

<img width="1530" height="610" alt="image" src="https://github.com/user-attachments/assets/71f59a6f-e741-4962-95b4-5ebe73e2fa0e" />

```python
import pandas as pd

data = {
  "Duration": [50, 40, 45],
  "Pulse": [109, 117, 110],
  "Calories": [409.1, 479.5, 340.8]
}

df = pd.DataFrame(data)

print(df.corr())
```

<img width="2002" height="608" alt="image" src="https://github.com/user-attachments/assets/fddb1026-539a-4dab-bac6-3fa6191fb0f8" />

<img width="1502" height="558" alt="image" src="https://github.com/user-attachments/assets/e2fa915f-1d5e-4557-859f-d721aac5cab7" />
<img width="1972" height="1168" alt="image" src="https://github.com/user-attachments/assets/a93203c5-93bf-4464-a3ea-729f0e3072d6" />
# Pandas DataFrame count() Method
<img width="1114" height="436" alt="image" src="https://github.com/user-attachments/assets/f9ce9837-52ee-4bf6-a63e-f6f32a7f2232" />

```python
import pandas as pd

data = {
  "Duration": [50, 40, None, None, 90, 20],
  "Pulse": [109, 140, 110, 125, 138, 170]
}

df = pd.DataFrame(data)

print(df.count())
```
<img width="1114" height="578" alt="image" src="https://github.com/user-attachments/assets/104fe36b-5956-4866-91cd-6805d591d0ee" />
<img width="1914" height="508" alt="image" src="https://github.com/user-attachments/assets/ead7ec41-0f0d-4cac-b9eb-6a14fd9cd22a" />

<img width="1930" height="746" alt="image" src="https://github.com/user-attachments/assets/9d5430be-e48a-4bd9-b7e8-6b94d4d0d835" />
<img width="1136" height="364" alt="image" src="https://github.com/user-attachments/assets/752c62ec-f010-419b-bc23-eaf38f76bd65" />

# Pandas DataFrame cov() Method

<img width="1486" height="656" alt="image" src="https://github.com/user-attachments/assets/0c5d8635-1105-4c0b-9318-ab059e3b9674" />

```python
import pandas as pd

data = [[5, 6, 7], [2, 6, 9]]

df = pd.DataFrame(data)

print(df.cov())
```
<img width="1616" height="430" alt="image" src="https://github.com/user-attachments/assets/b9048687-538e-4cc6-b3ca-091988c9907e" />
<img width="1632" height="626" alt="image" src="https://github.com/user-attachments/assets/cbb32e4b-0b27-4300-a344-3c5a6b786c38" />
<img width="1954" height="1008" alt="image" src="https://github.com/user-attachments/assets/5653e26f-df8f-4243-b012-b8cbf8f0b176" />

# Pandas DataFrame copy() Method

<img width="1458" height="440" alt="image" src="https://github.com/user-attachments/assets/0959174b-ca63-4815-98d1-2c2b2fcaceff" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)

#Make a copy:

newdf = df.copy()

print(newdf)
```
<img width="1636" height="650" alt="image" src="https://github.com/user-attachments/assets/ae05b3c1-660b-4aa8-8282-29999a394c1d" />

<img width="1922" height="778" alt="image" src="https://github.com/user-attachments/assets/926cdaf3-fdc8-43d6-a14b-1799de55625e" />
<img width="1860" height="710" alt="image" src="https://github.com/user-attachments/assets/cf721708-87ba-48b5-9712-f94b1a8e50f7" />
<img width="856" height="238" alt="image" src="https://github.com/user-attachments/assets/38ea5753-5ec2-4c97-af7b-c7c47c20bb80" />
