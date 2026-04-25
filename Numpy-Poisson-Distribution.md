Source: https://www.w3schools.com/python/numpy/numpy_random_poisson.asp

<img width="1530" height="784" alt="image" src="https://github.com/user-attachments/assets/4d7814de-d699-4e02-9dea-80ed4078a68e" />

```python
from numpy import random

x = random.poisson(lam=2, size=10)

print(x)
```
<img width="784" height="250" alt="image" src="https://github.com/user-attachments/assets/a0bd4328-e94a-4421-b76a-b2172767c96a" />
<img width="1850" height="764" alt="image" src="https://github.com/user-attachments/assets/b441cf26-3c5b-4961-8046-a3386a63e46c" />
<img width="1412" height="742" alt="image" src="https://github.com/user-attachments/assets/190806f4-d419-4f33-a02c-3794959a81f7" />
<img width="1662" height="990" alt="image" src="https://github.com/user-attachments/assets/48fd3588-2a3e-4d02-a6f6-6bc674135220" />
<img width="1736" height="532" alt="image" src="https://github.com/user-attachments/assets/4e7c8798-6ba9-44c8-820a-0d195fce72dd" />
<img width="1680" height="762" alt="image" src="https://github.com/user-attachments/assets/5b6afb45-a464-4aa1-b804-0ef1d859473b" />
<img width="896" height="232" alt="image" src="https://github.com/user-attachments/assets/ef39759d-997c-464f-b4dd-07d8d4d3e1a2" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.poisson(lam=2, size=1000))

plt.show()
```

<img width="1204" height="872" alt="image" src="https://github.com/user-attachments/assets/e4028041-7e19-40f6-816e-a61870bba36f" />
<img width="1630" height="342" alt="image" src="https://github.com/user-attachments/assets/e930ac46-edc1-493b-8e20-f4fbb9d258cb" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

data = {
  "normal": random.normal(loc=50, scale=7, size=1000),
  "poisson": random.poisson(lam=50, size=1000)
}

sns.displot(data, kind="kde")

plt.show()
```
<img width="1184" height="808" alt="image" src="https://github.com/user-attachments/assets/752046e8-aff9-4fb5-9c4f-11a18aa5e831" />
<img width="1398" height="332" alt="image" src="https://github.com/user-attachments/assets/992fd85a-df6a-4df5-9cbc-44a5b6322e6e" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

data = {
  "binomial": random.binomial(n=1000, p=0.01, size=1000),
  "poisson": random.poisson(lam=10, size=1000)
}

sns.displot(data, kind="kde")

plt.show()
```
<img width="1106" height="852" alt="image" src="https://github.com/user-attachments/assets/f60eaf48-3435-4e89-b58b-47f37ea5913a" />
