Source: https://www.datacamp.com/tutorial/pandas

Source: http://w3schools.com/python/pandas/pandas_intro.asp

<img width="1236" height="844" alt="image" src="https://github.com/user-attachments/assets/f9c97e5c-968d-48eb-bc01-32914699c30f" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a)

print(myvar)

```
<img width="534" height="446" alt="image" src="https://github.com/user-attachments/assets/ff07a19b-2b3c-41f5-8aac-3e243df8e3b5" />
<img width="1928" height="788" alt="image" src="https://github.com/user-attachments/assets/2f38a2de-516a-42d1-a362-ee731dc0eca5" />
<img width="1434" height="516" alt="image" src="https://github.com/user-attachments/assets/ddd4555a-c95c-422a-97ae-27db132cb9f1" />

<img width="1012" height="490" alt="image" src="https://github.com/user-attachments/assets/b2e2a151-b4ca-4964-b792-e29711cacf20" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a, index = ["x", "y", "z"])

print(myvar)
```
<img width="988" height="450" alt="image" src="https://github.com/user-attachments/assets/5299fce0-c6c2-4f65-9474-e849d397200d" />
<img width="1454" height="470" alt="image" src="https://github.com/user-attachments/assets/7fbfd457-5d91-4a48-b93e-ce095d0cf5c0" />
<img width="1558" height="488" alt="image" src="https://github.com/user-attachments/assets/58f52d24-1542-402b-84ee-7eb3a58b8ee0" />
<img width="1586" height="456" alt="image" src="https://github.com/user-attachments/assets/eec880d6-7bc6-412f-8809-a230780eccf9" />

```python
import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories)

print(myvar)
```
<img width="1002" height="450" alt="image" src="https://github.com/user-attachments/assets/59e6787e-3c23-452f-84b8-f9e516443cb4" />
<img width="1968" height="572" alt="image" src="https://github.com/user-attachments/assets/50cbec7b-ad92-4b03-b12c-6120325bb726" />

```python
import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories, index = ["day1", "day2"])

print(myvar)
```

<img width="992" height="388" alt="image" src="https://github.com/user-attachments/assets/0dc9658b-2f72-4f4c-826b-f3aeb0e9143c" />
<img width="1824" height="756" alt="image" src="https://github.com/user-attachments/assets/a3cd70b2-93f2-48ac-8f5d-121490f002c6" />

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
<img width="674" height="584" alt="image" src="https://github.com/user-attachments/assets/e8093994-84c3-45aa-94ec-8cb830175954" />
<img width="1482" height="1044" alt="image" src="https://github.com/user-attachments/assets/220a7f6f-f8e7-40e8-8ef8-d34308c93fbe" />
<img width="1790" height="554" alt="image" src="https://github.com/user-attachments/assets/c0d9c7f9-4767-472f-a600-e5803386f248" />
<img width="1782" height="704" alt="image" src="https://github.com/user-attachments/assets/a692d970-4f5f-4222-9b8e-8330541d2996" />
<img width="1172" height="952" alt="image" src="https://github.com/user-attachments/assets/10e5296a-d4b7-454a-a571-8934636f7f48" />
<img width="1732" height="520" alt="image" src="https://github.com/user-attachments/assets/4dcbb574-31ce-4c23-81e7-eecb3f35f9df" />
<img width="996" height="192" alt="image" src="https://github.com/user-attachments/assets/c974494c-7681-48be-b0c6-dcc58de3b2b3" />

# Data Slicing

<img width="1690" height="1088" alt="image" src="https://github.com/user-attachments/assets/487f9820-0592-4008-ab7a-2367c0f479e0" />
<img width="1112" height="560" alt="image" src="https://github.com/user-attachments/assets/a01bb2b8-4a72-4138-8344-fa7b23397fab" />
<img width="1932" height="874" alt="image" src="https://github.com/user-attachments/assets/57294421-a822-4b0f-8362-db2c308b7285" />

<img width="1806" height="1372" alt="image" src="https://github.com/user-attachments/assets/7eab083c-f705-40cc-bc3c-9351db653121" />
<img width="1702" height="1200" alt="image" src="https://github.com/user-attachments/assets/f59bc6ac-414c-4520-aa08-4bf3c2f3de1e" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df.iloc[1])
```
<img width="872" height="554" alt="image" src="https://github.com/user-attachments/assets/2875aa07-347c-433c-bd9d-5ef761f7bc9e" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390,400],
  "duration": [50, 40, 45,79]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df.iloc[0:2])
```
<img width="834" height="538" alt="image" src="https://github.com/user-attachments/assets/0ad90912-a3b9-49c8-b7db-194a0f7dae06" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390,400],
  "duration": [50, 40, 45,79]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df.loc[0:2])
```
<img width="826" height="572" alt="image" src="https://github.com/user-attachments/assets/293fa9a4-4bb1-42fd-a57c-02040fb9973a" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390,400],
  "duration": [50, 40, 45,79],
  "weight": [500, 400, 455,799]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df.iloc[0:2,0:3])
```
<img width="858" height="594" alt="image" src="https://github.com/user-attachments/assets/2002c066-ace9-49bb-b844-805cb0644f47" />

<img width="1388" height="542" alt="image" src="https://github.com/user-attachments/assets/3ae6a207-2371-4bfd-8347-0a39ae6f27c8" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390,400],
  "duration": [50, 40, 45,79],
  "weight": [500, 400, 455,799]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df['calories'])
```
<img width="764" height="634" alt="image" src="https://github.com/user-attachments/assets/886cdc85-3be1-42cb-92ef-57133150ff89" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390,400],
  "duration": [50, 40, 45,79],
  "weight": [500, 400, 455,799]
}

#load data into a DataFrame object:
df = pd.DataFrame(data)

print(df[['calories','weight']])
```
<img width="704" height="666" alt="image" src="https://github.com/user-attachments/assets/aed6a56c-d0e8-4d8c-9fa1-a506c9883b67" />
<img width="1394" height="744" alt="image" src="https://github.com/user-attachments/assets/4d035512-914b-46e6-87d8-23617ecf8f3c" />
<img width="1316" height="804" alt="image" src="https://github.com/user-attachments/assets/85366685-9c41-4e2f-a1ff-c8562031ef2c" />
<img width="1430" height="742" alt="image" src="https://github.com/user-attachments/assets/802574c8-44a2-4ca5-a508-f8984851fea5" />
<img width="1708" height="950" alt="image" src="https://github.com/user-attachments/assets/23291b56-8cf7-4e99-bc5a-6515ab4cce9d" />
<img width="1186" height="568" alt="image" src="https://github.com/user-attachments/assets/4da54a31-7502-4d96-b96e-c58036e01af6" />
<img width="1000" height="514" alt="image" src="https://github.com/user-attachments/assets/c349b77d-7ae8-44fb-be52-ad4cf01032d5" />
<img width="1598" height="948" alt="image" src="https://github.com/user-attachments/assets/5a649f8a-421b-48ff-8ea2-c01c51d1db9a" />
<img width="1366" height="1336" alt="image" src="https://github.com/user-attachments/assets/1e542e44-088a-4acd-a322-cfabde089d95" />
<img width="1082" height="660" alt="image" src="https://github.com/user-attachments/assets/22913d11-bb3a-4092-a692-4243336aa232" />
<img width="1662" height="806" alt="image" src="https://github.com/user-attachments/assets/7f7d341f-eeec-4227-ba9a-429c58987579" />
<img width="1352" height="408" alt="image" src="https://github.com/user-attachments/assets/54db0646-ceb0-4bbf-a185-95ba9b2cd2e3" />

```python
import pandas as pd
v=pd.read_excel("data.xlsx")
v1=pd.DataFrame(v)
print(v1)
```
<img width="892" height="430" alt="image" src="https://github.com/user-attachments/assets/1bf9f9ba-7026-4b11-b911-a93ff9e5c519" />


```python
import pandas as pd
v=pd.read_excel("data.xlsx")
v1=pd.DataFrame(v)
print(v1)
s1=v1.iloc[1,1]
s2=v1.loc[1,"weight"]
sx1=v1.iloc[0:2,1:3]
sx2=v1.loc[0:2,"Height":"sex"]
print("s1:",s1)
print("s2:",s2)
print("sx1:",sx1)
print("sx2:",sx2)

```

<img width="868" height="1028" alt="image" src="https://github.com/user-attachments/assets/b0617f70-46de-4e17-bf1f-c47ff311cd13" />

