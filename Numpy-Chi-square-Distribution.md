Source:https://www.w3schools.com/python/numpy/numpy_random_chisquare.asp

<img width="1156" height="504" alt="image" src="https://github.com/user-attachments/assets/7697323f-4f61-4c39-ab55-f97dd4d7c59b" />

```python
from numpy import random

x = random.chisquare(df=2, size=(2, 3))

print(x)
```
<img width="2016" height="296" alt="image" src="https://github.com/user-attachments/assets/a5cf8116-d9e9-4ccf-82c0-7c5cb3d65301" />

<img width="878" height="248" alt="image" src="https://github.com/user-attachments/assets/47936770-2646-4379-ace2-3f7c2645ed4b" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.chisquare(df=1, size=1000), kind="kde")

plt.show()
```

<img width="864" height="866" alt="image" src="https://github.com/user-attachments/assets/d404f617-7c10-4e7a-93e7-0c5621060297" />
