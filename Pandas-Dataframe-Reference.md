[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Reference)

source: https://www.w3schools.com/python/pandas/pandas_ref_dataframe.asp
# Pandas DataFrame abs() Method


<img width="1462" height="500" alt="image" src="https://github.com/user-attachments/assets/7ce68d88-656e-427e-986d-4c550f3434a4" />

```python
import pandas as pd

data = [[-50, 40, 30], [-1, 2, -2]]
df = pd.DataFrame(data)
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

# Pandas DataFrame cumsum() Method

<img width="1456" height="448" alt="image" src="https://github.com/user-attachments/assets/ebe78850-bdf2-4503-9601-b10c8b8ae1f2" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.cumsum())
```
<img width="1514" height="468" alt="image" src="https://github.com/user-attachments/assets/6ad8a01e-ac76-48c7-a3c6-75e84496514f" />

<img width="1914" height="704" alt="image" src="https://github.com/user-attachments/assets/6ba62f16-5727-4b21-be04-b10b2d2b9443" />
<img width="1908" height="858" alt="image" src="https://github.com/user-attachments/assets/f72fe9e6-f7fb-4472-a280-649384466adf" />
<img width="926" height="302" alt="image" src="https://github.com/user-attachments/assets/3b960c2e-de6f-4705-9230-d64cb2f3f838" />

# Pandas DataFrame describe() Method
<img width="1298" height="446" alt="image" src="https://github.com/user-attachments/assets/9445a650-8be2-4965-9228-4acc8e93de2b" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.describe())
```
<img width="1930" height="644" alt="image" src="https://github.com/user-attachments/assets/5de5abd3-ef7f-4d69-838b-cb32768a0fc7" />
<img width="1944" height="938" alt="image" src="https://github.com/user-attachments/assets/a2e77632-167f-4c10-a24b-53821d397938" />
<img width="1902" height="856" alt="image" src="https://github.com/user-attachments/assets/6c02364d-89e9-4157-8595-fca36defc08f" />

# Pandas DataFrame diff() Method

<img width="1244" height="444" alt="image" src="https://github.com/user-attachments/assets/e67237aa-53b9-4e19-beb6-ae4ef933b6d8" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.diff())
```
<img width="1668" height="602" alt="image" src="https://github.com/user-attachments/assets/824971c6-bca5-4df2-bb98-cabedaafd9fc" />
<img width="1578" height="598" alt="image" src="https://github.com/user-attachments/assets/fe6ec28b-cc92-499b-bb44-cf9fa08186dc" />
<img width="1914" height="854" alt="image" src="https://github.com/user-attachments/assets/bd6da2ab-feeb-4bec-a269-bd503480b8ff" />

# Pandas DataFrame div() Method
<img width="1104" height="460" alt="image" src="https://github.com/user-attachments/assets/81e4c93e-815f-4e92-a571-b78ed2a4f017" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.div(10))
```
<img width="1602" height="550" alt="image" src="https://github.com/user-attachments/assets/76aa1612-c9b1-44e7-b033-5a10ab213f08" />
<img width="1952" height="1190" alt="image" src="https://github.com/user-attachments/assets/13cf4a98-2239-4367-8448-ee6a6a3da5df" />
<img width="452" height="188" alt="image" src="https://github.com/user-attachments/assets/1f8bfe48-78d7-451b-8982-fa075ebce553" />

# Pandas DataFrame dot() Method
<img width="1216" height="440" alt="image" src="https://github.com/user-attachments/assets/791286ba-4a1c-4119-acc5-66a68a356dbd" />

```python
import pandas as pd

df1 = pd.DataFrame([[1, 2], [3, 4]])
df2 = pd.DataFrame([[5, 6], [7, 8]])

print(df1.dot(df2))
```
<img width="1494" height="466" alt="image" src="https://github.com/user-attachments/assets/937b665b-bf86-44dc-8573-53900be6cf2f" />

# show the calculation: start
<img width="1510" height="778" alt="image" src="https://github.com/user-attachments/assets/fd9c2834-8b58-4650-8240-403f752351b1" />
<img width="1282" height="756" alt="image" src="https://github.com/user-attachments/assets/b9411d22-f602-44ad-8ed0-1188a16966ea" />
<img width="1268" height="768" alt="image" src="https://github.com/user-attachments/assets/11a3fbdd-55f3-4476-81fc-f269875c4715" />
<img width="1096" height="800" alt="image" src="https://github.com/user-attachments/assets/308050fa-58de-46c3-a876-a73d7a1294a9" />

# Show the calculation: end
<img width="1842" height="1232" alt="image" src="https://github.com/user-attachments/assets/30f0ea38-955e-4cea-8a8c-b6d4a74dfcae" />
<img width="1956" height="780" alt="image" src="https://github.com/user-attachments/assets/340c32fe-dcab-4f9d-954f-f65ee59c23c8" />
<img width="670" height="208" alt="image" src="https://github.com/user-attachments/assets/dc5989fe-9d2b-442d-8a3a-17d76a650868" />

# Pandas DataFrame drop() Method
<img width="1592" height="590" alt="image" src="https://github.com/user-attachments/assets/7b62566d-0834-4e1c-9032-ee48908d3b11" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)

newdf = df.drop("age", axis='columns')

print(newdf)
```
<img width="1816" height="646" alt="image" src="https://github.com/user-attachments/assets/db512a02-0b89-44fa-b74a-09a4e5ced48d" />
<img width="1950" height="822" alt="image" src="https://github.com/user-attachments/assets/c76f6ab7-1608-49c2-a090-e4f49aa07de8" />
<img width="1980" height="1174" alt="image" src="https://github.com/user-attachments/assets/9f872a21-01b6-4efd-acd0-f063dcd18a67" />
<img width="1816" height="312" alt="image" src="https://github.com/user-attachments/assets/c154f0ac-dab5-4849-a137-41c3e134f511" />
<img width="1366" height="248" alt="image" src="https://github.com/user-attachments/assets/e378812f-0336-466f-87ca-d5743b366989" />

# Pandas DataFrame drop_duplicates() Method

<img width="1634" height="782" alt="image" src="https://github.com/user-attachments/assets/e531627c-175a-41e3-bbc1-699e48f373c5" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40],
  "qualified": [True, False, False, False]
}

df = pd.DataFrame(data)

newdf = df.drop_duplicates()
```
<img width="1778" height="708" alt="image" src="https://github.com/user-attachments/assets/bd7f7523-a199-45f6-99ba-8dec1b77ee44" />
<img width="1910" height="958" alt="image" src="https://github.com/user-attachments/assets/63339919-24a1-4fde-a919-f8d52b86e971" />
<img width="1900" height="1084" alt="image" src="https://github.com/user-attachments/assets/b441f93a-443c-41b6-995e-7053b4b54b71" />
<img width="1362" height="312" alt="image" src="https://github.com/user-attachments/assets/7b261aa4-f983-4619-9f17-079d058a3dda" />

# Pandas DataFrame droplevel() Method
<img width="1792" height="602" alt="image" src="https://github.com/user-attachments/assets/a17bf35a-4e1a-48db-88d0-42f00b9cd5b0" />

```python
import pandas as pd

data = {
  "name": ["Bill", "Bob", "Betty"],
  "age": [50, 50, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data).set_index(["name", "age"])

newdf = df.droplevel(0)
```
<img width="1868" height="574" alt="image" src="https://github.com/user-attachments/assets/49b85e5c-ed9d-4823-b0a5-b14f1c4673de" />
<img width="1744" height="970" alt="image" src="https://github.com/user-attachments/assets/1f871254-8383-4fb8-bd5b-fc70963b6794" />
<img width="1894" height="878" alt="image" src="https://github.com/user-attachments/assets/f479ad08-2703-4e14-8cd0-ea8f33f21fd4" />

# Pandas DataFrame dropna() Method

<img width="1784" height="678" alt="image" src="https://github.com/user-attachments/assets/bab2da92-c8b2-4823-97f8-208a20056d7c" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.dropna()
```
<img width="2214" height="972" alt="image" src="https://github.com/user-attachments/assets/06d4915e-574c-482d-a829-b55c969bc653" />
<img width="1912" height="1018" alt="image" src="https://github.com/user-attachments/assets/9be4f1c8-04dc-4822-ba1e-167d2a0cd632" />
<img width="1862" height="896" alt="image" src="https://github.com/user-attachments/assets/852ee5c2-281e-4f2f-9dbb-e1495445e201" />

# Pandas DataFrame dtypes Property
<img width="1724" height="640" alt="image" src="https://github.com/user-attachments/assets/03671d5f-b260-4bb7-89fa-419baa6f7641" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.dtypes)
```

<img width="1718" height="426" alt="image" src="https://github.com/user-attachments/assets/3e2a7a30-a2ac-4702-bb5c-821f5f1ffc9b" />
<img width="1498" height="866" alt="image" src="https://github.com/user-attachments/assets/bfec7efa-ca2f-4a6b-8db6-75dc2206cc37" />

# Pandas DataFrame duplicated() Method
<img width="1874" height="598" alt="image" src="https://github.com/user-attachments/assets/aafbed3b-3515-4daf-a3e4-205b027fa3b2" />

```python
import pandas as pd

data = {
  "name": ["John", "Mary", "John", "Sally", "Mary"],
  "age": [40, 30, 40, 50, 30],
  "city": ["Bergen", "Oslo", "Stavanger", "Oslo", "Oslo"]
}

df = pd.DataFrame(data)

s = df.duplicated()

print(s)
```
<img width="1580" height="876" alt="image" src="https://github.com/user-attachments/assets/7cf4ff7f-662e-4863-a5e7-8487fde61511" />
<img width="1938" height="1200" alt="image" src="https://github.com/user-attachments/assets/cb4bdd25-1b58-4673-ba34-efc5c8a8c359" />
<img width="1874" height="646" alt="image" src="https://github.com/user-attachments/assets/f39197de-2f22-449e-91ba-45085167e71b" />
<img width="1258" height="704" alt="image" src="https://github.com/user-attachments/assets/2410d938-83ba-4c26-9d16-c8407f2b0ed3" />

```python
s = df.duplicated(subset=["name", "age"])

print(s)
```
<img width="1574" height="774" alt="image" src="https://github.com/user-attachments/assets/8e0ce5c1-ab3e-466b-b155-a7527b024cbb" />
<img width="1052" height="262" alt="image" src="https://github.com/user-attachments/assets/99b980c3-bc53-46d2-a391-4643bc6ca90f" />

```python
s = df.duplicated(keep=False)

print(s)
```
<img width="1510" height="742" alt="image" src="https://github.com/user-attachments/assets/821ed403-72dd-46f5-b693-c1845ec48a07" />

# Pandas DataFrame empty Property

<img width="1746" height="604" alt="image" src="https://github.com/user-attachments/assets/5017841f-2401-4e5e-8bb9-313053fa24d4" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.empty)
```
<img width="1760" height="520" alt="image" src="https://github.com/user-attachments/assets/84e1c47e-5725-47af-b4e1-fc7b738fedab" />
<img width="1928" height="842" alt="image" src="https://github.com/user-attachments/assets/3381b6cb-3432-4790-8051-f3464b68222f" />

# Pandas DataFrame eq() Method
<img width="1586" height="602" alt="image" src="https://github.com/user-attachments/assets/c6d344c5-0beb-4f66-bc36-6c86323c7bdd" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.eq(7))
```
<img width="1712" height="310" alt="image" src="https://github.com/user-attachments/assets/5716f069-f04f-4548-b61f-1ac3da63fa95" />
<img width="1896" height="660" alt="image" src="https://github.com/user-attachments/assets/e8bfe466-cb67-4817-b051-6576cd197771" />
<img width="1862" height="734" alt="image" src="https://github.com/user-attachments/assets/8c29c08d-e61d-41c7-b60f-72b06ecba718" />

# Pandas DataFrame equals() Method
<img width="1624" height="612" alt="image" src="https://github.com/user-attachments/assets/1bbf467a-a562-4776-9026-585dcc766ba9" />

```python
import pandas as pd

data1 = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40]
}
df1 = pd.DataFrame(data)

data2 = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40]
}
df2 = pd.DataFrame(data)

print(df1.equals(df2))
```
<img width="1504" height="632" alt="image" src="https://github.com/user-attachments/assets/5a91d3a9-c7c0-42ab-ad64-11b4b17e30f7" />
<img width="1878" height="1044" alt="image" src="https://github.com/user-attachments/assets/cfa6b843-e6e4-4f25-9d17-c946d3084b20" />
<img width="1874" height="986" alt="image" src="https://github.com/user-attachments/assets/86ad0a71-d826-45b5-bf57-de30fe5a7c96" />

# Pandas DataFrame ffill() Method
<img width="1568" height="726" alt="image" src="https://github.com/user-attachments/assets/cc2ce386-0193-497e-9a44-d570d2fbdd0a" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.ffill()
```
<img width="2194" height="1262" alt="image" src="https://github.com/user-attachments/assets/0687d29f-ffab-4609-b5cc-b411503a876b" />
<img width="1842" height="928" alt="image" src="https://github.com/user-attachments/assets/f618ebac-a533-44e4-9b40-a711cf3c77da" />
<img width="1854" height="796" alt="image" src="https://github.com/user-attachments/assets/c553ff9b-ba49-41b0-bf1b-1bc2761fce8f" />

# Pandas DataFrame fillna() Method

<img width="1584" height="680" alt="image" src="https://github.com/user-attachments/assets/61eb4d91-f838-400c-8814-0d28cf93e9e0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.fillna(222222)
```
<img width="2216" height="1082" alt="image" src="https://github.com/user-attachments/assets/a327b047-21d3-4caf-8384-4dc85f9039b5" />
<img width="1836" height="1038" alt="image" src="https://github.com/user-attachments/assets/8c0160db-da41-42b1-82e0-0cbf1138128c" />
<img width="1800" height="1150" alt="image" src="https://github.com/user-attachments/assets/882f9cc2-1172-4685-9402-7655b9b2615c" />
<img width="1824" height="324" alt="image" src="https://github.com/user-attachments/assets/ed997d60-657f-4602-9ae2-a17b05eb93ab" />

# Pandas DataFrame filter() Method
<img width="1598" height="624" alt="image" src="https://github.com/user-attachments/assets/87d157c5-0e25-47b2-9825-2b63ccde109c" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data)

newdf = df.filter(items=["name", "age"])
```
<img width="1712" height="566" alt="image" src="https://github.com/user-attachments/assets/94466356-84b8-4d9c-85c7-96448dc36018" />

<img width="1930" height="928" alt="image" src="https://github.com/user-attachments/assets/f680b5a5-e157-4fee-a46b-1e1279ce2688" />
<img width="1862" height="844" alt="image" src="https://github.com/user-attachments/assets/e4bc2bb3-5b51-400b-937f-1362b8dbb1ee" />

# Pandas DataFrame ge() Method
<img width="1458" height="632" alt="image" src="https://github.com/user-attachments/assets/09ecb207-7e96-41ad-96f9-5a6585bb5415" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.ge(7))
```
<img width="1720" height="538" alt="image" src="https://github.com/user-attachments/assets/5e7a0c2d-07af-4897-badb-184881881f94" />

<img width="1826" height="726" alt="image" src="https://github.com/user-attachments/assets/8eef0eb9-974d-48d2-8512-73a554a19905" />
<img width="1890" height="748" alt="image" src="https://github.com/user-attachments/assets/c37e753d-297e-4c3a-9b9e-d3a2334b5afd" />

# Pandas DataFrame get() Method

<img width="1692" height="698" alt="image" src="https://github.com/user-attachments/assets/6eb4c053-a7db-4141-8964-a8f1051fc3b8" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)
print(df.get("firstname"))
```
<img width="1916" height="712" alt="image" src="https://github.com/user-attachments/assets/3dfa43c8-cd6a-4048-9c7c-b432453217db" />
<img width="1882" height="970" alt="image" src="https://github.com/user-attachments/assets/a4daa427-a822-46b2-beb9-245f749e11b5" />

<img width="1790" height="214" alt="image" src="https://github.com/user-attachments/assets/cc27f42e-3b93-4ab0-8b25-beb6ae6ac12d" />

# Pandas DataFrame groupby() Method

<img width="1702" height="638" alt="image" src="https://github.com/user-attachments/assets/ef936289-e36b-48fe-bd97-407a5fbb3a07" />

```python
import pandas as pd

data = {
  'co2': [95, 90, 99, 104, 105, 94, 99, 104],
  'model': ['Citigo', 'Fabia', 'Fiesta', 'Rapid', 'Focus', 'Mondeo', 'Octavia', 'B-Max'],
  'car': ['Skoda', 'Skoda', 'Ford', 'Skoda', 'Ford', 'Ford', 'Skoda', 'Ford']
}

df = pd.DataFrame(data)

print(df.groupby(["car"]).mean())
```
<img width="1606" height="688" alt="image" src="https://github.com/user-attachments/assets/638ade30-7f5d-48a2-9b7d-68d27a899afb" />
<img width="1832" height="890" alt="image" src="https://github.com/user-attachments/assets/ad306eb4-71f3-4543-917d-6f3a3f0ded0a" />
<img width="1830" height="1090" alt="image" src="https://github.com/user-attachments/assets/30f138d5-b139-4968-bf60-9d3125dee16f" />
<img width="1824" height="166" alt="image" src="https://github.com/user-attachments/assets/2925fe49-2103-48e9-acc3-56d496fd4e2f" />

# Pandas DataFrame gt() Method
<img width="1558" height="662" alt="image" src="https://github.com/user-attachments/assets/306aa997-b4e7-49f7-a50d-b096873899ce" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.gt(7))
```
<img width="1736" height="410" alt="image" src="https://github.com/user-attachments/assets/aa9b805e-2222-4973-8397-16a6eb82ed17" />
<img width="1920" height="640" alt="image" src="https://github.com/user-attachments/assets/40a85a14-a593-431d-83b6-662ae8bb9676" />
<img width="1860" height="694" alt="image" src="https://github.com/user-attachments/assets/09486327-4efd-47f4-9979-a4d0570af9ee" />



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

# Pandas DataFrame cumsum() Method

<img width="1456" height="448" alt="image" src="https://github.com/user-attachments/assets/ebe78850-bdf2-4503-9601-b10c8b8ae1f2" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.cumsum())
```
<img width="1514" height="468" alt="image" src="https://github.com/user-attachments/assets/6ad8a01e-ac76-48c7-a3c6-75e84496514f" />

<img width="1914" height="704" alt="image" src="https://github.com/user-attachments/assets/6ba62f16-5727-4b21-be04-b10b2d2b9443" />
<img width="1908" height="858" alt="image" src="https://github.com/user-attachments/assets/f72fe9e6-f7fb-4472-a280-649384466adf" />
<img width="926" height="302" alt="image" src="https://github.com/user-attachments/assets/3b960c2e-de6f-4705-9230-d64cb2f3f838" />

# Pandas DataFrame describe() Method
<img width="1298" height="446" alt="image" src="https://github.com/user-attachments/assets/9445a650-8be2-4965-9228-4acc8e93de2b" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.describe())
```
<img width="1930" height="644" alt="image" src="https://github.com/user-attachments/assets/5de5abd3-ef7f-4d69-838b-cb32768a0fc7" />
<img width="1944" height="938" alt="image" src="https://github.com/user-attachments/assets/a2e77632-167f-4c10-a24b-53821d397938" />
<img width="1902" height="856" alt="image" src="https://github.com/user-attachments/assets/6c02364d-89e9-4157-8595-fca36defc08f" />

# Pandas DataFrame diff() Method

<img width="1244" height="444" alt="image" src="https://github.com/user-attachments/assets/e67237aa-53b9-4e19-beb6-ae4ef933b6d8" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.diff())
```
<img width="1668" height="602" alt="image" src="https://github.com/user-attachments/assets/824971c6-bca5-4df2-bb98-cabedaafd9fc" />
<img width="1578" height="598" alt="image" src="https://github.com/user-attachments/assets/fe6ec28b-cc92-499b-bb44-cf9fa08186dc" />
<img width="1914" height="854" alt="image" src="https://github.com/user-attachments/assets/bd6da2ab-feeb-4bec-a269-bd503480b8ff" />

# Pandas DataFrame div() Method
<img width="1104" height="460" alt="image" src="https://github.com/user-attachments/assets/81e4c93e-815f-4e92-a571-b78ed2a4f017" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.div(10))
```
<img width="1602" height="550" alt="image" src="https://github.com/user-attachments/assets/76aa1612-c9b1-44e7-b033-5a10ab213f08" />
<img width="1952" height="1190" alt="image" src="https://github.com/user-attachments/assets/13cf4a98-2239-4367-8448-ee6a6a3da5df" />
<img width="452" height="188" alt="image" src="https://github.com/user-attachments/assets/1f8bfe48-78d7-451b-8982-fa075ebce553" />

# Pandas DataFrame dot() Method
<img width="1216" height="440" alt="image" src="https://github.com/user-attachments/assets/791286ba-4a1c-4119-acc5-66a68a356dbd" />

```python
import pandas as pd

df1 = pd.DataFrame([[1, 2], [3, 4]])
df2 = pd.DataFrame([[5, 6], [7, 8]])

print(df1.dot(df2))
```
<img width="1494" height="466" alt="image" src="https://github.com/user-attachments/assets/937b665b-bf86-44dc-8573-53900be6cf2f" />

# show the calculation: start
<img width="1510" height="778" alt="image" src="https://github.com/user-attachments/assets/fd9c2834-8b58-4650-8240-403f752351b1" />
<img width="1282" height="756" alt="image" src="https://github.com/user-attachments/assets/b9411d22-f602-44ad-8ed0-1188a16966ea" />
<img width="1268" height="768" alt="image" src="https://github.com/user-attachments/assets/11a3fbdd-55f3-4476-81fc-f269875c4715" />
<img width="1096" height="800" alt="image" src="https://github.com/user-attachments/assets/308050fa-58de-46c3-a876-a73d7a1294a9" />

# Show the calculation: end
<img width="1842" height="1232" alt="image" src="https://github.com/user-attachments/assets/30f0ea38-955e-4cea-8a8c-b6d4a74dfcae" />
<img width="1956" height="780" alt="image" src="https://github.com/user-attachments/assets/340c32fe-dcab-4f9d-954f-f65ee59c23c8" />
<img width="670" height="208" alt="image" src="https://github.com/user-attachments/assets/dc5989fe-9d2b-442d-8a3a-17d76a650868" />

# Pandas DataFrame drop() Method
<img width="1592" height="590" alt="image" src="https://github.com/user-attachments/assets/7b62566d-0834-4e1c-9032-ee48908d3b11" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)

newdf = df.drop("age", axis='columns')

print(newdf)
```
<img width="1816" height="646" alt="image" src="https://github.com/user-attachments/assets/db512a02-0b89-44fa-b74a-09a4e5ced48d" />
<img width="1950" height="822" alt="image" src="https://github.com/user-attachments/assets/c76f6ab7-1608-49c2-a090-e4f49aa07de8" />
<img width="1980" height="1174" alt="image" src="https://github.com/user-attachments/assets/9f872a21-01b6-4efd-acd0-f063dcd18a67" />
<img width="1816" height="312" alt="image" src="https://github.com/user-attachments/assets/c154f0ac-dab5-4849-a137-41c3e134f511" />
<img width="1366" height="248" alt="image" src="https://github.com/user-attachments/assets/e378812f-0336-466f-87ca-d5743b366989" />

# Pandas DataFrame drop_duplicates() Method

<img width="1634" height="782" alt="image" src="https://github.com/user-attachments/assets/e531627c-175a-41e3-bbc1-699e48f373c5" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40],
  "qualified": [True, False, False, False]
}

df = pd.DataFrame(data)

newdf = df.drop_duplicates()
```
<img width="1778" height="708" alt="image" src="https://github.com/user-attachments/assets/bd7f7523-a199-45f6-99ba-8dec1b77ee44" />
<img width="1910" height="958" alt="image" src="https://github.com/user-attachments/assets/63339919-24a1-4fde-a919-f8d52b86e971" />
<img width="1900" height="1084" alt="image" src="https://github.com/user-attachments/assets/b441f93a-443c-41b6-995e-7053b4b54b71" />
<img width="1362" height="312" alt="image" src="https://github.com/user-attachments/assets/7b261aa4-f983-4619-9f17-079d058a3dda" />

# Pandas DataFrame droplevel() Method
<img width="1792" height="602" alt="image" src="https://github.com/user-attachments/assets/a17bf35a-4e1a-48db-88d0-42f00b9cd5b0" />

```python
import pandas as pd

data = {
  "name": ["Bill", "Bob", "Betty"],
  "age": [50, 50, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data).set_index(["name", "age"])

newdf = df.droplevel(0)
```
<img width="1868" height="574" alt="image" src="https://github.com/user-attachments/assets/49b85e5c-ed9d-4823-b0a5-b14f1c4673de" />
<img width="1744" height="970" alt="image" src="https://github.com/user-attachments/assets/1f871254-8383-4fb8-bd5b-fc70963b6794" />
<img width="1894" height="878" alt="image" src="https://github.com/user-attachments/assets/f479ad08-2703-4e14-8cd0-ea8f33f21fd4" />

# Pandas DataFrame dropna() Method

<img width="1784" height="678" alt="image" src="https://github.com/user-attachments/assets/bab2da92-c8b2-4823-97f8-208a20056d7c" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.dropna()
```
<img width="2214" height="972" alt="image" src="https://github.com/user-attachments/assets/06d4915e-574c-482d-a829-b55c969bc653" />
<img width="1912" height="1018" alt="image" src="https://github.com/user-attachments/assets/9be4f1c8-04dc-4822-ba1e-167d2a0cd632" />
<img width="1862" height="896" alt="image" src="https://github.com/user-attachments/assets/852ee5c2-281e-4f2f-9dbb-e1495445e201" />

# Pandas DataFrame dtypes Property
<img width="1724" height="640" alt="image" src="https://github.com/user-attachments/assets/03671d5f-b260-4bb7-89fa-419baa6f7641" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.dtypes)
```

<img width="1718" height="426" alt="image" src="https://github.com/user-attachments/assets/3e2a7a30-a2ac-4702-bb5c-821f5f1ffc9b" />
<img width="1498" height="866" alt="image" src="https://github.com/user-attachments/assets/bfec7efa-ca2f-4a6b-8db6-75dc2206cc37" />

# Pandas DataFrame duplicated() Method
<img width="1874" height="598" alt="image" src="https://github.com/user-attachments/assets/aafbed3b-3515-4daf-a3e4-205b027fa3b2" />

```python
import pandas as pd

data = {
  "name": ["John", "Mary", "John", "Sally", "Mary"],
  "age": [40, 30, 40, 50, 30],
  "city": ["Bergen", "Oslo", "Stavanger", "Oslo", "Oslo"]
}

df = pd.DataFrame(data)

s = df.duplicated()

print(s)
```
<img width="1580" height="876" alt="image" src="https://github.com/user-attachments/assets/7cf4ff7f-662e-4863-a5e7-8487fde61511" />
<img width="1938" height="1200" alt="image" src="https://github.com/user-attachments/assets/cb4bdd25-1b58-4673-ba34-efc5c8a8c359" />
<img width="1874" height="646" alt="image" src="https://github.com/user-attachments/assets/f39197de-2f22-449e-91ba-45085167e71b" />
<img width="1258" height="704" alt="image" src="https://github.com/user-attachments/assets/2410d938-83ba-4c26-9d16-c8407f2b0ed3" />

```python
s = df.duplicated(subset=["name", "age"])

print(s)
```
<img width="1574" height="774" alt="image" src="https://github.com/user-attachments/assets/8e0ce5c1-ab3e-466b-b155-a7527b024cbb" />
<img width="1052" height="262" alt="image" src="https://github.com/user-attachments/assets/99b980c3-bc53-46d2-a391-4643bc6ca90f" />

```python
s = df.duplicated(keep=False)

print(s)
```
<img width="1510" height="742" alt="image" src="https://github.com/user-attachments/assets/821ed403-72dd-46f5-b693-c1845ec48a07" />

# Pandas DataFrame empty Property

<img width="1746" height="604" alt="image" src="https://github.com/user-attachments/assets/5017841f-2401-4e5e-8bb9-313053fa24d4" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.empty)
```
<img width="1760" height="520" alt="image" src="https://github.com/user-attachments/assets/84e1c47e-5725-47af-b4e1-fc7b738fedab" />
<img width="1928" height="842" alt="image" src="https://github.com/user-attachments/assets/3381b6cb-3432-4790-8051-f3464b68222f" />

# Pandas DataFrame eq() Method
<img width="1586" height="602" alt="image" src="https://github.com/user-attachments/assets/c6d344c5-0beb-4f66-bc36-6c86323c7bdd" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.eq(7))
```
<img width="1712" height="310" alt="image" src="https://github.com/user-attachments/assets/5716f069-f04f-4548-b61f-1ac3da63fa95" />
<img width="1896" height="660" alt="image" src="https://github.com/user-attachments/assets/e8bfe466-cb67-4817-b051-6576cd197771" />
<img width="1862" height="734" alt="image" src="https://github.com/user-attachments/assets/8c29c08d-e61d-41c7-b60f-72b06ecba718" />

# Pandas DataFrame equals() Method
<img width="1624" height="612" alt="image" src="https://github.com/user-attachments/assets/1bbf467a-a562-4776-9026-585dcc766ba9" />

```python
import pandas as pd

data1 = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40]
}
df1 = pd.DataFrame(data)

data2 = {
  "name": ["Sally", "Mary", "John", "Mary"],
  "age": [50, 40, 30, 40]
}
df2 = pd.DataFrame(data)

print(df1.equals(df2))
```
<img width="1504" height="632" alt="image" src="https://github.com/user-attachments/assets/5a91d3a9-c7c0-42ab-ad64-11b4b17e30f7" />
<img width="1878" height="1044" alt="image" src="https://github.com/user-attachments/assets/cfa6b843-e6e4-4f25-9d17-c946d3084b20" />
<img width="1874" height="986" alt="image" src="https://github.com/user-attachments/assets/86ad0a71-d826-45b5-bf57-de30fe5a7c96" />

# Pandas DataFrame ffill() Method
<img width="1568" height="726" alt="image" src="https://github.com/user-attachments/assets/cc2ce386-0193-497e-9a44-d570d2fbdd0a" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.ffill()
```
<img width="2194" height="1262" alt="image" src="https://github.com/user-attachments/assets/0687d29f-ffab-4609-b5cc-b411503a876b" />
<img width="1842" height="928" alt="image" src="https://github.com/user-attachments/assets/f618ebac-a533-44e4-9b40-a711cf3c77da" />
<img width="1854" height="796" alt="image" src="https://github.com/user-attachments/assets/c553ff9b-ba49-41b0-bf1b-1bc2761fce8f" />

# Pandas DataFrame fillna() Method

<img width="1584" height="680" alt="image" src="https://github.com/user-attachments/assets/61eb4d91-f838-400c-8814-0d28cf93e9e0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.fillna(222222)
```
<img width="2216" height="1082" alt="image" src="https://github.com/user-attachments/assets/a327b047-21d3-4caf-8384-4dc85f9039b5" />
<img width="1836" height="1038" alt="image" src="https://github.com/user-attachments/assets/8c0160db-da41-42b1-82e0-0cbf1138128c" />
<img width="1800" height="1150" alt="image" src="https://github.com/user-attachments/assets/882f9cc2-1172-4685-9402-7655b9b2615c" />
<img width="1824" height="324" alt="image" src="https://github.com/user-attachments/assets/ed997d60-657f-4602-9ae2-a17b05eb93ab" />

# Pandas DataFrame filter() Method
<img width="1598" height="624" alt="image" src="https://github.com/user-attachments/assets/87d157c5-0e25-47b2-9825-2b63ccde109c" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data)

newdf = df.filter(items=["name", "age"])
```
<img width="1712" height="566" alt="image" src="https://github.com/user-attachments/assets/94466356-84b8-4d9c-85c7-96448dc36018" />

<img width="1930" height="928" alt="image" src="https://github.com/user-attachments/assets/f680b5a5-e157-4fee-a46b-1e1279ce2688" />
<img width="1862" height="844" alt="image" src="https://github.com/user-attachments/assets/e4bc2bb3-5b51-400b-937f-1362b8dbb1ee" />

# Pandas DataFrame ge() Method
<img width="1458" height="632" alt="image" src="https://github.com/user-attachments/assets/09ecb207-7e96-41ad-96f9-5a6585bb5415" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.ge(7))
```
<img width="1720" height="538" alt="image" src="https://github.com/user-attachments/assets/5e7a0c2d-07af-4897-badb-184881881f94" />

<img width="1826" height="726" alt="image" src="https://github.com/user-attachments/assets/8eef0eb9-974d-48d2-8512-73a554a19905" />
<img width="1890" height="748" alt="image" src="https://github.com/user-attachments/assets/c37e753d-297e-4c3a-9b9e-d3a2334b5afd" />

# Pandas DataFrame get() Method

<img width="1692" height="698" alt="image" src="https://github.com/user-attachments/assets/6eb4c053-a7db-4141-8964-a8f1051fc3b8" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)
print(df.get("firstname"))
```
<img width="1916" height="712" alt="image" src="https://github.com/user-attachments/assets/3dfa43c8-cd6a-4048-9c7c-b432453217db" />
<img width="1882" height="970" alt="image" src="https://github.com/user-attachments/assets/a4daa427-a822-46b2-beb9-245f749e11b5" />

<img width="1790" height="214" alt="image" src="https://github.com/user-attachments/assets/cc27f42e-3b93-4ab0-8b25-beb6ae6ac12d" />

# Pandas DataFrame groupby() Method

<img width="1702" height="638" alt="image" src="https://github.com/user-attachments/assets/ef936289-e36b-48fe-bd97-407a5fbb3a07" />

```python
import pandas as pd

data = {
  'co2': [95, 90, 99, 104, 105, 94, 99, 104],
  'model': ['Citigo', 'Fabia', 'Fiesta', 'Rapid', 'Focus', 'Mondeo', 'Octavia', 'B-Max'],
  'car': ['Skoda', 'Skoda', 'Ford', 'Skoda', 'Ford', 'Ford', 'Skoda', 'Ford']
}

df = pd.DataFrame(data)

print(df.groupby(["car"]).mean())
```
<img width="1606" height="688" alt="image" src="https://github.com/user-attachments/assets/638ade30-7f5d-48a2-9b7d-68d27a899afb" />
<img width="1832" height="890" alt="image" src="https://github.com/user-attachments/assets/ad306eb4-71f3-4543-917d-6f3a3f0ded0a" />
<img width="1830" height="1090" alt="image" src="https://github.com/user-attachments/assets/30f138d5-b139-4968-bf60-9d3125dee16f" />
<img width="1824" height="166" alt="image" src="https://github.com/user-attachments/assets/2925fe49-2103-48e9-acc3-56d496fd4e2f" />

# Pandas DataFrame gt() Method
<img width="1558" height="662" alt="image" src="https://github.com/user-attachments/assets/306aa997-b4e7-49f7-a50d-b096873899ce" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.gt(7))
```
<img width="1736" height="410" alt="image" src="https://github.com/user-attachments/assets/aa9b805e-2222-4973-8397-16a6eb82ed17" />
<img width="1920" height="640" alt="image" src="https://github.com/user-attachments/assets/40a85a14-a593-431d-83b6-662ae8bb9676" />
<img width="1860" height="694" alt="image" src="https://github.com/user-attachments/assets/09486327-4efd-47f4-9979-a4d0570af9ee" />

# Pandas DataFrame head() Method

<img width="1614" height="690" alt="image" src="https://github.com/user-attachments/assets/43d49958-109e-4fe5-afb1-7471b08a88c0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.head())
```
<img width="1982" height="616" alt="image" src="https://github.com/user-attachments/assets/7520213a-66db-4665-af44-fc2223609a49" />
<img width="1822" height="934" alt="image" src="https://github.com/user-attachments/assets/c1879c2a-0ef6-4afc-88f7-8e3e69157296" />
<img width="1558" height="358" alt="image" src="https://github.com/user-attachments/assets/8d50973f-c982-4d14-9f61-55e3989f501b" />

# Pandas DataFrame iat Property
<img width="1350" height="598" alt="image" src="https://github.com/user-attachments/assets/323ac8a8-d872-4bde-a315-315e1d456e40" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)
print(df.iat[2, 1])
```
<img width="1538" height="530" alt="image" src="https://github.com/user-attachments/assets/b0a8b9d9-05b9-4a59-b64f-20eabb48d8e0" />

<img width="1530" height="870" alt="image" src="https://github.com/user-attachments/assets/54156140-ba3d-4885-8662-9eebbadb55ed" />
<img width="1458" height="512" alt="image" src="https://github.com/user-attachments/assets/6dea63c0-6bbb-4bc0-8ad3-46c01d5e6c35" />

# Pandas DataFrame idxmax() Method

<img width="1692" height="654" alt="image" src="https://github.com/user-attachments/assets/76738e76-6a3d-4cb3-9266-020dbaf2b19d" />

```python
import pandas as pd

data = {
  "sales": [23, 34, 56],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

print(df.idxmax())

```
<img width="1574" height="590" alt="image" src="https://github.com/user-attachments/assets/4d036d92-ce84-464f-9fbe-214f876ec56c" />

<img width="1922" height="1018" alt="image" src="https://github.com/user-attachments/assets/9f0c0b20-e9f0-4252-9b70-b849541e6d73" />

<img width="1890" height="546" alt="image" src="https://github.com/user-attachments/assets/d6ecdef1-b7fe-4c21-9641-f85617d37aad" />

# Pandas DataFrame idxmin() Method
<img width="1868" height="612" alt="image" src="https://github.com/user-attachments/assets/c58c0a4f-eb3b-442c-8829-6fb06f2c9811" />

```python
import pandas as pd

data = {
  "sales": [23, 34, 56],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

print(df.idxmin())
```
<img width="1494" height="570" alt="image" src="https://github.com/user-attachments/assets/44744c62-78b4-452f-bcdd-5b3e6a7df64b" />
<img width="1846" height="1026" alt="image" src="https://github.com/user-attachments/assets/96db6de7-5494-4d0c-a7fc-34db22ae4b0a" />
<img width="1822" height="556" alt="image" src="https://github.com/user-attachments/assets/cd052130-8f4e-439b-9923-01b5416886b8" />

# Pandas DataFrame iloc Property

<img width="1576" height="632" alt="image" src="https://github.com/user-attachments/assets/2acb3e61-4d6c-483b-839e-5d4568b2c99e" />

```python
import pandas as pd

data = [[50, True], [40, False], [30, False]]

df = pd.DataFrame(data)

print(df.iloc[1, 0])
```
<img width="1368" height="470" alt="image" src="https://github.com/user-attachments/assets/27f1cddd-e208-475f-b66b-39b2a8b29db5" />
<img width="1900" height="1226" alt="image" src="https://github.com/user-attachments/assets/f7db6398-57d8-4138-adfc-5c6c462dc993" />
<img width="1804" height="818" alt="image" src="https://github.com/user-attachments/assets/a3020116-249a-4c4a-806c-3612f3d0a31a" />
<img width="1470" height="552" alt="image" src="https://github.com/user-attachments/assets/fe81b94d-bb3d-4906-9944-65f164136336" />

# Pandas DataFrame index Property
<img width="1608" height="638" alt="image" src="https://github.com/user-attachments/assets/e65227ec-1f87-4f0a-b85d-668158a580c2" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.index)
```
<img width="2040" height="506" alt="image" src="https://github.com/user-attachments/assets/8abc4b86-3300-4681-a6f4-1486a5855f3a" />

<img width="1864" height="752" alt="image" src="https://github.com/user-attachments/assets/4494be7c-d1ff-4ed4-bc40-e3844c9e6004" />
<img width="1314" height="450" alt="image" src="https://github.com/user-attachments/assets/f8bf9084-76b3-4bad-a665-e5d9fcf5ad00" />

# Pandas DataFrame infer_objects() Method

<img width="1866" height="592" alt="image" src="https://github.com/user-attachments/assets/f3993764-1916-4bf4-8fdc-7a070962fd01" />

```python
import pandas as pd

data = {
  "age": ["fifty", 40, 30],
  "qualified": ["No", True, False]
}

df = pd.DataFrame(data)

print("Original DataFrame:")
print(df)
print("Original dtypes:")
print(df.dtypes)

#Remove the first row in both colums:

df = df.iloc[1:]

print("New DataFrame:")
print(df)

newdf = df.infer_objects()

print("New dtypes:")
print(newdf.dtypes)
```
<img width="1994" height="1186" alt="image" src="https://github.com/user-attachments/assets/8cc7e698-496e-4c10-a0f9-86af0e03aa04" />
<img width="1860" height="944" alt="image" src="https://github.com/user-attachments/assets/5e7a8b4e-f305-4618-b6e7-9e50f729d9cb" />
<img width="846" height="242" alt="image" src="https://github.com/user-attachments/assets/78a22aff-30e8-4710-9235-aaf84360d254" />

# Pandas DataFrame info() Method
<img width="1568" height="572" alt="image" src="https://github.com/user-attachments/assets/738b4227-0993-4266-8afe-acbb8549bc69" />
<img width="1980" height="796" alt="image" src="https://github.com/user-attachments/assets/0778a3f8-068b-4a24-bcfb-436b95b53106" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

df.info()
```
<img width="2046" height="866" alt="image" src="https://github.com/user-attachments/assets/977356b9-d2e4-49ab-8028-b730a7cf8800" />
<img width="1842" height="1022" alt="image" src="https://github.com/user-attachments/assets/41409e90-3f7e-42c8-abc6-26500286d24e" />
<img width="1894" height="1080" alt="image" src="https://github.com/user-attachments/assets/65f2e66f-4e50-4996-a90c-7c6fcc878948" />
<img width="1390" height="354" alt="image" src="https://github.com/user-attachments/assets/55b04fed-2fcf-4b69-9436-f02286e40e0c" />

# Pandas DataFrame insert() Method
<img width="1204" height="442" alt="image" src="https://github.com/user-attachments/assets/cca440a0-3188-478f-ab9e-5f982041eeb4" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)

df.insert(1, "age", [50, 40, 30])

print(df)
```
<img width="1674" height="592" alt="image" src="https://github.com/user-attachments/assets/bb3aa330-db86-41fc-b5fc-1ac5386fb776" />
<img width="1808" height="940" alt="image" src="https://github.com/user-attachments/assets/005fb21f-e227-4883-9e6a-c5eee0e8592d" />
<img width="724" height="200" alt="image" src="https://github.com/user-attachments/assets/f191b6ae-fba6-417a-815b-6b843ef8c989" />

# Pandas DataFrame interpolate() Method
<img width="1718" height="582" alt="image" src="https://github.com/user-attachments/assets/2f5ece22-0e25-4299-9e61-3f9db6aa9214" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.interpolate(method='linear')
```
<img width="2382" height="1398" alt="image" src="https://github.com/user-attachments/assets/2373153a-fab9-46e5-98c9-37032b5064cd" />
<img width="1650" height="640" alt="image" src="https://github.com/user-attachments/assets/8da3fa7f-4316-4ed2-92c2-67a5f02260b9" />
<img width="1884" height="974" alt="image" src="https://github.com/user-attachments/assets/47056d1c-7ba2-4ea5-ae6f-004ad6deac53" />
<img width="1852" height="868" alt="image" src="https://github.com/user-attachments/assets/dc759630-4aaf-4e39-8054-259f65008ec5" />
<img width="1008" height="220" alt="image" src="https://github.com/user-attachments/assets/6268e63c-e9bc-48a7-bf42-478c9139258b" />

# Pandas DataFrame isin() Method
<img width="1262" height="444" alt="image" src="https://github.com/user-attachments/assets/948e9a91-1552-4e1c-ba4c-5f5298a4b49a" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

print(df.isin([50, 40]))
```
<img width="1558" height="546" alt="image" src="https://github.com/user-attachments/assets/8c294f79-888d-477d-94e8-378c3a00a096" />
<img width="1886" height="730" alt="image" src="https://github.com/user-attachments/assets/c2c1900c-a5f1-4d93-a8e2-0d68e5748771" />
<img width="1906" height="900" alt="image" src="https://github.com/user-attachments/assets/535afaa7-343f-4d77-bbaf-75e67d0cb72a" />
<img width="1100" height="250" alt="image" src="https://github.com/user-attachments/assets/ab3c4036-7281-4e2a-a1c6-26efb5f8f79c" />

# Pandas DataFrame isna() Method

<img width="1202" height="534" alt="image" src="https://github.com/user-attachments/assets/50c30069-3250-4c72-9ce7-fc178c3f17ca" />

```python
import pandas as pd

df = pd.read_csv('data.csv'
)

newdf = df.isna()
```
<img width="2396" height="1442" alt="image" src="https://github.com/user-attachments/assets/243feece-1929-4914-9315-5f4b35c56c7d" />
<img width="1904" height="914" alt="image" src="https://github.com/user-attachments/assets/1793c1b6-64ee-4360-b391-5c2674442949" />

# Pandas DataFrame isnull() Method
<img width="1174" height="520" alt="image" src="https://github.com/user-attachments/assets/98fe5957-2ada-4835-9413-8db0f31fc50b" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.isnull()
```
<img width="2104" height="1376" alt="image" src="https://github.com/user-attachments/assets/65a0c783-3b71-4ec3-a18c-f2239f421584" />

<img width="1764" height="884" alt="image" src="https://github.com/user-attachments/assets/22fc7b09-8235-412b-95c1-32c17e409ca3" />

# Pandas DataFrame items() Method

<img width="1262" height="444" alt="image" src="https://github.com/user-attachments/assets/9e38e607-d4dd-4edd-89c1-adf907572820" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

for x, y in df.items():
  print(x)
  print(y)
```
<img width="1916" height="742" alt="image" src="https://github.com/user-attachments/assets/2bd1d811-8407-43c7-aac2-dd0dc5753b77" />
<img width="1876" height="1154" alt="image" src="https://github.com/user-attachments/assets/e7a705b4-d104-488d-a71a-ad20490abe0c" />
<img width="1588" height="228" alt="image" src="https://github.com/user-attachments/assets/3f1cc3e0-1ecc-438f-9a3a-76c0444acfe1" />

# Pandas DataFrame iteritems() Method

<img width="1310" height="462" alt="image" src="https://github.com/user-attachments/assets/857f0d21-d091-4d22-bad9-3a2bb255601f" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

for x, y in df.iteritems():
  print(x)
  print(y)
```
<img width="1762" height="716" alt="image" src="https://github.com/user-attachments/assets/c6b2663d-59d2-4951-bf0e-5299963ca1d9" />
<img width="1576" height="1096" alt="image" src="https://github.com/user-attachments/assets/a6515e0a-64a0-4e3c-8e22-75ddb47a18f9" />
<img width="1462" height="196" alt="image" src="https://github.com/user-attachments/assets/e69e7cdb-5f76-477c-a45e-0262c5c21ca1" />

# Pandas DataFrame iterrows() Method

<img width="1572" height="458" alt="image" src="https://github.com/user-attachments/assets/0bd8a04c-db04-4a8e-a789-d5710656afc9" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

for index, row in df.iterrows():
  print(row["firstname"])
```
<img width="1668" height="596" alt="image" src="https://github.com/user-attachments/assets/35030e29-34ec-4ee4-a950-971a7a6cc4b3" />
<img width="1330" height="642" alt="image" src="https://github.com/user-attachments/assets/be7786b7-ae6c-4d60-a618-899e45e10a6b" />
<img width="958" height="752" alt="image" src="https://github.com/user-attachments/assets/26f617d8-0c80-4afc-a918-96c952496a69" />
<img width="1698" height="932" alt="image" src="https://github.com/user-attachments/assets/95374ab9-b8c3-45c5-bb82-58ad4e4435af" />

# Pandas DataFrame itertuples() Method
<img width="1466" height="442" alt="image" src="https://github.com/user-attachments/assets/e876c312-e173-412b-997a-844c963d5829" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

for row in df.itertuples():
  print(row)
```
<img width="1984" height="596" alt="image" src="https://github.com/user-attachments/assets/0837156b-c280-43a2-bd74-1e827e6aa843" />
<img width="1622" height="920" alt="image" src="https://github.com/user-attachments/assets/af798812-d3b0-415b-bbea-f8ef6dc6ea97" />

# Pandas DataFrame join() Method
<img width="1264" height="458" alt="image" src="https://github.com/user-attachments/assets/9296d22b-fc9b-4d98-a01d-62f8a3b6550a" />

```python
import pandas as pd

data1 = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

data2 = {
  "qualified": [True, False, False]
}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

newdf = df1.join(df2)
```
<img width="1698" height="678" alt="image" src="https://github.com/user-attachments/assets/bf9d3f48-8aad-4ba2-a4c2-364d285b8681" />
<img width="1488" height="666" alt="image" src="https://github.com/user-attachments/assets/6b2e970c-542b-4e28-89d7-429219f41766" />
<img width="1884" height="714" alt="image" src="https://github.com/user-attachments/assets/7097463a-6e9e-4959-927b-6f6483a1e779" />
<img width="922" height="302" alt="image" src="https://github.com/user-attachments/assets/2e245316-eb1e-44c3-ab45-f2b9c7f17924" />

# Pandas DataFrame last() Method
<img width="1542" height="456" alt="image" src="https://github.com/user-attachments/assets/5da14832-84f2-4d36-a9fd-91b7ac084239" />

```python
import pandas as pd

jan = pd.date_range(start='2021-01-01', end='2021-01-31')

data = {
  "registered": [5, 4, 3, 4, 3, 5, 1, 6, 1, 9, 5, 3, 7, 2, 8, 4, 4, 6, 4, 3, 2, 5, 3, 4, 2, 6, 8, 5, 3, 4, 5]
}
df = pd.DataFrame(data, index=jan)

print(df.last('5D'))
```
<img width="1802" height="512" alt="image" src="https://github.com/user-attachments/assets/3522d971-6091-4cec-b6bc-04fde2af46aa" />
<img width="1828" height="1016" alt="image" src="https://github.com/user-attachments/assets/8a98ecc1-1ffd-4d16-aa7a-7953da6e2d65" />

# Pandas DataFrame le() Method

<img width="1142" height="436" alt="image" src="https://github.com/user-attachments/assets/73082858-3801-445c-95ac-6ed7bbbd969c" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.le(7))
```
<img width="1904" height="1022" alt="image" src="https://github.com/user-attachments/assets/9916e74f-67ac-4e9e-a76d-805306601554" />
<img width="472" height="208" alt="image" src="https://github.com/user-attachments/assets/49685cb6-eea8-4b8f-b9cc-aefd2dcf3e49" />

# Pandas DataFrame loc Property
<img width="1160" height="472" alt="image" src="https://github.com/user-attachments/assets/1bd4d915-9a6e-4aa2-8714-1118ed6872b5" />

```python
import pandas as pd

data = [[50, True], [40, False], [30, False]]
label_rows = ["Sally", "Mary", "John"]
label_cols = ["age", "qualified"]

df = pd.DataFrame(data, label_rows, label_cols)
print(df.loc["Mary", "age"])
```
<img width="1524" height="534" alt="image" src="https://github.com/user-attachments/assets/d0055bf7-81e4-455e-a0ff-dadbab695d9c" />

<img width="1708" height="1160" alt="image" src="https://github.com/user-attachments/assets/101aa1cd-6002-4d9b-9944-927a3d5af6b6" />
<img width="1272" height="436" alt="image" src="https://github.com/user-attachments/assets/f56242d3-3045-427d-8257-9c771956861f" />
<img width="1130" height="406" alt="image" src="https://github.com/user-attachments/assets/7e2ddadf-2291-41c4-b158-b09251f59a6e" />

# Pandas DataFrame lt() Method
<img width="1116" height="468" alt="image" src="https://github.com/user-attachments/assets/2ef88f63-39e1-405f-8b16-7ed094743d69" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.lt(7))
```
<img width="1676" height="388" alt="image" src="https://github.com/user-attachments/assets/ccbf6dcc-3a77-4bdf-9209-fe9ba5ba0422" />
<img width="1830" height="516" alt="image" src="https://github.com/user-attachments/assets/b45da24b-1248-4a4a-9530-87fef5a8e78a" />
<img width="1790" height="740" alt="image" src="https://github.com/user-attachments/assets/9e0bc7c3-969e-4fe3-ae52-5ab5b771d83d" />

# Pandas DataFrame keys() Method

<img width="1256" height="496" alt="image" src="https://github.com/user-attachments/assets/9436361b-4e3d-4ba2-be8a-b3a772055495" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

print(df.keys())
```
<img width="1898" height="582" alt="image" src="https://github.com/user-attachments/assets/71648ba4-3c8d-4cd7-85d6-50fd051f3630" />
<img width="1228" height="946" alt="image" src="https://github.com/user-attachments/assets/8f6d74e9-32f7-408f-94bf-4024de7eec02" />

# Pandas DataFrame mask() Method

<img width="1468" height="528" alt="image" src="https://github.com/user-attachments/assets/bc7a1aa5-e6f2-422a-be77-c56582fe6852" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}
df = pd.DataFrame(data)

newdf = df.mask(df["age"] > 30)
```
<img width="1656" height="544" alt="image" src="https://github.com/user-attachments/assets/143841f1-1e94-4f59-bd0b-8c4facab508a" />
<img width="1530" height="758" alt="image" src="https://github.com/user-attachments/assets/f0770be1-a07f-4bfe-8244-b4fa7b764915" />
<img width="1890" height="888" alt="image" src="https://github.com/user-attachments/assets/a7a92132-8efe-48e1-b200-a179c6373e12" />
<img width="1004" height="174" alt="image" src="https://github.com/user-attachments/assets/2296ade0-6438-4c60-8ad7-47c042c191b6" />

# Pandas DataFrame max() Method
<img width="1210" height="478" alt="image" src="https://github.com/user-attachments/assets/74ef3570-8cf8-4889-b65a-fc0fd93d3d5e" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.max())
```
<img width="1556" height="434" alt="image" src="https://github.com/user-attachments/assets/4f4abc1e-16f9-430f-8508-7db668e232e0" />
<img width="1786" height="720" alt="image" src="https://github.com/user-attachments/assets/e0d5653d-7f58-4c1b-9a88-affb904f980b" />
<img width="1898" height="786" alt="image" src="https://github.com/user-attachments/assets/ada6d5bb-6b08-41ce-b0f1-04758d237a02" />
<img width="1122" height="386" alt="image" src="https://github.com/user-attachments/assets/843f1f9a-573c-4326-a46d-7af0363adba3" />

# Pandas DataFrame mean() Method
<img width="1338" height="450" alt="image" src="https://github.com/user-attachments/assets/77f70f91-2c03-4118-806f-cb91ecc47826" />

```python
import pandas as pd

data = [[1, 1, 2], [6, 4, 2], [4, 2, 1], [4, 2, 3]]

df = pd.DataFrame(data)

print(df.mean())
```
<img width="1558" height="440" alt="image" src="https://github.com/user-attachments/assets/0a4b9909-5cc1-42c8-93ac-09710deb019e" />
<img width="1694" height="1068" alt="image" src="https://github.com/user-attachments/assets/52f9d156-ccd5-4275-bcbc-f0b14c972f0e" />
<img width="1920" height="748" alt="image" src="https://github.com/user-attachments/assets/03f97f8d-f8a3-478c-92d0-87fc7701a7f4" />
<img width="1174" height="350" alt="image" src="https://github.com/user-attachments/assets/412d70cb-ce36-4a81-b0d3-6f7f0edf20a2" />

# Pandas DataFrame median() Method
<img width="1458" height="454" alt="image" src="https://github.com/user-attachments/assets/7d89c481-c47d-4bec-9d7e-b2df5a88ab2c" />

```python
import pandas as pd

data = [[1, 1, 2], [6, 4, 2], [4, 2, 1], [4, 2, 3]]

df = pd.DataFrame(data)

print(df.median())
```
<img width="1582" height="464" alt="image" src="https://github.com/user-attachments/assets/cb830512-d08e-408e-b9d2-e78557eb7bc7" />
<img width="1750" height="1066" alt="image" src="https://github.com/user-attachments/assets/66e7311c-efb3-4f18-b11b-a6190a231434" />
<img width="1890" height="764" alt="image" src="https://github.com/user-attachments/assets/0ab61087-f0bb-4328-9a0e-ad71847247f2" />
<img width="1024" height="346" alt="image" src="https://github.com/user-attachments/assets/6091c163-2199-4203-a597-062b5c2eba31" />

# Pandas DataFrame merge() Method

<img width="1610" height="490" alt="image" src="https://github.com/user-attachments/assets/29f13169-9f7c-4fb2-8949-0ead8a15d21f" />

```python
import pandas as pd

data1 = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

data2 = {
  "name": ["Sally", "Peter", "Micky"],
  "age": [77, 44, 22]
}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

newdf = df1.merge(df2, how='right')
```
<img width="1574" height="650" alt="image" src="https://github.com/user-attachments/assets/96ed486f-1d87-4b41-abb2-c24d38ab2d83" />
<img width="1784" height="716" alt="image" src="https://github.com/user-attachments/assets/c1ee9608-cc89-4aec-8120-079309638dcd" />
<img width="1900" height="1184" alt="image" src="https://github.com/user-attachments/assets/3097313b-c717-450f-8df5-d51c7ac5ff95" />
<img width="1880" height="270" alt="image" src="https://github.com/user-attachments/assets/433778bb-9172-44dc-b005-69aad7a23c29" />
<img width="894" height="298" alt="image" src="https://github.com/user-attachments/assets/bbffac9e-551e-4675-b436-9be304febb12" />

# Explanation: Merge: Start
<img width="1532" height="608" alt="image" src="https://github.com/user-attachments/assets/efb663a8-df49-4ea6-b222-68a4426bb23a" />
<img width="1584" height="1012" alt="image" src="https://github.com/user-attachments/assets/a219beeb-3cfc-4682-be70-d7f2fc00a689" />
<img width="1588" height="836" alt="image" src="https://github.com/user-attachments/assets/d45ab858-4f94-40db-b240-00334739ce09" />
<img width="1728" height="972" alt="image" src="https://github.com/user-attachments/assets/5c9bf84e-b4fc-45e6-85e9-04578d45edc1" />
<img width="1766" height="1110" alt="image" src="https://github.com/user-attachments/assets/946ceb0d-925d-4449-9430-9bc2a444b2e2" />
<img width="1836" height="996" alt="image" src="https://github.com/user-attachments/assets/ca55404e-7063-498d-816d-b742cf5e477c" />
<img width="1858" height="984" alt="image" src="https://github.com/user-attachments/assets/9b564ff2-75b6-4580-ba94-b61a8af56f5b" />
<img width="1620" height="1074" alt="image" src="https://github.com/user-attachments/assets/23bb5aca-af4b-474c-bdda-4e3ced8e4bd2" />
<img width="1662" height="720" alt="image" src="https://github.com/user-attachments/assets/6f64e4dd-8148-4260-b01a-f4ee6fb22ece" />
<img width="1476" height="674" alt="image" src="https://github.com/user-attachments/assets/4e384145-d9c4-416d-98d4-3d485e475eb0" />
<img width="1698" height="352" alt="image" src="https://github.com/user-attachments/assets/f9e367b6-8f9f-477c-be61-3b7ff7c2eb90" />

 ## Some examples of Merge:

```python
import pandas as pd

data1 = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

data2 = {
  "name": ["Sally", "Peter", "Micky"],
  "age": [77, 44, 22]
}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

newdf = df1.merge(df2, how='left')
print (newdf)
```
<img width="1248" height="850" alt="image" src="https://github.com/user-attachments/assets/a3b6030b-e6f9-415b-8419-b22c8b6121a8" />
<img width="968" height="828" alt="image" src="https://github.com/user-attachments/assets/86e7e56c-4943-4214-8648-48240779c1d5" />
<img width="1044" height="1014" alt="image" src="https://github.com/user-attachments/assets/b447c315-72a3-4eab-b3f6-ab9cbde5685e" />

# Explanation: Merge: End

# Pandas DataFrame min() Method

<img width="1370" height="440" alt="image" src="https://github.com/user-attachments/assets/53d691f2-ab64-401b-b5f2-f2aba347942c" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.min())
```
<img width="1532" height="352" alt="image" src="https://github.com/user-attachments/assets/1734b6ae-4052-4c66-b050-6d153c08a21c" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

a=df.min()
print(type(a))
b=df.iloc[1]
print(b)
c=df.iloc[1,2]
print(c)
```
<img width="1082" height="744" alt="image" src="https://github.com/user-attachments/assets/1da0080d-2af2-4baa-8646-3f3184f15e05" />
<img width="1710" height="764" alt="image" src="https://github.com/user-attachments/assets/1003cdc7-224c-4a3e-a48e-356651bd083a" />
<img width="986" height="404" alt="image" src="https://github.com/user-attachments/assets/df7a5478-c71c-4b42-a723-9cecad1a5e93" />

# Pandas DataFrame mod() Method

<img width="1222" height="476" alt="image" src="https://github.com/user-attachments/assets/e638bf32-6f42-4b15-a26b-2d54f57f53e1" />

```python
import pandas as pd

data = {
   "points": [5, 6, 4],
  "total": [50, 40, 20]
}

df = pd.DataFrame(data)

print(df.mod(3))
```
<img width="1642" height="504" alt="image" src="https://github.com/user-attachments/assets/97ceb8f8-b695-4033-8fc5-f8fe68183590" />
<img width="1748" height="1194" alt="image" src="https://github.com/user-attachments/assets/f69ad518-0d4f-474e-a7b8-7c14ec44b310" />
<img width="492" height="208" alt="image" src="https://github.com/user-attachments/assets/c7aae240-d68d-44ba-8607-1440021f09a4" />

# Pandas DataFrame mode() Method
<img width="1282" height="494" alt="image" src="https://github.com/user-attachments/assets/c82b75a4-cfd9-475a-a199-0ab0fc355f17" />

```python
import pandas as pd

data = [[1, 1, 2], [6, 4, 2], [4, 2, 1], [4, 2, 3]]

df = pd.DataFrame(data)

print(df.mode())
```
<img width="1608" height="540" alt="image" src="https://github.com/user-attachments/assets/f2374e32-a59c-4c65-98a8-f233155eb3b9" />
<img width="1684" height="1048" alt="image" src="https://github.com/user-attachments/assets/5e10ac78-361b-4434-b64f-f2eb06a2dd64" />
<img width="1714" height="586" alt="image" src="https://github.com/user-attachments/assets/dc5036bb-1b7f-4dd3-b086-0cb8d2b3cbca" />
<img width="994" height="310" alt="image" src="https://github.com/user-attachments/assets/4c5f7b3d-df0b-41e2-ae3a-9be892b4b702" />

# Pandas DataFrame mul() Method

<img width="1312" height="506" alt="image" src="https://github.com/user-attachments/assets/fd9f4099-b4f7-4258-ba1c-d6759c016918" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.mul(10))
```
<img width="1606" height="498" alt="image" src="https://github.com/user-attachments/assets/811a7797-6f13-492e-bb00-d1db971ef931" />
<img width="1746" height="1180" alt="image" src="https://github.com/user-attachments/assets/2a9f4905-5667-4588-9f52-c301cbf0f05b" />
<img width="654" height="228" alt="image" src="https://github.com/user-attachments/assets/4777a1f1-778b-4ae3-9263-c61f480687d1" />

# Pandas DataFrame ndim Property
<img width="1310" height="464" alt="image" src="https://github.com/user-attachments/assets/7ff9a54a-f6b2-4006-b8a0-412effabec3d" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.ndim)
```
<img width="1372" height="302" alt="image" src="https://github.com/user-attachments/assets/b972245a-08f7-4a3e-8725-64866228f972" />
<img width="1392" height="820" alt="image" src="https://github.com/user-attachments/assets/25f28e89-6e51-41bb-91b4-523636fe07e5" />

# Pandas DataFrame ne() Method

<img width="1160" height="440" alt="image" src="https://github.com/user-attachments/assets/a902d6d0-5f75-4786-a391-c3e4c0ef6fec" />

```python
import pandas as pd

df = pd.DataFrame([[10, 12, 2], [3, 4, 7]])

print(df.ne(7))
```
<img width="1680" height="450" alt="image" src="https://github.com/user-attachments/assets/ba9f9a21-16b6-4b5d-8f82-5206cd387816" />
<img width="1784" height="1214" alt="image" src="https://github.com/user-attachments/assets/bdf83fbb-4a3d-45b3-af2d-d55b9fe99a8a" />

# Pandas DataFrame nlargest() Method

<img width="1458" height="518" alt="image" src="https://github.com/user-attachments/assets/92e642e7-1a97-434c-8fb0-a461171b0d13" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.nlargest(10, "Calories")
```
<img width="2020" height="582" alt="image" src="https://github.com/user-attachments/assets/55cf4b90-22cb-4951-9f88-5b562982efc4" />
<img width="1808" height="1110" alt="image" src="https://github.com/user-attachments/assets/c14b2f57-efbe-4b79-a9e3-47ade5d0b4ff" />
<img width="746" height="290" alt="image" src="https://github.com/user-attachments/assets/b71be009-64fc-41ec-a0c7-b2d60d2c9d7c" />

# Pandas DataFrame notna() Method
<img width="1322" height="514" alt="image" src="https://github.com/user-attachments/assets/12e982fe-4f22-4b8d-ba39-4faad4e185c8" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.notna()
```
<img width="2392" height="962" alt="image" src="https://github.com/user-attachments/assets/6635c984-a714-4717-992f-3a601bad16eb" />
<img width="1744" height="930" alt="image" src="https://github.com/user-attachments/assets/f52c161b-9b12-4ac1-b12a-52975dac4418" />

# Pandas DataFrame notnull() Method

<img width="1256" height="512" alt="image" src="https://github.com/user-attachments/assets/c5f62329-7976-49b3-8dbb-1b650d80ec27" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.notnull()
```
<img width="2380" height="1082" alt="image" src="https://github.com/user-attachments/assets/47ef0814-16c7-46de-8676-34ccb592f3e9" />
<img width="1774" height="928" alt="image" src="https://github.com/user-attachments/assets/cad6bf2d-a5ae-46df-a5c6-cf7b1435b409" />

# Pandas DataFrame nsmallest() Method
<img width="1230" height="526" alt="image" src="https://github.com/user-attachments/assets/90ad8d8e-59a2-4ece-9a6b-ea2e7c73b931" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.nsmallest(10, "Calories")
```
<img width="2010" height="712" alt="image" src="https://github.com/user-attachments/assets/e7933963-ccd5-421b-aee0-ddb07e943e83" />
<img width="1732" height="1112" alt="image" src="https://github.com/user-attachments/assets/ca2b3e3c-8cf7-4003-9025-19e906ad3040" />
<img width="796" height="298" alt="image" src="https://github.com/user-attachments/assets/c062dac6-e9d4-42e0-9225-440b2d67c867" />

# Pandas DataFrame nunique() Method

<img width="1364" height="458" alt="image" src="https://github.com/user-attachments/assets/2fc90070-adb8-41e4-9967-450f9ffa552a" />

```python
import pandas as pd

data = [[10, 20, 0], [10, 10, 10], [10, 20, 30]]

df = pd.DataFrame(data)

print(df.nunique())
```
<img width="2012" height="506" alt="image" src="https://github.com/user-attachments/assets/76678e49-e8fd-4572-aa79-a26e3395a86e" />
<img width="1790" height="1114" alt="image" src="https://github.com/user-attachments/assets/d38e21dd-8f57-408a-8bfa-a930635bb649" />
<img width="900" height="254" alt="image" src="https://github.com/user-attachments/assets/bb1c4225-8a28-4dbd-b04b-d8a1e79de85e" />

# Pandas DataFrame pct_change() Method
<img width="1324" height="442" alt="image" src="https://github.com/user-attachments/assets/97d23a12-3ef9-43c3-9dc4-1fb93f60c426" />

```python
import pandas as pd

data = [[10, 18, 11], [20, 15, 8], [30, 20, 3]]

df = pd.DataFrame(data)

print(df.pct_change())
```
<img width="1932" height="548" alt="image" src="https://github.com/user-attachments/assets/da334845-c2e2-4d13-9a78-6f24e8e902fe" />

<img width="1784" height="740" alt="image" src="https://github.com/user-attachments/assets/6837f2de-eaf8-4ce2-85c6-66d151e4d0b8" />
<img width="1726" height="678" alt="image" src="https://github.com/user-attachments/assets/ce3e2b15-7bc4-4cee-9043-26d213b3e524" />
<img width="582" height="172" alt="image" src="https://github.com/user-attachments/assets/8b1e7d70-54e5-4d80-8b77-83d721a804dc" />

# Pandas DataFrame pipe() Method
<img width="1352" height="436" alt="image" src="https://github.com/user-attachments/assets/83b02564-ec47-4c54-8512-48f5eb7ac8a5" />

```python
import pandas as pd

def change_age(x):
  x["age"]=[10, 20, 30]
  return x

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)
df.pipe(change_age)
print(df)
```
<img width="1534" height="590" alt="image" src="https://github.com/user-attachments/assets/0c2adfe0-d40a-41bc-96f3-2224c17ec5c5" />

<img width="1658" height="1130" alt="image" src="https://github.com/user-attachments/assets/0d796c15-a950-4143-b38d-fce55d14d7ea" />

# Pandas DataFrame pop() Method
<img width="1328" height="484" alt="image" src="https://github.com/user-attachments/assets/5d10652f-dce9-412a-b1af-5098be235808" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}

df = pd.DataFrame(data)

#Remove column:

df.pop('age')

print(df)
```
<img width="1632" height="590" alt="image" src="https://github.com/user-attachments/assets/04730968-d22c-445e-b235-bc87e264e401" />
<img width="1436" height="1052" alt="image" src="https://github.com/user-attachments/assets/593a6542-ec22-4733-aea9-f6577240b9ec" />

# Pandas DataFrame pow() Method
<img width="1178" height="466" alt="image" src="https://github.com/user-attachments/assets/e22c5ffb-6ab7-4cf3-a0b9-b23b567e08e5" />

```python
import pandas as pd

data = {
  "points": [4, 5, 6],
  "total": [10, 12, 15]
}

df = pd.DataFrame(data)

print(df.pow(5))
```
<img width="1668" height="474" alt="image" src="https://github.com/user-attachments/assets/3bbfdc87-df13-40fd-952b-f41429c32363" />
<img width="1774" height="1158" alt="image" src="https://github.com/user-attachments/assets/0a04446a-4356-4343-9bed-4f5ae2b93340" />
<img width="698" height="240" alt="image" src="https://github.com/user-attachments/assets/20423530-d50c-4354-9e08-f499a9b665e9" />

# Pandas DataFrame prod() Method

<img width="1260" height="470" alt="image" src="https://github.com/user-attachments/assets/427c4528-141b-43c7-be7c-f008904dd5e0" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.prod())
```
<img width="1528" height="456" alt="image" src="https://github.com/user-attachments/assets/d1c904a9-07d0-4b32-97f4-f7160bf8a199" />

<img width="1640" height="812" alt="image" src="https://github.com/user-attachments/assets/cac7f3ff-02ea-4a30-874c-111eade9e8af" />
<img width="1772" height="970" alt="image" src="https://github.com/user-attachments/assets/e3445da0-afd7-4745-a2d3-62415db04408" />
<img width="944" height="342" alt="image" src="https://github.com/user-attachments/assets/95304a88-5a43-4c6e-bc7d-448b0e735a62" />

# Pandas DataFrame product() Method

<img width="1326" height="462" alt="image" src="https://github.com/user-attachments/assets/ce59de6d-a60a-497d-bda7-fd21335d1c8d" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.product())
```
<img width="1794" height="516" alt="image" src="https://github.com/user-attachments/assets/baae45db-45fb-4d25-891a-ca5c9668814b" />
<img width="1688" height="812" alt="image" src="https://github.com/user-attachments/assets/acd2a70b-5435-4a20-bfd3-aae51b497768" />
<img width="1750" height="884" alt="image" src="https://github.com/user-attachments/assets/812c114a-c960-4df1-bace-0fc2786750f1" />
<img width="1410" height="336" alt="image" src="https://github.com/user-attachments/assets/e74c48f2-6a18-4641-bd9c-411612a6accd" />

# Pandas DataFrame quantile() Method

<img width="1316" height="480" alt="image" src="https://github.com/user-attachments/assets/f7b0780d-8766-4585-8781-e0a72425b347" />

```python
import pandas as pd

data = [[1, 1, 2], [6, 4, 2], [4, 2, 1], [4, 2, 3]]

df = pd.DataFrame(data)

print(df.quantile(0.2))
```
<img width="1662" height="528" alt="image" src="https://github.com/user-attachments/assets/91f38a7b-5e5a-4e2b-9f1d-f784576d6d2b" />
<img width="1716" height="756" alt="image" src="https://github.com/user-attachments/assets/8468bde4-b7c1-460d-bc17-3df0c5213140" />
<img width="1708" height="720" alt="image" src="https://github.com/user-attachments/assets/8e7a2be6-cb16-492b-a3e8-26878a66252a" />
<img width="1708" height="720" alt="image" src="https://github.com/user-attachments/assets/28ae0800-e5ee-4062-bcac-0cc21da28d9c" />
<img width="1176" height="406" alt="image" src="https://github.com/user-attachments/assets/e49abb6a-13ce-4fd9-ae50-8d463489f5e4" />

# Pandas DataFrame query() Method

<img width="1384" height="428" alt="image" src="https://github.com/user-attachments/assets/d71c4db3-e0c3-4b1a-9a8d-5288b162f7f4" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

print(df.query('age > 35'))
```
<img width="1548" height="460" alt="image" src="https://github.com/user-attachments/assets/f698467e-8259-412a-9a03-6c7ab8e8df44" />
<img width="1798" height="1132" alt="image" src="https://github.com/user-attachments/assets/1071b514-3764-4180-9e45-94d9c1b79668" />
<img width="1710" height="228" alt="image" src="https://github.com/user-attachments/assets/bdbf73bf-f34c-458a-85d7-57a64d07ac02" />

# Pandas DataFrame reindex() Method

<img width="1262" height="452" alt="image" src="https://github.com/user-attachments/assets/71c6fc2c-8c9c-4957-a5d9-0d3ebecb15c2" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40],
  "qualified": [True, False, False, False]
}
idx = ["Sally", "Mary", "John", "Monica"]
df = pd.DataFrame(data, index=idx)

newidx = ["Robert", "Cindy", "Chloe", "Pete"]
newdf = df.reindex(newidx)
print(newdf)
```
<img width="1854" height="860" alt="image" src="https://github.com/user-attachments/assets/8d4bfdb7-e8a3-4f68-95b3-16f4f06046a5" />

<img width="1742" height="830" alt="image" src="https://github.com/user-attachments/assets/4f1e424a-9044-4a54-838e-f4877fe47022" />
<img width="1036" height="326" alt="image" src="https://github.com/user-attachments/assets/41ab812a-c8a6-4f3e-bf53-d86c1c45c86e" />

# Pandas DataFrame rename() Method
<img width="1214" height="438" alt="image" src="https://github.com/user-attachments/assets/c2af42aa-bcb5-4afe-b5f8-61d869f6a94d" />

```python
import pandas as pd

data = {
"age": [50, 40, 30],
"qualified": [True, False, False]
}
idx = ["Sally", "Mary", "John"]
df = pd.DataFrame(data, index=idx)

newdf = df.rename({"Sally": "Pete", "Mary": "Patrick", "John": "Paula"})

print(newdf)
```
<img width="1806" height="528" alt="image" src="https://github.com/user-attachments/assets/d5539539-687f-47fe-807b-ea37f947b883" />

<img width="1748" height="1040" alt="image" src="https://github.com/user-attachments/assets/20117667-54e0-46b3-a166-2052d02288c7" />
<img width="1734" height="656" alt="image" src="https://github.com/user-attachments/assets/70dd2bea-8774-4ddd-b1d9-945eb75154b5" />
<img width="1070" height="336" alt="image" src="https://github.com/user-attachments/assets/cafee470-85a5-46dd-9a55-d49a986e8005" />

# Pandas DataFrame rename_axis() Method

<img width="1358" height="478" alt="image" src="https://github.com/user-attachments/assets/b60b3b24-e385-4ae8-adf0-5997834a3109" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data)

newdf = df.rename_axis("members")

print(newdf)
```
<img width="1758" height="634" alt="image" src="https://github.com/user-attachments/assets/080ab77a-a0a5-4038-9732-625b2b2a1e33" />
<img width="1762" height="1070" alt="image" src="https://github.com/user-attachments/assets/9f0ecab9-fead-4e35-b63b-d542853d7c5d" />
<img width="1746" height="538" alt="image" src="https://github.com/user-attachments/assets/ede9c2e9-cc1e-4547-86a5-993033d55211" />
<img width="1044" height="284" alt="image" src="https://github.com/user-attachments/assets/dafc9d20-dd92-4fa2-a5d0-bd7725b5d560" />

# Pandas DataFrame replace() Method

<img width="1258" height="474" alt="image" src="https://github.com/user-attachments/assets/1029b639-7dd3-4c1c-a789-0e635318c843" />

```python
import pandas as pd

data = {
  "name": ["Bill", "Bob", "Betty"],
  "age": [50, 50, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data)

newdf = df.replace(50, 60)
```
<img width="1694" height="630" alt="image" src="https://github.com/user-attachments/assets/752d76ef-5316-4c71-beec-1835fe9b78b2" />
<img width="1452" height="718" alt="image" src="https://github.com/user-attachments/assets/f3df174a-ee2f-479a-9215-042ee8eb3a7e" />
<img width="1780" height="826" alt="image" src="https://github.com/user-attachments/assets/195558c2-3482-4c14-95f4-ad5c9b32ca87" />
<img width="986" height="216" alt="image" src="https://github.com/user-attachments/assets/0ba35d41-c6a6-47a0-84ee-f255e85f9b69" />

# Pandas DataFrame reset_index() Method

<img width="1282" height="458" alt="image" src="https://github.com/user-attachments/assets/82a02201-1b6b-4c85-98e6-0726435c74ef" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John"],
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}
idx = ["X", "Y", "Z"]

df = pd.DataFrame(data, index=idx)

newdf = df.reset_index()

print(newdf)
```
<img width="1790" height="632" alt="image" src="https://github.com/user-attachments/assets/1fd6325b-f020-4c48-b493-d20335d3b060" />
<img width="1716" height="680" alt="image" src="https://github.com/user-attachments/assets/d160ea60-a546-481f-9b24-c3fad2971967" />
<img width="1744" height="738" alt="image" src="https://github.com/user-attachments/assets/2c8e48e8-7e11-4bfa-b5a1-9596b56bd86b" />
<img width="994" height="318" alt="image" src="https://github.com/user-attachments/assets/4da4da82-564b-49da-b99c-8f47ad2844e1" />

# Pandas DataFrame round() Method

<img width="1360" height="496" alt="image" src="https://github.com/user-attachments/assets/9921f492-9d51-4bd4-8c69-282feaa578c8" />

```python
import pandas as pd

data = [[1.1235, 1.9654, 2.6874], [6.5124, 4.2210, 2.2899]]

df = pd.DataFrame(data)

print(df.round(1))
```
<img width="1676" height="544" alt="image" src="https://github.com/user-attachments/assets/01c6d385-f4aa-436b-8462-5775d63b391e" />

<img width="1798" height="932" alt="image" src="https://github.com/user-attachments/assets/4abba4f3-cc0b-4558-89cd-609890274e98" />
<img width="990" height="328" alt="image" src="https://github.com/user-attachments/assets/b7901ffe-bca5-4863-ab9f-d561ca069db3" />

# Pandas DataFrame sample() Method

<img width="1460" height="520" alt="image" src="https://github.com/user-attachments/assets/83a5e517-377a-40e0-9c9d-13ae07ef3dc3" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.sample())
```
<img width="1920" height="336" alt="image" src="https://github.com/user-attachments/assets/8833610f-7d52-440e-ab3b-a3bd96328b0f" />
<img width="1544" height="962" alt="image" src="https://github.com/user-attachments/assets/2345f55d-0e23-4601-b208-401d40d22acc" />
<img width="1792" height="740" alt="image" src="https://github.com/user-attachments/assets/10a5dc56-7f69-457f-b4df-7af1cc17df8b" />
<img width="966" height="256" alt="image" src="https://github.com/user-attachments/assets/9d47be0a-02db-4dc4-8411-ec257ab6e28f" />

# Pandas DataFrame sem() Method

<img width="1240" height="484" alt="image" src="https://github.com/user-attachments/assets/de1810dd-36c9-49a1-a8cd-e17e98f16b5c" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.sem())
```
<img width="1678" height="544" alt="image" src="https://github.com/user-attachments/assets/90241003-dad1-4ad8-b1c7-83da7a1eb15e" />
<img width="1772" height="782" alt="image" src="https://github.com/user-attachments/assets/97ea205c-b23a-47b5-8f67-2efe7ebbbfa6" />
<img width="1724" height="716" alt="image" src="https://github.com/user-attachments/assets/1b59b495-ddb5-4066-b2a7-1d76f41a2aa4" />
<img width="1100" height="376" alt="image" src="https://github.com/user-attachments/assets/a58131ce-0072-4c80-8854-f960b50f8814" />

# Pandas DataFrame select_dtypes() Method

<img width="1412" height="464" alt="image" src="https://github.com/user-attachments/assets/c9a536c2-96b2-41d7-9427-c86a8ba8bf63" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.select_dtypes(include='int64')
```
<img width="1788" height="724" alt="image" src="https://github.com/user-attachments/assets/a5564517-788a-4e3c-8b70-f147408b0738" />
<img width="1780" height="1186" alt="image" src="https://github.com/user-attachments/assets/f59aac6a-b576-4e93-a7aa-0a8090f48fcb" />
<img width="1050" height="204" alt="image" src="https://github.com/user-attachments/assets/9bfe119e-40d2-4c63-a420-2a9a4d1d5cc8" />

# Pandas DataFrame shape Property

<img width="1246" height="428" alt="image" src="https://github.com/user-attachments/assets/035307a4-d0c3-4f6b-bf48-a5aa22a1ca95" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.shape)
```
<img width="1540" height="396" alt="image" src="https://github.com/user-attachments/assets/7b658ff2-aca7-4c33-93b8-f756ecd96566" />
<img width="1146" height="778" alt="image" src="https://github.com/user-attachments/assets/5ad36b2f-a4db-40c0-9ded-e261f6edd951" />

# Pandas DataFrame set_axis() Method
<img width="1176" height="476" alt="image" src="https://github.com/user-attachments/assets/5fe13503-7c10-49ff-ba9d-4e56a094ad0f" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30],
  "qualified": [True, False, False]
}
df = pd.DataFrame(data)

newdf = df.set_axis(["John", "Peter", "Alex"])

print(newdf)
```
<img width="1976" height="804" alt="image" src="https://github.com/user-attachments/assets/09948bf5-65c7-446a-844f-cfe926599b1f" />
<img width="1776" height="1162" alt="image" src="https://github.com/user-attachments/assets/dd5e9364-865b-4af2-9418-9989a1eabed8" />
<img width="986" height="210" alt="image" src="https://github.com/user-attachments/assets/b098a7dd-fada-4e1c-9db7-2ab60b44c539" />

# Pandas DataFrame set_index() Method
<img width="1192" height="436" alt="image" src="https://github.com/user-attachments/assets/f6594b42-040b-451c-88a6-6d6ba0a60540" />

```python
import pandas as pd

data = {
  "name": ["Sally", "Mary", "John", "Monica"],
  "age": [50, 40, 30, 40],
  "qualified": [True, False, False, False]
}

df = pd.DataFrame(data)

newdf = df.set_index('name')
```
<img width="1794" height="606" alt="image" src="https://github.com/user-attachments/assets/e41aa3d4-3a68-44c4-b541-b1b14ef47e34" />

<img width="1740" height="1266" alt="image" src="https://github.com/user-attachments/assets/1a75d0c6-0f80-45ba-a4bf-191a5233a56c" />
<img width="988" height="234" alt="image" src="https://github.com/user-attachments/assets/0337289f-0e8e-46c2-b7c4-1d79fd452af4" />

# Pandas DataFrame size Property
<img width="1078" height="448" alt="image" src="https://github.com/user-attachments/assets/5a1c1fd4-7a1b-47fb-89b3-de42fa01f8f9" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.size)
```
<img width="1440" height="452" alt="image" src="https://github.com/user-attachments/assets/6802a25f-5a8a-4131-9839-325099433823" />
<img width="1048" height="816" alt="image" src="https://github.com/user-attachments/assets/8e48285a-ff5f-48b1-b584-2b2868cf30bf" />

# Pandas DataFrame skew() Method
<img width="1356" height="474" alt="image" src="https://github.com/user-attachments/assets/81bb8696-cab1-4be3-b00b-f8110902f1f5" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.skew())
```
<img width="1478" height="430" alt="image" src="https://github.com/user-attachments/assets/dd663335-7ec4-4a33-b160-90500af1e8ed" />
<img width="1678" height="730" alt="image" src="https://github.com/user-attachments/assets/dd022800-06df-4b38-a3af-30a0a79d39b3" />
<img width="1714" height="766" alt="image" src="https://github.com/user-attachments/assets/01a7f340-81a1-4bda-bb47-fd19929b420d" />
<img width="1062" height="322" alt="image" src="https://github.com/user-attachments/assets/d1a70a37-5ddf-4200-b661-557e9141dc78" />

# Pandas DataFrame sort_index() Method

<img width="1380" height="454" alt="image" src="https://github.com/user-attachments/assets/383278a1-56cf-4670-a5bd-dfa101f788dd" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}

idx = ["Mary", "Sally", "Emil", "Tobias", "Linus", "John", "Peter"]
df = pd.DataFrame(data, index = idx)

newdf = df.sort_index()
```
<img width="1690" height="668" alt="image" src="https://github.com/user-attachments/assets/ec959688-2f65-4f35-a423-f91fdb7ceb83" />
<img width="1624" height="672" alt="image" src="https://github.com/user-attachments/assets/e31ba81f-9670-4976-bd55-a01c643a2eaa" />
<img width="1714" height="1176" alt="image" src="https://github.com/user-attachments/assets/0df08608-1925-4a82-b91e-4d1015249d5e" />
<img width="1102" height="242" alt="image" src="https://github.com/user-attachments/assets/acbfb77b-434f-43d7-806e-880d11a692a5" />

# Pandas DataFrame sort_values() Method

<img width="1414" height="452" alt="image" src="https://github.com/user-attachments/assets/9c45d632-0a33-41d3-b2d2-d1638bfddaeb" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}
df = pd.DataFrame(data)

newdf = df.sort_values(by='age')
```
<img width="1864" height="602" alt="image" src="https://github.com/user-attachments/assets/192ae852-be15-4dd6-834d-585e86e263a2" />
<img width="1482" height="644" alt="image" src="https://github.com/user-attachments/assets/7330166e-a059-4b57-a783-cd587656eaf3" />
<img width="1682" height="1054" alt="image" src="https://github.com/user-attachments/assets/4b6a2553-3ced-4da0-8dac-599b595ae9fc" />
<img width="1026" height="210" alt="image" src="https://github.com/user-attachments/assets/032539cc-0978-488c-bba3-c35becfc0fc2" />

# Pandas DataFrame squeeze() Method
<img width="1400" height="466" alt="image" src="https://github.com/user-attachments/assets/1c7a8824-ac88-47f1-bb0c-568489076b78" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30]
}
df = pd.DataFrame(data)

s = df.squeeze()
```
<img width="1676" height="568" alt="image" src="https://github.com/user-attachments/assets/bbdc4276-fc52-4e42-8b37-a087b05d173b" />
<img width="1724" height="1206" alt="image" src="https://github.com/user-attachments/assets/c1f4ba1f-0ddb-4feb-9c7f-dc5ca4cfe24d" />

# Pandas DataFrame stack() Method

<img width="1762" height="554" alt="image" src="https://github.com/user-attachments/assets/f116fc86-8384-48c6-9853-184879d560ca" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

newdf = df.stack()
```
<img width="2404" height="1412" alt="image" src="https://github.com/user-attachments/assets/fa4f6d78-bba3-4131-9ecb-186e45973dea" />
<img width="1800" height="1196" alt="image" src="https://github.com/user-attachments/assets/9eb2df56-cee7-4d40-9d4f-851b154c535c" />

# Pandas DataFrame std() Method

<img width="1300" height="458" alt="image" src="https://github.com/user-attachments/assets/a5d678ee-3409-4f34-847d-78e724b6c11a" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.std())
```
<img width="1484" height="454" alt="image" src="https://github.com/user-attachments/assets/a0778f37-009a-47ac-aab3-260ecb7a6ecd" />
<img width="1740" height="708" alt="image" src="https://github.com/user-attachments/assets/850dbb44-be08-4ff8-9070-2a544baf0d11" />
<img width="1704" height="570" alt="image" src="https://github.com/user-attachments/assets/f0df52bd-2297-4bf0-af97-93f29f4d4cd2" />

<img width="1006" height="344" alt="image" src="https://github.com/user-attachments/assets/bd4a2f67-ea29-4f03-9191-40b2dfbcc98e" />

# Pandas DataFrame sum() Method
<img width="1226" height="490" alt="image" src="https://github.com/user-attachments/assets/32538050-3d82-44f8-8ca8-c72cc0f17a99" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.sum())
```
<img width="1480" height="434" alt="image" src="https://github.com/user-attachments/assets/89b7dd5b-f368-40ea-a5f1-b4418438e098" />
<img width="1620" height="744" alt="image" src="https://github.com/user-attachments/assets/793c3649-9d5b-49ab-9412-80559fc9e2d0" />
<img width="1742" height="896" alt="image" src="https://github.com/user-attachments/assets/4a07019e-5867-4263-a6d4-a81874624cdc" />
<img width="946" height="346" alt="image" src="https://github.com/user-attachments/assets/ae79eaac-f5e8-4301-a1d4-dc73104b0a58" />

# Pandas DataFrame sub() Method

<img width="1290" height="466" alt="image" src="https://github.com/user-attachments/assets/550da490-6e72-42fd-8c66-a4ac8a3bb953" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.sub(15))
```
<img width="1654" height="534" alt="image" src="https://github.com/user-attachments/assets/a45919e6-2405-492f-a64e-deb89ec96758" />
<img width="1724" height="1144" alt="image" src="https://github.com/user-attachments/assets/37a1b791-5898-4bbb-82a5-614afd57c687" />
<img width="464" height="196" alt="image" src="https://github.com/user-attachments/assets/a47c070c-14ed-4c9c-8c01-479cf2dc669a" />

# Pandas DataFrame tail() Method
<img width="1172" height="542" alt="image" src="https://github.com/user-attachments/assets/5888a624-9437-42c8-b4a4-fb7a90d3a6a7" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.tail())
```
<img width="1914" height="522" alt="image" src="https://github.com/user-attachments/assets/58888df2-5561-4b2d-bf44-b8f9721db8bb" />

<img width="1746" height="1236" alt="image" src="https://github.com/user-attachments/assets/ca356f13-f2fa-4663-bedf-0dce91247cb7" />

# Pandas DataFrame take() Method

<img width="1170" height="512" alt="image" src="https://github.com/user-attachments/assets/e48c03e1-521a-4263-b89c-2b702d2aea98" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.take([5, 10]))
```
<img width="1986" height="476" alt="image" src="https://github.com/user-attachments/assets/7d486a95-8e61-44e3-8b43-8edc5ed72ee2" />
<img width="1378" height="732" alt="image" src="https://github.com/user-attachments/assets/22157229-46dd-41c6-b71a-848234996b16" />
<img width="1786" height="710" alt="image" src="https://github.com/user-attachments/assets/51ed35ae-6474-4597-a575-445a9f97ad7b" />
<img width="604" height="218" alt="image" src="https://github.com/user-attachments/assets/a8c47959-6353-4fdc-9c5a-bd4ee184de27" />

# Pandas DataFrame transform() Method

<img width="1270" height="470" alt="image" src="https://github.com/user-attachments/assets/a7302689-395e-4139-af04-f0ebcf6c0738" />

```python
import pandas as pd

def eur_to_nok(x):
  return x * 10

data = {
  "for1": [2, 6, 3],
  "for5": [8, 20, 12]
}

df = pd.DataFrame(data)

newdf = df.transform(eur_to_nok)

print(newdf)
```
<img width="1672" height="748" alt="image" src="https://github.com/user-attachments/assets/bd24fd8a-232d-4ce0-8103-a9e081c32b56" />
<img width="1730" height="1184" alt="image" src="https://github.com/user-attachments/assets/5f74dfa1-5df2-4f7d-995b-899a6e64e866" />
<img width="926" height="318" alt="image" src="https://github.com/user-attachments/assets/f1e5a3f7-cf49-49dc-9290-67f90bc90484" />

# Pandas DataFrame transpose() Method

<img width="1338" height="470" alt="image" src="https://github.com/user-attachments/assets/7bf851dd-6199-4f20-98c3-75bb2c106aa7" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}
df = pd.DataFrame(data)

newdf = df.transpose()
```
<img width="2134" height="620" alt="image" src="https://github.com/user-attachments/assets/82f7e405-ac36-4b47-a33f-43a4c865d675" />
<img width="1668" height="1206" alt="image" src="https://github.com/user-attachments/assets/9bb735bb-5320-41ba-b7dc-6dea17f58e46" />

# Pandas DataFrame truediv() Method

<img width="1228" height="460" alt="image" src="https://github.com/user-attachments/assets/7838904f-4571-442a-b4a9-6b747b9e2878" />

```python
import pandas as pd

data = {
  "points": [100, 120, 114],
  "total": [350, 340, 402]
}

df = pd.DataFrame(data)

print(df.truediv(10)
```
<img width="1664" height="496" alt="image" src="https://github.com/user-attachments/assets/34aadf6b-db95-44f3-a514-fa2ab0be8b29" />
<img width="1754" height="1218" alt="image" src="https://github.com/user-attachments/assets/50505c3b-fecd-4fe2-8bdf-89131d829adf" />
<img width="472" height="192" alt="image" src="https://github.com/user-attachments/assets/28d1fcd3-63ad-45e9-b00b-03750f269e51" />

# Pandas DataFrame truncate() Method

<img width="1326" height="512" alt="image" src="https://github.com/user-attachments/assets/929ce49b-6958-4908-bbb9-fb35e4f79e07" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}
df = pd.DataFrame(data)

newdf = df.truncate(before=3, after=5)

print(newdf)
```
<img width="1772" height="588" alt="image" src="https://github.com/user-attachments/assets/30e4ffe8-1bf0-48be-b1be-2a53576930ac" />
<img width="1474" height="736" alt="image" src="https://github.com/user-attachments/assets/3e226c52-4f26-4731-84f8-3c3df29a669c" />
<img width="1714" height="726" alt="image" src="https://github.com/user-attachments/assets/809554c7-329a-4f33-9c74-a06b933ed2c5" />
<img width="490" height="212" alt="image" src="https://github.com/user-attachments/assets/a4df8aba-a832-4814-8c39-7616e13566f8" />

# Pandas DataFrame update() Method

<img width="1170" height="446" alt="image" src="https://github.com/user-attachments/assets/4eec504b-aeea-48b7-a6c5-440c3a7d9039" />

```python
import pandas as pd

df1 = pd.DataFrame([["Emil", "Tobias", "Linus"], [16, 14, 10]])
df2 = pd.DataFrame([["Emil"], [17]])

df1.update(df2)
```
<img width="1644" height="446" alt="image" src="https://github.com/user-attachments/assets/07e36636-af9a-4d5f-871e-f65d9cd512ad" />
<img width="1732" height="896" alt="image" src="https://github.com/user-attachments/assets/f200f116-7577-4be3-8d40-e6f656bb7f64" />
<img width="1690" height="592" alt="image" src="https://github.com/user-attachments/assets/fe46768b-e0b5-43c7-8d7e-d57cdad48162" />
<img width="972" height="236" alt="image" src="https://github.com/user-attachments/assets/ab628d74-08ca-43f9-994d-6f7731d4b5f2" />

# Pandas DataFrame values Property

<img width="1182" height="484" alt="image" src="https://github.com/user-attachments/assets/5b22a249-a364-4904-80c1-bb2bf65bdfa5" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.values)
```
<img width="2112" height="1406" alt="image" src="https://github.com/user-attachments/assets/db566b90-1c0d-499b-ac48-34899e1909c9" />
<img width="1250" height="752" alt="image" src="https://github.com/user-attachments/assets/bb0ce4ba-f88e-4faa-8529-35b92b83e6e0" />

# Pandas DataFrame var() Method

<img width="1156" height="456" alt="image" src="https://github.com/user-attachments/assets/ba526e95-f119-4728-bb5a-2bbf8224743c" />

```python
import pandas as pd

data = [[10, 18, 11], [13, 15, 8], [9, 20, 3]]

df = pd.DataFrame(data)

print(df.var())
```
<img width="1576" height="466" alt="image" src="https://github.com/user-attachments/assets/9499602b-0249-480e-8a12-37dbb1e285a8" />

<img width="1606" height="728" alt="image" src="https://github.com/user-attachments/assets/afcd9341-fd14-4dd4-9702-5604f56bc1d6" />
<img width="1728" height="674" alt="image" src="https://github.com/user-attachments/assets/f00d3e44-7182-4740-ba16-7045d74054fa" />
<img width="1132" height="364" alt="image" src="https://github.com/user-attachments/assets/a29cb6f4-3749-4673-8fcc-0654a889f90c" />

# Pandas DataFrame where() Method
<img width="1228" height="478" alt="image" src="https://github.com/user-attachments/assets/81caa60e-5344-4dd9-a38a-c82502b6f134" />

```python
import pandas as pd

data = {
  "age": [50, 40, 30, 40, 20, 10, 30],
  "qualified": [True, False, False, False, False, True, True]
}
df = pd.DataFrame(data)

newdf = df.where(df["age"] > 30)
```
<img width="1596" height="542" alt="image" src="https://github.com/user-attachments/assets/f4a9165e-3f8f-47f5-8419-e20db16825a4" />
<img width="1410" height="704" alt="image" src="https://github.com/user-attachments/assets/1c092712-359b-44cc-8bf1-864e785b233a" />
<img width="1724" height="878" alt="image" src="https://github.com/user-attachments/assets/6205f58e-d634-4acb-bf6e-d5047de5d1f5" />
<img width="1014" height="214" alt="image" src="https://github.com/user-attachments/assets/8b7a44d8-a25d-44cf-82b0-b45e83922019" />

# Pandas DataFrame __iter__() Method
<img width="1282" height="458" alt="image" src="https://github.com/user-attachments/assets/eb48d65f-6f40-4f26-a473-ba267d9259ea" />

```python
import pandas as pd

data = {
  "firstname": ["Sally", "Mary", "John"],
  "age": [50, 40, 30]
}

df = pd.DataFrame(data)

for x in df.__iter__():
  print(x)
```
<img width="1606" height="480" alt="image" src="https://github.com/user-attachments/assets/a33ae0c2-aeec-4f12-bdc9-398d00e039bb" />
<img width="1236" height="838" alt="image" src="https://github.com/user-attachments/assets/a495e956-b5f7-4d4c-b10b-948ab33a2474" />
