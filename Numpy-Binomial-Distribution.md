Source: https://www.w3schools.com/python/numpy/numpy_random_binomial.asp
<img width="1628" height="374" alt="image" src="https://github.com/user-attachments/assets/d1391bb9-5c3d-4762-9533-54e48b612850" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

data = {
  "normal": random.normal(loc=50, scale=5, size=1000),
  "binomial": random.binomial(n=100, p=0.5, size=1000)
}

sns.displot(data, kind="kde")

plt.show()
```

<img width="1222" height="1160" alt="image" src="https://github.com/user-attachments/assets/e268d871-cdda-45fa-9db0-644a6a120c2b" />
<img width="1716" height="918" alt="image" src="https://github.com/user-attachments/assets/0a4c7b9c-3f85-4b10-a99f-105dce3b7551" />
<img width="1672" height="876" alt="image" src="https://github.com/user-attachments/assets/8457f926-b86f-4cdc-8ed4-cd4146d1779e" />
<img width="1746" height="594" alt="image" src="https://github.com/user-attachments/assets/b4962300-2901-487e-a759-91fe0ebaeaf4" />
<img width="1516" height="1030" alt="image" src="https://github.com/user-attachments/assets/15d534d6-9e47-4087-a912-9df2c79c2edc" />
