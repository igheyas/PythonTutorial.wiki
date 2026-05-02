Source:https://www.w3schools.com/python/pandas/pandas_cleaning_wrong_format.asp
<img width="1914" height="1024" alt="image" src="https://github.com/user-attachments/assets/b2d697af-d57c-40cb-a6f7-a45c4b85ca74" />
<img width="906" height="1268" alt="image" src="https://github.com/user-attachments/assets/e464643c-f103-4ece-bdcc-86c462320021" />
<img width="970" height="338" alt="image" src="https://github.com/user-attachments/assets/20c9e97d-4a67-4561-a452-257936ef00d0" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

df['Date'] = pd.to_datetime(df['Date'], format='mixed')

print(df.to_string())
```
<img width="1432" height="1326" alt="image" src="https://github.com/user-attachments/assets/9dbdde13-7efb-4c94-b886-52a5681bb1a9" />
<img width="1536" height="500" alt="image" src="https://github.com/user-attachments/assets/a84cf636-4da5-4ba7-9038-17190f85a508" />
<img width="1628" height="588" alt="image" src="https://github.com/user-attachments/assets/7872654b-0dfd-488d-ab31-041c8fc663b4" />
<img width="1472" height="758" alt="image" src="https://github.com/user-attachments/assets/6c1d0521-c211-4210-911d-f6117d5aadb4" />
<img width="1626" height="788" alt="image" src="https://github.com/user-attachments/assets/4d712d94-9278-427d-b72b-9a2157003af5" />
<img width="1410" height="276" alt="image" src="https://github.com/user-attachments/assets/c7bff505-84db-43c9-aba0-30292083bca6" />
<img width="1750" height="180" alt="image" src="https://github.com/user-attachments/assets/54d78f17-96b1-4d9a-ba39-9a2895763488" />
<img width="1832" height="406" alt="image" src="https://github.com/user-attachments/assets/3e1a8764-0c97-4106-8481-b02b07fd6120" />

```python
df.dropna(subset=['Date'], inplace = True)
```
<img width="2390" height="1282" alt="image" src="https://github.com/user-attachments/assets/345fb102-aedf-44d8-b5c7-0dcc4a84d7af" />
