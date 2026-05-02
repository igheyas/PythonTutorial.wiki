Source: https://www.w3schools.com/python/pandas/pandas_plotting.asp
<img width="1458" height="1192" alt="image" src="https://github.com/user-attachments/assets/b3a01fca-47ac-46ec-a1e4-988a512b3073" />
<img width="1026" height="188" alt="image" src="https://github.com/user-attachments/assets/bf3594bf-b519-4f22-8553-78de0cf0e727" />

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv('data.csv')

df.plot()

plt.show()
```
<img width="2370" height="902" alt="image" src="https://github.com/user-attachments/assets/1dc1c6d4-944f-4ff5-98bc-df83505b5782" />
<img width="1220" height="664" alt="image" src="https://github.com/user-attachments/assets/a54b810f-d97e-422e-b854-f98c2c623e57" />

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv('data.csv')

df.plot(kind = 'scatter', x = 'Duration', y = 'Calories')

plt.show()
```
<img width="1204" height="864" alt="image" src="https://github.com/user-attachments/assets/e2d1a2cc-7b13-48c6-9f23-f02248f529a1" />
<img width="1886" height="514" alt="image" src="https://github.com/user-attachments/assets/b577af04-777d-4608-85c2-b8f7c5bc162d" />

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv('data.csv')

df.plot(kind = 'scatter', x = 'Duration', y = 'Maxpulse')

plt.show()
```
<img width="1324" height="876" alt="image" src="https://github.com/user-attachments/assets/b5f3d781-4c32-4e8b-b5be-2d1a77b41395" />
<img width="1518" height="598" alt="image" src="https://github.com/user-attachments/assets/dc7da5bd-b369-4cd5-8506-a39751443d12" />

```python
df["Duration"].plot(kind = 'hist')
```
<img width="1580" height="1170" alt="image" src="https://github.com/user-attachments/assets/d26c77f2-31de-4a58-bbe6-5cf2b7e48fcc" />
