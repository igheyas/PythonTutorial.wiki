Source: https://www.w3schools.com/python/numpy/numpy_random_rayleigh.asp
<img width="1342" height="820" alt="image" src="https://github.com/user-attachments/assets/cdba7305-c197-4213-8279-f618c44df86d" />

```python
from numpy import random

x = random.rayleigh(scale=2, size=(2, 3))

print(x)
```
<img width="842" height="346" alt="image" src="https://github.com/user-attachments/assets/80d68fdd-a6ac-4cee-9670-bc0b1bb254a6" />

<img width="1146" height="244" alt="image" src="https://github.com/user-attachments/assets/82d32c09-eefc-4c07-9a9d-a3e1939e418f" />

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sns

sns.displot(random.rayleigh(size=1000), kind="kde")

plt.show()
```
<img width="1280" height="1356" alt="image" src="https://github.com/user-attachments/assets/04a3b08f-2da7-475f-aec9-49fec916135e" />
<img width="1716" height="894" alt="image" src="https://github.com/user-attachments/assets/b19fadc5-a743-453f-a777-22fb281dcca2" />
<img width="1476" height="930" alt="image" src="https://github.com/user-attachments/assets/eb444d77-9a3f-4b52-99ad-49fffe6feb6e" />
<img width="1492" height="556" alt="image" src="https://github.com/user-attachments/assets/f32003f5-064e-4a94-b880-f6ec68e8f448" />
<img width="1818" height="782" alt="image" src="https://github.com/user-attachments/assets/dda82548-24e5-4287-b609-b0b3ec1fcb32" />
