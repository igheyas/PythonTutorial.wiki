Source: https://www.w3schools.com/python/pandas/pandas_dataframes.asp

```python
import pandas as pd
df = pd.DataFrame(
	[[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
	[10, 11, 12]],
	columns=['a', 'b', 'c'])
```
<img width="782" height="538" alt="image" src="https://github.com/user-attachments/assets/77cbc791-d5fe-4fcc-838d-a3a300960c73" />

```python
import pandas as pd

df = pd.DataFrame(
    [[1, 'apple', 3.5],
     [4, 'banana', 6],
     [7, 'cherry', 9.1],
     [10, 'date', 12]],
    columns=['id', 'fruit', 'value']
)
```
<img width="844" height="614" alt="image" src="https://github.com/user-attachments/assets/3189852f-ad3c-416b-b0d0-15dcfd6cccbc" />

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
<img width="1294" height="532" alt="image" src="https://github.com/user-attachments/assets/df4025da-4426-4273-adbc-34c106162996" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

df = pd.DataFrame(data, index = ["day1", "day2", "day3"])

print(df) 
```
<img width="1150" height="682" alt="image" src="https://github.com/user-attachments/assets/a567f6fa-5567-4fa7-9581-6a91797469b6" />
<img width="1596" height="502" alt="image" src="https://github.com/user-attachments/assets/e64687ae-9632-419f-8a1a-49d8d8a6049c" />
<img width="1432" height="530" alt="image" src="https://github.com/user-attachments/assets/57abedae-2960-4946-bf81-39d628de3ea1" />

```python
#refer to the named index:
print(df.loc["day2"])
```
<img width="754" height="260" alt="image" src="https://github.com/user-attachments/assets/2106fe95-e51c-4032-b81e-b70eb4d9a8d1" />
<img width="838" height="398" alt="image" src="https://github.com/user-attachments/assets/64d80776-e4ae-4c4d-8322-94b296174053" />
<img width="1446" height="514" alt="image" src="https://github.com/user-attachments/assets/f53c7e37-4208-4089-9fca-e5e028715db9" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df) 
```
<img width="1232" height="308" alt="image" src="https://github.com/user-attachments/assets/c3cf9d7c-9635-470f-9505-d2553572dcc4" />

#TESTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTT

```python
import pandas as pd
data={"calories":[2000,2500,1500],
      "Height":[5.2,5.6,6.3]}
df=pd.DataFrame(data)
print(df)
a=df.loc[[0,1]]
b=df.iloc[0,1]
c=df.loc[0,"Height"]
print(a)
print("b",b)
print("c:",c)
```
<img width="748" height="856" alt="image" src="https://github.com/user-attachments/assets/6171c126-b529-4cd9-95ee-eca5516e9e8f" />
<img width="1868" height="1054" alt="image" src="https://github.com/user-attachments/assets/9cf5e1f8-86e5-45a3-8e86-1eb5682bc627" />

<img width="1182" height="700" alt="image" src="https://github.com/user-attachments/assets/db7750b4-cd93-4a12-aa77-2ecd2ff7486f" />
<img width="1688" height="1000" alt="image" src="https://github.com/user-attachments/assets/6edf8fe1-f80d-446e-824c-8deaefc74a97" />
<img width="1540" height="644" alt="image" src="https://github.com/user-attachments/assets/a33ecdd5-92b5-4952-98ca-8014f3e9e169" />

# Data Slicing

<img width="1846" height="966" alt="image" src="https://github.com/user-attachments/assets/0dc919dc-aa22-4e4d-9b44-685a99726bd0" />
<img width="980" height="810" alt="image" src="https://github.com/user-attachments/assets/d76e1941-bae1-4ec9-b667-18432b3be58d" />
<img width="1378" height="810" alt="image" src="https://github.com/user-attachments/assets/525261ab-a9ad-4f58-b120-aafb540ec995" />
<img width="1196" height="758" alt="image" src="https://github.com/user-attachments/assets/211effea-f506-485c-a7e7-6a0ba8ae2d2b" />
<img width="1438" height="872" alt="image" src="https://github.com/user-attachments/assets/def6ea3b-72b1-43cf-9969-9f3468a85fbb" />
<img width="1516" height="604" alt="image" src="https://github.com/user-attachments/assets/7794ffc5-4e5c-4b26-8e2b-9a88e77afa32" />
<img width="1060" height="460" alt="image" src="https://github.com/user-attachments/assets/a4072365-c64d-43d8-afb6-b4a5efda4b6e" />
<img width="1782" height="1072" alt="image" src="https://github.com/user-attachments/assets/348097f2-ec54-4009-9657-c4c29d0521e5" />
<img width="1558" height="996" alt="image" src="https://github.com/user-attachments/assets/9e50c225-f7d9-41e8-a863-5b1fac64bbe9" />
