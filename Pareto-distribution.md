Source: https://www.w3schools.com/python/numpy/numpy_random_pareto.asp
<img width="1312" height="812" alt="image" src="https://github.com/user-attachments/assets/71d0a32c-ae2e-4702-aa1c-8b005c667d1e" />

```python
from numpy import random

x = random.pareto(a=2, size=(2, 3))

print(x)
```
<img width="762" height="336" alt="image" src="https://github.com/user-attachments/assets/2a09f61d-4eec-4fa9-95f1-86b563c5142a" />
<img width="1126" height="284" alt="image" src="https://github.com/user-attachments/assets/89f455db-72bb-4bc6-9e09-949c0545ae67" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.pareto(a=2, size=1000))

plt.show()
```

<img width="1234" height="1186" alt="image" src="https://github.com/user-attachments/assets/90026c6f-d90c-4b8c-99c8-b96f40eae50c" />
