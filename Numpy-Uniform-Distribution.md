Source: https://www.w3schools.com/python/numpy/numpy_random_uniform.asp
<img width="1126" height="822" alt="image" src="https://github.com/user-attachments/assets/7ba182ce-5b6b-4306-878b-9f51172152e3" />

```python
from numpy import random

x = random.uniform(size=(2, 3))

print(x)
```
<img width="834" height="258" alt="image" src="https://github.com/user-attachments/assets/8ac570ea-9ae6-4c89-b9df-4b4e321d3c84" />

<img width="840" height="210" alt="image" src="https://github.com/user-attachments/assets/0b569051-a987-4809-b1cf-3877435f3aad" />

```python

from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.uniform(size=1000), kind="kde")

plt.show()
```

<img width="852" height="766" alt="image" src="https://github.com/user-attachments/assets/4d501a2a-52f9-43bb-a189-9d2a520e17d5" />
