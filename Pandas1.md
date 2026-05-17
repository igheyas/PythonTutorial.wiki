Source:  https://www.datacamp.com/tutorial/pandas
<img width="1612" height="1026" alt="image" src="https://github.com/user-attachments/assets/adfc2edd-adba-4fba-b0a1-b7b1d82be728" />
<img width="1594" height="768" alt="image" src="https://github.com/user-attachments/assets/c5b12600-c44a-4b3c-bce4-181815d16ce3" />
<img width="1224" height="186" alt="image" src="https://github.com/user-attachments/assets/af152d92-63eb-455f-9b29-9f4c2108ece5" />
<img width="1572" height="788" alt="image" src="https://github.com/user-attachments/assets/491ab3be-7119-49b5-aae9-9c7f2ad37e76" />
<img width="1484" height="572" alt="image" src="https://github.com/user-attachments/assets/d8da6928-ec7c-453d-943e-05c72b9d46ba" />
<img width="1678" height="616" alt="image" src="https://github.com/user-attachments/assets/d18b6db1-6276-4867-8734-fbe9a7fa2ba9" />
<img width="1550" height="624" alt="image" src="https://github.com/user-attachments/assets/6d22d0d1-2023-4d4a-a232-d39c49592284" />
```python
df = pd.read_csv("diabetes.txt", sep="\s")
```
<img width="1510" height="262" alt="image" src="https://github.com/user-attachments/assets/e4d0ffaf-e730-4874-b111-775cef164b18" />

```python

df = pd.read_excel('diabetes.xlsx')
```
<img width="1552" height="586" alt="image" src="https://github.com/user-attachments/assets/c787aeee-d2e2-4b56-803b-defd4f486a02" />
<img width="1588" height="364" alt="image" src="https://github.com/user-attachments/assets/cc174363-aff3-4e80-986c-b3d810a90c01" />

```python
# Extracting the second sheet since Python uses 0-indexing
df = pd.read_excel('diabetes_multi.xlsx', sheet_name=1)
```
<img width="1612" height="748" alt="image" src="https://github.com/user-attachments/assets/bebee48c-4731-4049-afee-7e0961941b52" />
<img width="1432" height="786" alt="image" src="https://github.com/user-attachments/assets/0bad0a0b-f480-431d-80a1-0e1bdfeee5ee" />
<img width="1492" height="668" alt="image" src="https://github.com/user-attachments/assets/a3552995-bd80-4b02-980f-a2de47685e68" />
<img width="1516" height="656" alt="image" src="https://github.com/user-attachments/assets/63cf06b4-cabb-44ec-a7bc-342db44905bf" />

<img width="1522" height="678" alt="image" src="https://github.com/user-attachments/assets/fd7023d8-12af-4d47-af1a-192d1c1e56ca" />

```python
df.to_csv("diabetes_out.csv", index=False)
```
<img width="1378" height="802" alt="image" src="https://github.com/user-attachments/assets/60795a6d-a760-44d3-8c53-7cecf2a9501a" />
<img width="1518" height="586" alt="image" src="https://github.com/user-attachments/assets/a1386fb6-c1df-4410-9170-354c392e4f8c" />
<img width="1434" height="296" alt="image" src="https://github.com/user-attachments/assets/f23d5140-4baf-4f45-81dc-bd35de86d8e5" />

```python
df.to_csv('diabetes_out.txt', header=df.columns, index=None, sep=' ')
```
<img width="1408" height="704" alt="image" src="https://github.com/user-attachments/assets/7c35b649-915d-4197-91b4-1a1461e45de3" />
<img width="1480" height="400" alt="image" src="https://github.com/user-attachments/assets/34aa525d-61f1-4c30-8e41-978488d47b8f" />
<img width="1424" height="624" alt="image" src="https://github.com/user-attachments/assets/7af68329-ff0c-48ad-8a6d-c5bbadaee060" />

# Viewing Data
<img width="1448" height="682" alt="image" src="https://github.com/user-attachments/assets/159331c3-41c8-43f2-b6f2-a4a3ef8472e1" />

```python
df.head()
```
<img width="1294" height="812" alt="image" src="https://github.com/user-attachments/assets/0938e68a-c3f5-4349-957a-fdc0ed70d71f" />

```python
df.tail(n = 10)
```
<img width="1276" height="694" alt="image" src="https://github.com/user-attachments/assets/a939cff0-89ce-452e-a1b3-02cb1a60744f" />
<img width="1322" height="682" alt="image" src="https://github.com/user-attachments/assets/a5a280fe-e638-40b0-b563-9e8f306e2366" />
<img width="1290" height="270" alt="image" src="https://github.com/user-attachments/assets/4c21e77d-0c7d-4db5-b56a-0154ab272d00" />

```python
df.describe()
```
<img width="1240" height="742" alt="image" src="https://github.com/user-attachments/assets/bf089342-25bf-44e1-b1a6-8bd9edd9613c" />
<img width="1344" height="714" alt="image" src="https://github.com/user-attachments/assets/82e1bac7-b267-4624-bfaf-680c649a8479" />

```python
df.describe(percentiles=[0.3, 0.5, 0.7])
```
<img width="1268" height="870" alt="image" src="https://github.com/user-attachments/assets/4410e367-9317-4d3f-acc8-280952bf53b5" />
<img width="1362" height="674" alt="image" src="https://github.com/user-attachments/assets/8578046f-4eb5-46fa-a022-c2c5d6e352f7" />

```python
df.describe(include=[int])
```
<img width="1294" height="760" alt="image" src="https://github.com/user-attachments/assets/06c75d46-80f4-4343-b9ea-323ee9ba3ab6" />
<img width="1302" height="656" alt="image" src="https://github.com/user-attachments/assets/8cf49b59-0d71-47fb-9128-72f3afe842ed" />

```python
df.describe(exclude=[int])
```
<img width="1378" height="944" alt="image" src="https://github.com/user-attachments/assets/fe893a37-df17-4eec-a7f5-193c25d84b7e" />
<img width="1312" height="288" alt="image" src="https://github.com/user-attachments/assets/e33a6c52-b1a0-49c3-96f2-edfa84136902" />

```python
df.describe().T
```
<img width="1258" height="668" alt="image" src="https://github.com/user-attachments/assets/15b99d21-08d0-4ff9-bab4-0650915800f8" />
<img width="1428" height="766" alt="image" src="https://github.com/user-attachments/assets/d3b1d87b-f808-455b-ba36-64b9c0537b4d" />
<img width="1336" height="558" alt="image" src="https://github.com/user-attachments/assets/dee72b5a-1499-4140-9be5-9a69de6b4dbd" />
<img width="1074" height="572" alt="image" src="https://github.com/user-attachments/assets/cca1d693-c547-4869-b37b-bbdf17feb91e" />
<img width="1736" height="806" alt="image" src="https://github.com/user-attachments/assets/acfd29ae-b75a-473d-a1e7-6fefb4fed1ed" />
<img width="1364" height="880" alt="image" src="https://github.com/user-attachments/assets/c8ad6f67-9ea5-4665-8afe-a0bbb0753080" />
<img width="1420" height="534" alt="image" src="https://github.com/user-attachments/assets/c8a54805-6d99-49f1-80a1-b5501fa6f255" />
<img width="1510" height="588" alt="image" src="https://github.com/user-attachments/assets/cbe40857-b59a-424a-bedc-bcd25cb51079" />
<img width="1226" height="606" alt="image" src="https://github.com/user-attachments/assets/9e0d014a-8e04-49dd-9b15-9f73cded8e5d" />
<img width="1116" height="854" alt="image" src="https://github.com/user-attachments/assets/9008d7d6-dd34-4914-a09d-f8a33a3bf4c4" />

#describe & Infor

```python
import pandas as pd
v=pd.read_excel("/content/data1.xlsx")
print("describe:",v.describe())
print("information:", v.info())
```
<img width="1178" height="868" alt="image" src="https://github.com/user-attachments/assets/ec5e1f72-2859-48ea-b914-b1e7bf3f476d" />

# Shape
<img width="1440" height="834" alt="image" src="https://github.com/user-attachments/assets/fe44f013-f99f-4acf-b6b1-31b94390f91c" />
<img width="1362" height="570" alt="image" src="https://github.com/user-attachments/assets/02def183-60f1-4298-a9a6-541aecfa7489" />
<img width="1210" height="626" alt="image" src="https://github.com/user-attachments/assets/d69a29b8-9c22-4857-bac4-fb77e115dc0d" />

# columns

```python
import pandas as pd
v=pd.read_excel("/data1.xlsx")
print("describe:",v.describe())
print("information:", v.info())
print(v.columns)
```
<img width="1140" height="984" alt="image" src="https://github.com/user-attachments/assets/8585af47-3255-4717-bf98-fa238789a742" />

# Missing Values
<img width="1398" height="374" alt="image" src="https://github.com/user-attachments/assets/bf933127-2dfe-4ae9-8e44-47ccfd946075" />

```python
df2 = df.copy()
df2.loc[2:5,'Pregnancies'] = None
df2.head(7)
```
<img width="1338" height="560" alt="image" src="https://github.com/user-attachments/assets/c4082ac6-2601-40ee-a0c6-118d0d722d37" />

```python
import pandas as pd
v=pd.read_excel("/data1.xlsx")
print(v)
print("describe:",v.describe())
print("information:", v.info())
print(v.columns)
v1=v.copy()
v1.loc[0:3,"Height"]=None
print(v1.head(5))
```
<img width="1116" height="1056" alt="image" src="https://github.com/user-attachments/assets/f0e4c604-fbd2-40f5-a65a-3e9392b4a29f" />

```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")
print(df)
df.isnull().head(5)
```
<img width="872" height="676" alt="image" src="https://github.com/user-attachments/assets/515ad765-4867-4881-a754-1cb0a8706fe4" />

<img width="1264" height="170" alt="image" src="https://github.com/user-attachments/assets/9629f6bb-d5ac-4fd3-a3f3-978870bffbe6" />

```python
df2.isnull().sum()
```
```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")
print(df)
df.isnull().sum()
```
<img width="822" height="704" alt="image" src="https://github.com/user-attachments/assets/a6f5c696-8a13-40de-9ab7-82ab05c2d94f" />

```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")
print(df)
x=df.isnull().sum()
print(x)
z=type(x)
print(z)
print(x[2])
```
<img width="2226" height="486" alt="image" src="https://github.com/user-attachments/assets/01dfce86-e5f2-41f4-a8a6-e85c5256b049" />

<img width="1384" height="542" alt="image" src="https://github.com/user-attachments/assets/6321ff30-d396-475f-922b-f44c65fd09bd" />

```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")
print(df)
x=df.isnull().sum()
print(x)
z=type(x)
print(z)
print(x[2])
y=df.isnull().sum().sum()
print(y)
```
<img width="2170" height="534" alt="image" src="https://github.com/user-attachments/assets/3ca5ae11-ee98-4c58-a70a-93a896845f6d" />

#Sorting, Slicing and Extracting Data in pandas
<img width="1428" height="418" alt="image" src="https://github.com/user-attachments/assets/8b997981-119c-4bbb-b93a-a484a14c8c52" />

```python
df.sort_values(by="Age", ascending=False, inplace=True)  # Sort by Age in descending 
```

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")

df.sort_values(by="weight",ascending=False,inplace=True)
print(df)
```
<img width="1012" height="442" alt="image" src="https://github.com/user-attachments/assets/2b662048-0b97-4eab-8ef8-ec882b4adfb1" />

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")

df.sort_values(by="weight",ascending=True,inplace=True)
print(df)
```
<img width="970" height="410" alt="image" src="https://github.com/user-attachments/assets/4bec5c7e-b828-4ff5-adad-b39c5ccf4b79" />

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")

df.sort_values(by=["weight","Height","sex"],ascending=True,inplace=True)
print(df)
```
<img width="1090" height="426" alt="image" src="https://github.com/user-attachments/assets/50b0ec54-4f34-43d3-b78d-322ab9d3a737" />
<img width="594" height="100" alt="image" src="https://github.com/user-attachments/assets/52216200-f8ea-4501-ba2c-361a93a51e99" />

```python
df.sort_values(by=["Age", "Glucose"], ascending=[False, True], inplace=True)
```
# Resetting Index
<img width="1328" height="218" alt="image" src="https://github.com/user-attachments/assets/64e1b855-2605-4c32-82ae-82399a64163a" />

```python
df.reset_index(drop=True, inplace=True)  # Resets index and removes old index column
```

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")

df.sort_values(by=["weight","Height","sex"],ascending=True,inplace=True)
print(df)
df.reset_index(drop=True, inplace=True)  # Resets index and removes old index column
print(df)
```
<img width="1196" height="682" alt="image" src="https://github.com/user-attachments/assets/c37167a6-407c-446e-b907-c0e0b3f0512c" />

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")

df.sort_values(by=["weight","Height","sex"],ascending=True,inplace=True)
print(df)
df.reset_index(drop=False, inplace=True)  # Resets index and removes old index column
print(df)

```
<img width="1250" height="684" alt="image" src="https://github.com/user-attachments/assets/265c57ce-f2e5-4085-a3a1-da14e4ee197f" />
<img width="882" height="218" alt="image" src="https://github.com/user-attachments/assets/18f88b92-ae07-4664-875c-a20c6fc460bb" />

```python
df[df["BloodPressure"] > 100]  # Selects rows where BloodPressure is greater than 100
```

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")
print(df[df["weight"] > 60])  # Selects rows where BloodPressure is greater than 100
```
<img width="1176" height="276" alt="image" src="https://github.com/user-attachments/assets/2d615151-d8ca-4e6b-ad31-f665c4b0cb6a" />

```python
import pandas as pd
df=pd.read_excel("/dataX.xlsx")
print(df[df["sex"] == 0])  # Selects rows where BloodPressure is greater than 100
print(df)
```
<img width="1380" height="460" alt="image" src="https://github.com/user-attachments/assets/1b9237d0-9728-46c6-ac3b-6fc05d4ebeae" />

# Isolating One Column
<img width="1416" height="1084" alt="image" src="https://github.com/user-attachments/assets/8b77bf5b-6341-4a44-a92f-d633d44c1f92" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
print(v["Height"])
```
<img width="688" height="638" alt="image" src="https://github.com/user-attachments/assets/4903a6f1-94cd-4edf-8b8c-a7ed1ae60a57" />

Note: only column name will work, index will not work.

<img width="1046" height="1352" alt="image" src="https://github.com/user-attachments/assets/1085eded-18e5-40f2-99a8-300c59e976f9" />

# Isolating Two or more columns
<img width="1462" height="1280" alt="image" src="https://github.com/user-attachments/assets/7cc02522-ac02-4e03-a656-3ce8f6a12c43" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
vx=v[['Height','sex']]
print(vx)

```
<img width="768" height="682" alt="image" src="https://github.com/user-attachments/assets/05047c80-4c67-4b87-91e5-ea736ab54a52" />

# You cannot use ':' in column names for slicing:
<img width="980" height="418" alt="image" src="https://github.com/user-attachments/assets/48feca93-3739-4583-8104-6f2971da3e6a" />

<img width="1758" height="732" alt="image" src="https://github.com/user-attachments/assets/a23ff50c-e849-4a82-89f4-763dd9c2e5f9" />

<img width="1608" height="904" alt="image" src="https://github.com/user-attachments/assets/2f6039c5-933c-46df-8562-30b69d1c60e1" />
<img width="1426" height="774" alt="image" src="https://github.com/user-attachments/assets/5b5a5ab7-b63b-470b-bec6-0211c713f2e1" />

<img width="1430" height="234" alt="image" src="https://github.com/user-attachments/assets/20e64402-4d5b-4caf-b644-1f3c8e502b8d" />

#Isolating one row using [ ] 
<img width="1452" height="758" alt="image" src="https://github.com/user-attachments/assets/f2332c93-bc42-4b14-b303-103662bb6b59" />

```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")

y=df[df.index==2]
print(y)
```
<img width="640" height="292" alt="image" src="https://github.com/user-attachments/assets/6a131aca-750e-47b7-ad3f-074c49596a53" />

# Isolating two or more rows using []
<img width="1268" height="362" alt="image" src="https://github.com/user-attachments/assets/37cecdb4-c64b-4fa9-8a8d-5044f45ceeb5" />

```python
import pandas as pd
df=pd.read_excel("/content/dataX.xlsx")

v=df[df.index.isin(range(1,5))]
print(v)
```
<img width="686" height="360" alt="image" src="https://github.com/user-attachments/assets/7d401032-264c-411f-92a2-1ef2ba1828d3" />

# Using loc[] and iloc[] to fetch specific rows
<img width="1378" height="276" alt="image" src="https://github.com/user-attachments/assets/98fcb10b-32ab-48df-9284-836f24e27dee" />

```python
df2.index = range(1,769)
```
<img width="1468" height="148" alt="image" src="https://github.com/user-attachments/assets/638f3f15-e17f-4a4e-9d38-4ca7a74dc2b3" />

```python
df2.loc[1]
```
<img width="1316" height="464" alt="image" src="https://github.com/user-attachments/assets/59b1460d-60d5-41ba-840b-b0b21f06b3b0" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.loc[2]
print("g:",g)
```
<img width="886" height="566" alt="image" src="https://github.com/user-attachments/assets/1ab47d64-f906-4fa1-8ea2-33fc0797e208" />

```python
df2.iloc[1]
```
<img width="1336" height="442" alt="image" src="https://github.com/user-attachments/assets/c0400560-0f56-4973-8964-c5ed084df4dc" />


```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.iloc[2]
print("g:",g)
```
<img width="1134" height="550" alt="image" src="https://github.com/user-attachments/assets/3561cb70-1493-452f-9f0b-fa5bf8087fe2" />

<img width="1230" height="138" alt="image" src="https://github.com/user-attachments/assets/c0c2d6cb-bab0-4c6f-87bb-69373e448305" />

```python
df2.loc[100:110]
```
<img width="1326" height="696" alt="image" src="https://github.com/user-attachments/assets/e29c3898-79a9-4d10-b8bd-0502f0e1a19d" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.loc[1:4]
print("g:",g)
```
<img width="768" height="610" alt="image" src="https://github.com/user-attachments/assets/9f958ba7-a0c6-45b7-867b-38878c4008a8" />

```python
df2.iloc[100:110]
```
<img width="1438" height="686" alt="image" src="https://github.com/user-attachments/assets/b3e73ff3-7469-4744-9ab6-a36979ac2db4" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.iloc[1:4]
print("g:",g)
```
<img width="718" height="588" alt="image" src="https://github.com/user-attachments/assets/2bf1f0b9-a4a7-486e-ae7a-8e78a9ff3b6b" />
<img width="1366" height="116" alt="image" src="https://github.com/user-attachments/assets/33f14043-6a74-4c86-848b-12fa0de6bce2" />

```python
df2.loc[[100, 200, 300]]
```
<img width="1384" height="342" alt="image" src="https://github.com/user-attachments/assets/1c432898-df92-48a2-9ea7-bdf2e1477f9d" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.loc[[1,3,5]]
print("g:",g)
```
<img width="808" height="592" alt="image" src="https://github.com/user-attachments/assets/6915ba9c-322b-47d0-b4da-96dbd257b00e" />

```python
df2.iloc[[100, 200, 300]]
```
<img width="1420" height="362" alt="image" src="https://github.com/user-attachments/assets/1e6ff0a9-936d-4778-a7dc-3a10cd72a11c" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.iloc[[1,3,5]]
print("g:",g)
```
<img width="1120" height="602" alt="image" src="https://github.com/user-attachments/assets/4d44f691-c60d-4d99-8575-3724f9d2982c" />
<img width="1358" height="612" alt="image" src="https://github.com/user-attachments/assets/81aee427-e967-4210-a25b-7ce6f4810a99" />
<img width="1358" height="612" alt="image" src="https://github.com/user-attachments/assets/81aee427-e967-4210-a25b-7ce6f4810a99" />
<img width="1446" height="550" alt="image" src="https://github.com/user-attachments/assets/05ba52b8-2c3d-42ac-a9fe-6c5fdc46386b" />
<img width="1404" height="1070" alt="image" src="https://github.com/user-attachments/assets/24f8152e-843a-401e-b95c-7631e2dea973" />
<img width="1048" height="860" alt="image" src="https://github.com/user-attachments/assets/c2cbf48f-e7f4-4fc5-a9ba-0ee58a310662" />
<img width="1450" height="960" alt="image" src="https://github.com/user-attachments/assets/fc8de51d-ccaf-47d6-873a-5dc38505bcaf" />
<img width="1454" height="824" alt="image" src="https://github.com/user-attachments/assets/65835ca6-3a4f-4cdc-87ff-ac124233829d" />
<img width="1180" height="104" alt="image" src="https://github.com/user-attachments/assets/bc0310f3-f3cc-4861-8587-750d2db2575c" />

```python
df2.loc[df['Age']==81, ['Age']] = 80
```
<img width="1658" height="764" alt="image" src="https://github.com/user-attachments/assets/4fec6dd3-7afc-4207-991e-28818784446a" />
<img width="1476" height="990" alt="image" src="https://github.com/user-attachments/assets/050c3004-7ce0-43f4-8017-99b193d9a873" />
<img width="1336" height="826" alt="image" src="https://github.com/user-attachments/assets/dd1b6eff-40b9-4b34-9d6a-dbb1092a5699" />
<img width="1786" height="690" alt="image" src="https://github.com/user-attachments/assets/be5d0ed9-1109-412c-927d-e3c96f98c54d" />
<img width="1908" height="886" alt="image" src="https://github.com/user-attachments/assets/1e5072d7-60c4-4e95-ad94-3d8f01c3e638" />

# Conditional slicing (that fits certain conditions)
<img width="1410" height="828" alt="image" src="https://github.com/user-attachments/assets/7f3d2e95-6f3c-4026-9576-ec7245a4a12e" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v[v.weight==60]
print(g)
```
<img width="750" height="512" alt="image" src="https://github.com/user-attachments/assets/14713875-efe3-4001-8ac5-54b751c62c8a" />
<img width="1398" height="1132" alt="image" src="https://github.com/user-attachments/assets/5fda1f8e-0a5b-4705-9393-29b49dc3e8e3" />
<img width="1242" height="218" alt="image" src="https://github.com/user-attachments/assets/aa3ef78c-e7bb-4cdb-9e87-10a1eb4e1c10" />

```python
df.loc[df['BloodPressure'] > 100, ['Pregnancies', 'Glucose', 'BloodPressure']]
```
<img width="1392" height="1084" alt="image" src="https://github.com/user-attachments/assets/cd9490e8-8b4e-487e-a7db-bfc5990cc84d" />

<img width="1908" height="756" alt="image" src="https://github.com/user-attachments/assets/b1a63318-14f5-423f-95e5-75c2cd3d6939" />
<img width="1580" height="764" alt="image" src="https://github.com/user-attachments/assets/4527fdb5-c6b0-4742-9f4e-2ee6f20df081" />
<img width="1542" height="800" alt="image" src="https://github.com/user-attachments/assets/46f3972d-929a-45ee-b7af-07d6704dc54f" />
<img width="1502" height="716" alt="image" src="https://github.com/user-attachments/assets/ff1453b4-4c15-4941-ac67-a534d2cadc7b" />
<img width="1734" height="910" alt="image" src="https://github.com/user-attachments/assets/b7fe7865-0eec-4a5b-87c2-bc62b9fe143e" />
<img width="1594" height="840" alt="image" src="https://github.com/user-attachments/assets/6aa9a567-9be3-4bc8-b124-b414f9e5ae42" />
<img width="1442" height="544" alt="image" src="https://github.com/user-attachments/assets/d1650f24-902d-4744-a33f-67cc1547379e" />
<img width="1660" height="900" alt="image" src="https://github.com/user-attachments/assets/85a013cb-4141-44ec-b732-5075037d2f53" />
<img width="1358" height="210" alt="image" src="https://github.com/user-attachments/assets/20077d5a-24cb-4bd1-8f04-88483a0a6db7" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
print(v)
g=v.loc[v['Height']>5.4,['Patient','weight','sex']]
print(g)
```
<img width="958" height="558" alt="image" src="https://github.com/user-attachments/assets/328e61f7-f472-4116-ba5d-b65928ef31a4" />

# Cleaning data using pandas 
<img width="1536" height="412" alt="image" src="https://github.com/user-attachments/assets/e2f9c473-a6cf-45c6-b226-3b08a25a5d98" />

```python
df2.isnull().sum()
```
<img width="1072" height="568" alt="image" src="https://github.com/user-attachments/assets/ea7040ba-c3f3-421c-b67b-83d0cafc67bd" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
g=v.isnull().sum()
print(g)
```
<img width="1060" height="668" alt="image" src="https://github.com/user-attachments/assets/6a4dc665-cf62-41b7-bbb7-5e9e3b600914" />

# Dealing with missing data technique #1: Dropping missing values
<img width="1498" height="392" alt="image" src="https://github.com/user-attachments/assets/afcc6652-d7a5-41ed-be1e-a4277494d6f3" />

```python
df3 = df2.copy()
df3 = df3.dropna()
df3.shape
```
<img width="1520" height="522" alt="image" src="https://github.com/user-attachments/assets/0ae697e3-6aa3-4b73-84b7-78c5c291469e" />

```python
df3 = df2.copy()
df3.dropna(inplace=True, axis=1)
df3.head()
```
<img width="1646" height="596" alt="image" src="https://github.com/user-attachments/assets/26b407c9-b0b4-4082-a729-8bdea128b3b2" />

```python
df3 = df2.copy()
df3.dropna(inplace=True, how='all')
```

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
v1=v.copy()
v1.dropna(inplace=True)
print(v1.shape)
print(v1)
```
<img width="990" height="694" alt="image" src="https://github.com/user-attachments/assets/3f115e49-d406-4230-ae47-42002af006fb" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
v1=v.copy()
v1.dropna(inplace=True,axis=1)
print(v1.shape)
print(v1)
```
<img width="972" height="822" alt="image" src="https://github.com/user-attachments/assets/4515325a-f1ed-4b13-b28e-73d07051d7c9" />
<img width="1996" height="910" alt="image" src="https://github.com/user-attachments/assets/77af48d9-3153-48d7-910f-f53225238249" />
<img width="1436" height="862" alt="image" src="https://github.com/user-attachments/assets/bf772f37-c26b-4783-96d8-87fed302b3a4" />
<img width="1852" height="692" alt="image" src="https://github.com/user-attachments/assets/73f2f439-4dd7-411f-8e66-add85c61c005" />
<img width="1454" height="1066" alt="image" src="https://github.com/user-attachments/assets/ff7de1f0-92f9-463e-a452-f6f81833c118" />
<img width="1398" height="232" alt="image" src="https://github.com/user-attachments/assets/14b6a3fd-95c0-473b-94a9-0c3693a1844d" />

# Dealing with missing data technique #2: Replacing missing values
<img width="1496" height="486" alt="image" src="https://github.com/user-attachments/assets/7bbf298d-7d52-41aa-b471-175d9b943552" />

```python
df3 = df2.copy()
# Get the mean of Pregnancies
mean_value = df3['Pregnancies'].mean()
# Fill missing values using .fillna()
df3 = df3.fillna(mean_value)
```

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
v1=v.copy()
m=v1['weight'].mean()
v2=v1.fillna(m)

print(v2)

```
<img width="750" height="794" alt="image" src="https://github.com/user-attachments/assets/9b3ec3f2-ff93-4092-8b02-9d9e31a591c5" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
v1=v.copy()
m=v1['weight'].mean()
v1.fillna(m, inplace=True)

print(v1)
```
<img width="886" height="820" alt="image" src="https://github.com/user-attachments/assets/c7c95715-5c94-423e-828a-a49603f91ab6" />

<img width="1038" height="536" alt="image" src="https://github.com/user-attachments/assets/3fc284a2-b8a3-4edf-bf85-1cebd78bb002" />
<img width="1814" height="916" alt="image" src="https://github.com/user-attachments/assets/35a9cd65-ff1d-4895-8584-cc9b625d6b4e" />
<img width="1384" height="534" alt="image" src="https://github.com/user-attachments/assets/8ccc70ae-844d-468e-a6d3-ac64e948f298" />
<img width="1660" height="1000" alt="image" src="https://github.com/user-attachments/assets/ee2642d4-865d-4b3b-b498-df98587b93aa" />
<img width="1760" height="950" alt="image" src="https://github.com/user-attachments/assets/1b729f07-a13c-4db4-bfe0-673e2e108d1c" />
<img width="1314" height="1142" alt="image" src="https://github.com/user-attachments/assets/c56f1f84-91df-4252-8d27-c89cfe69ca0d" />
<img width="1754" height="940" alt="image" src="https://github.com/user-attachments/assets/5134bd0f-fc19-433d-b9c5-10651f9860f3" />
<img width="1622" height="676" alt="image" src="https://github.com/user-attachments/assets/508d0817-e94b-4c26-a138-35ddebb42b34" />
<img width="1542" height="720" alt="image" src="https://github.com/user-attachments/assets/e7225770-91a8-4526-9c8f-27de2e0b72ed" />
<img width="1764" height="800" alt="image" src="https://github.com/user-attachments/assets/2e7ee81e-df51-4f29-a6d5-53e53854e3cd" />
<img width="1422" height="250" alt="image" src="https://github.com/user-attachments/assets/58efd2a7-1aa0-4bf0-950f-18fa1c4e07ba" />
<img width="1924" height="1090" alt="image" src="https://github.com/user-attachments/assets/66d89636-ca28-4e31-a4ff-0bbcfd64a7e7" />
<img width="964" height="554" alt="image" src="https://github.com/user-attachments/assets/37cc624b-78a0-4204-8e11-758fdc46163d" />

<img width="1758" height="688" alt="image" src="https://github.com/user-attachments/assets/cc074cda-f4d6-4030-87d2-0c1a4833ca93" />
<img width="1184" height="648" alt="image" src="https://github.com/user-attachments/assets/54b0bf05-4f77-48ec-92b8-62d422084030" />
<img width="1530" height="1054" alt="image" src="https://github.com/user-attachments/assets/14178236-ca22-475b-a462-6ddf77bf8e46" />

```python
import pandas as pd
v=pd.read_excel("/content/dataX.xlsx")
v=pd.DataFrame(v)
print(v)
v1=v.copy()
m=v1[['Height','weight']].mean()
print(type(m))
n1=v1['sex'].mode()[0]
n1x=type(n1)
print(n1x)
mz=pd.Series({'sex':n1})
print(type(mz))
c=pd.concat([m,mz])
print(c)
v1.fillna(c,inplace=True)
print(v1)
```
<img width="1160" height="1228" alt="image" src="https://github.com/user-attachments/assets/36528de3-c37e-4800-b846-115c57a6071f" />

# Dealing with Duplicate Data
<img width="1414" height="214" alt="image" src="https://github.com/user-attachments/assets/ca69b193-6a3c-41f9-b1b4-e48e3eb14c88" />

```python
df3 = pd.concat([df2, df2])
df3.shape
```
<img width="1424" height="374" alt="image" src="https://github.com/user-attachments/assets/35dfbafd-6a0d-46b0-8ee5-4cf9f0699cee" />

```python
df3 = df3.drop_duplicates()
df3.shape
```
<img width="1420" height="236" alt="image" src="https://github.com/user-attachments/assets/b31bd4c1-f919-423d-a5d5-0d93fe412209" />

# Renaming columns
<img width="1452" height="296" alt="image" src="https://github.com/user-attachments/assets/dfb38736-ba9a-42b1-b741-ea57c734812e" />

```python
df3.rename(columns = {'DiabetesPedigreeFunction':'DPF'}, inplace = True)
df3.head()
```

<img width="1566" height="602" alt="image" src="https://github.com/user-attachments/assets/f4ffb502-1c4d-4d6a-9527-9f3cbef04020" />

```python
df3.columns = ['Glucose', 'BloodPressure', 'SkinThickness', 'Insulin', 'BMI', 'DPF', 'Age', 'Outcome', 'STF']
df3.head()
```
<img width="1492" height="678" alt="image" src="https://github.com/user-attachments/assets/f16d96d9-03e4-4712-bf08-aad993efa9ab" />

# Data analysis in pandas

<img width="1534" height="442" alt="image" src="https://github.com/user-attachments/assets/e868c47a-09af-4b77-83cd-f5106f352cb7" />

```python
df.mean()
```
<img width="1010" height="524" alt="image" src="https://github.com/user-attachments/assets/fb486194-9d9c-4e2d-8318-6b55e722aadc" />
<img width="1110" height="110" alt="image" src="https://github.com/user-attachments/assets/109ddc18-4c60-48c6-8111-8137b0ad1264" />

```python
df.mode()
```
<img width="1496" height="402" alt="image" src="https://github.com/user-attachments/assets/d87bcc90-f981-4290-becc-ded43ae685b6" />

```python
df.median()
```
<img width="1230" height="600" alt="image" src="https://github.com/user-attachments/assets/2959a4d5-a50c-4e29-aecf-d932f488f821" />

# Create new columns based on existing columns 

<img width="1416" height="320" alt="image" src="https://github.com/user-attachments/assets/b64e002f-0b43-4528-a7eb-cea98d809428" />

```python
df2['Glucose_Insulin_Ratio'] = df2['Glucose']/df2['Insulin']
df2.head()
```
<img width="1488" height="432" alt="image" src="https://github.com/user-attachments/assets/afa693a0-d838-491f-91f9-ebd5c51db780" />

#Counting using .value_counts()
<img width="1480" height="376" alt="image" src="https://github.com/user-attachments/assets/d481bbef-8a7c-4150-91ab-dfe4c592dd1c" />

```python
df['Outcome'].value_counts()
```
<img width="1370" height="358" alt="image" src="https://github.com/user-attachments/assets/eb7a430c-e396-4211-93b0-f414bb46d2e2" />

```python
df['Outcome'].value_counts(normalize=True)
```

<img width="1540" height="440" alt="image" src="https://github.com/user-attachments/assets/a3087dc5-db76-4e59-b249-a45c49af7c2b" />

```python
df['Outcome'].value_counts(sort=False)
```
<img width="1010" height="316" alt="image" src="https://github.com/user-attachments/assets/b442749e-792c-40b7-b299-010ff8a4a79c" />
<img width="1628" height="1006" alt="image" src="https://github.com/user-attachments/assets/b31ac820-ab67-4c61-9eb6-ca4acf1a2211" />
<img width="1502" height="1034" alt="image" src="https://github.com/user-attachments/assets/b773dc16-a688-452b-89f7-7811324ce582" />
<img width="1716" height="822" alt="image" src="https://github.com/user-attachments/assets/9e50b019-4845-4f8c-ba5b-b683b396193a" />
<img width="1676" height="696" alt="image" src="https://github.com/user-attachments/assets/7d21baa5-0c8d-435e-95c4-c3ea1f3d4892" />
<img width="1496" height="180" alt="image" src="https://github.com/user-attachments/assets/fc1b282a-782e-4dfd-af94-bf57dc0305ec" />

```python
df.value_counts(subset=['Pregnancies', 'Outcome'])
```
<img width="1278" height="1296" alt="image" src="https://github.com/user-attachments/assets/faecd028-06ed-4ebf-b8e5-67b54d852208" />

# Aggregating data with .groupby() in pandas
<img width="1480" height="292" alt="image" src="https://github.com/user-attachments/assets/2501dff9-321f-4397-98cc-466b43617843" />

```python
df.groupby('Outcome').mean()
```
<img width="1480" height="494" alt="image" src="https://github.com/user-attachments/assets/d3149833-b16d-4d43-a3f7-edfe16d19bf2" />

```python
df.groupby(['Pregnancies', 'Outcome']).mean()
```
<img width="1152" height="1282" alt="image" src="https://github.com/user-attachments/assets/39b877f0-ff29-4eda-9f92-e4b7530e4aae" />
<img width="1040" height="106" alt="image" src="https://github.com/user-attachments/assets/3b5a69d4-ede6-42a4-854a-f2e4e6b057d7" />
<img width="1864" height="664" alt="image" src="https://github.com/user-attachments/assets/9fe04d31-9a09-4aed-aa8f-6b02e28880a2" />
<img width="1812" height="998" alt="image" src="https://github.com/user-attachments/assets/e0aead45-0e5b-411c-b57d-13af9c43a358" />
<img width="1348" height="790" alt="image" src="https://github.com/user-attachments/assets/33ff0d02-8a25-4974-9974-773389927c16" />
<img width="1914" height="432" alt="image" src="https://github.com/user-attachments/assets/bf2177d4-5fa5-45cb-9c6c-ccfcb6ccc428" />
<img width="1220" height="990" alt="image" src="https://github.com/user-attachments/assets/b970c534-1b40-46de-98b3-f56bb370f043" />
<img width="1458" height="662" alt="image" src="https://github.com/user-attachments/assets/e2a1df67-6cb0-494b-84d4-85cf4672f461" />

```python
import pandas as pd
df=pd.read_excel("/content/data1.xlsx")

print(df)
df.groupby("sex").mean()
```
<img width="942" height="614" alt="image" src="https://github.com/user-attachments/assets/edf712f4-dd90-42ec-8abd-0a314f68e5e8" />

# Pivot Table
<img width="1598" height="420" alt="image" src="https://github.com/user-attachments/assets/911629bc-bbf3-459b-8875-f8b26fcdec0c" />

```python
pd.pivot_table(df, values="BMI", index='Pregnancies', 
               columns=['Outcome'], aggfunc='mean')
```
<img width="912" height="1202" alt="image" src="https://github.com/user-attachments/assets/7a1c903a-4282-41eb-bab3-4fb3f4614438" />
<img width="1550" height="590" alt="image" src="https://github.com/user-attachments/assets/cffbef38-56a9-480f-9a27-eaa9de853f15" />
<img width="1338" height="686" alt="image" src="https://github.com/user-attachments/assets/b4291c52-8c06-43b5-8968-fbf6d420a0ea" />

<img width="1314" height="626" alt="image" src="https://github.com/user-attachments/assets/f2644310-19b6-471d-853b-5a4d28d6eb5f" />
<img width="1162" height="630" alt="image" src="https://github.com/user-attachments/assets/921d0e4a-af92-40d8-959c-c9d5d8cd9734" />
<img width="1414" height="622" alt="image" src="https://github.com/user-attachments/assets/3234b998-3742-47da-8129-686813cf2bf7" />
<img width="1076" height="524" alt="image" src="https://github.com/user-attachments/assets/4dffa386-429a-4c64-824a-9ed7b675eb9e" />
<img width="1416" height="712" alt="image" src="https://github.com/user-attachments/assets/f6db026c-c792-4ae5-9c79-97afb092db19" />

# Data Visaulisation in Pandas
<img width="1592" height="588" alt="image" src="https://github.com/user-attachments/assets/8e66f5d7-5e84-4165-9e12-271dcdc543ab" />

```python
df[['BMI', 'Glucose']].plot.line()
```
<img width="1244" height="964" alt="image" src="https://github.com/user-attachments/assets/fc1f5b57-c1fb-422a-b2d1-daf9acda84d9" />
<img width="1390" height="158" alt="image" src="https://github.com/user-attachments/assets/4870c283-e279-41e1-be14-030d78dac6c0" />

```python
df.plot.line(subplots=True)
```
<img width="1324" height="962" alt="image" src="https://github.com/user-attachments/assets/399c7801-a740-4bc2-9e0e-e6e70e38a655" />

# Bar plots in Pandas
<img width="1450" height="258" alt="image" src="https://github.com/user-attachments/assets/407065da-ace8-409b-a18d-7dc327f737d8" />

```python
df['Outcome'].value_counts().plot.bar()
```
<img width="1418" height="934" alt="image" src="https://github.com/user-attachments/assets/f3b20877-87e0-426f-af44-2cf696d1a6b4" />
<img width="1500" height="650" alt="image" src="https://github.com/user-attachments/assets/293d8a7e-0d6e-410a-b22c-9792f051d67a" />
