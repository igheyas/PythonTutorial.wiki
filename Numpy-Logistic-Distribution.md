Source: https://www.w3schools.com/python/numpy/numpy_random_logistic.asp

<img width="1252" height="808" alt="image" src="https://github.com/user-attachments/assets/f4d38dd0-81a0-4309-ab30-006fcee2827a" />

```python
from numpy import random

x = random.logistic(loc=1, scale=2, size=(2, 3))

print(x)
```
<img width="856" height="262" alt="image" src="https://github.com/user-attachments/assets/6a4582b5-fb62-4a27-94e2-e64166afa49f" />

<img width="1140" height="276" alt="image" src="https://github.com/user-attachments/assets/8b2d3a22-7418-4a7f-bbe6-50fb7bdec214" />


```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.logistic(size=1000), kind="kde")

plt.show()
```

<img width="942" height="874" alt="image" src="https://github.com/user-attachments/assets/30906abb-1b56-4656-b216-484a593f6959" />
<img width="1588" height="554" alt="image" src="https://github.com/user-attachments/assets/40fe704c-697d-46c7-943d-f7c69d4a247f" />
<img width="1458" height="850" alt="image" src="https://github.com/user-attachments/assets/1e86f49f-ec3e-49ba-b749-291762492c9a" />
<img width="1614" height="824" alt="image" src="https://github.com/user-attachments/assets/d20edd3a-5b06-41f8-9f64-9527eaee1dc3" />
<img width="1536" height="802" alt="image" src="https://github.com/user-attachments/assets/952e754a-3590-4500-9fbd-1cb1816ea37f" />
<img width="1636" height="700" alt="image" src="https://github.com/user-attachments/assets/972d88cc-0429-4333-919b-96ae27470bab" />
<img width="1584" height="358" alt="image" src="https://github.com/user-attachments/assets/57ca83d0-8eff-462e-8bfc-8e419369607f" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

data = {
  "normal": random.normal(scale=2, size=1000),
  "logistic": random.logistic(size=1000)
}

sns.displot(data, kind="kde")

plt.show()

```

<img width="996" height="782" alt="image" src="https://github.com/user-attachments/assets/2270cfbf-5e70-40e4-94dd-f1adffb441cb" />
