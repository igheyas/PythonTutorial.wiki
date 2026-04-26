Source: https://www.w3schools.com/python/numpy/numpy_random_exponential.asp
<img width="1312" height="716" alt="image" src="https://github.com/user-attachments/assets/6a21d9e5-814a-497c-8b19-e9ee43944895" />

```python
from numpy import random

x = random.exponential(scale=2, size=(2, 3))

print(x)
```
<img width="1118" height="258" alt="image" src="https://github.com/user-attachments/assets/3c5d334b-f95b-42af-9067-fee504d7c381" />
<img width="1038" height="264" alt="image" src="https://github.com/user-attachments/assets/7bfaf8cc-b61f-40a6-a2da-d000b3404287" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.exponential(size=1000), kind="kde")

plt.show()
```
<img width="1628" height="1076" alt="image" src="https://github.com/user-attachments/assets/94396721-3324-456c-8f97-e19846351bd9" />
