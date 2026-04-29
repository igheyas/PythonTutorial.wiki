source:https://www.w3schools.com/python/pandas/pandas_csv.asp

<img width="1846" height="1104" alt="image" src="https://github.com/user-attachments/assets/0fb056f6-a58c-4bae-85d6-9155f9f23683" />

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.to_string()) 
```
<img width="1432" height="180" alt="image" src="https://github.com/user-attachments/assets/e2240129-5a63-44c0-b1af-f4c299fd419e" />
<img width="1754" height="152" alt="image" src="https://github.com/user-attachments/assets/5d72931f-26bc-4122-a8f6-bee5d5202cee" />

<img width="2230" height="1094" alt="image" src="https://github.com/user-attachments/assets/6f999881-fc31-4531-b9c0-4a6f21d4b700" />
<img width="1762" height="628" alt="image" src="https://github.com/user-attachments/assets/fcac7444-1ba9-4665-a5e0-9888e119cd43" />

```python
import pandas as pd

print(pd.options.display.max_rows) 
```
<img width="924" height="338" alt="image" src="https://github.com/user-attachments/assets/ebfdafdc-95e8-402e-b7e9-2f6c1095163c" />
<img width="1798" height="546" alt="image" src="https://github.com/user-attachments/assets/b2ebf719-65ea-4621-b5bb-8c4a8114efe5" />

```python
import pandas as pd

pd.options.display.max_rows = 9999

df = pd.read_csv('data.csv')

print(df) 
```
<img width="2272" height="1254" alt="image" src="https://github.com/user-attachments/assets/ef4935c5-b5f8-4110-95ee-faaa700adb84" />
