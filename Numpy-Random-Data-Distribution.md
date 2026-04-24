Source: https://www.w3schools.com/python/numpy/numpy_random_distribution.asp

<img width="1538" height="1012" alt="image" src="https://github.com/user-attachments/assets/828dc556-0eb0-4c67-8ff5-a732f046dfd8" />
<img width="1692" height="646" alt="image" src="https://github.com/user-attachments/assets/cdc45e79-7b62-4d33-95bd-0883721e7e23" />

```python
from numpy import random

x = random.choice([3, 5, 7, 9], p=[0.1, 0.3, 0.6, 0.0], size=(100))

print(x)
```
<img width="1194" height="344" alt="image" src="https://github.com/user-attachments/assets/fe969125-1f00-40d7-a777-caf4f03d7687" />
<img width="1122" height="450" alt="image" src="https://github.com/user-attachments/assets/ae55f0b9-2b4f-434e-af52-47d95b00c837" />

```python
from numpy import random

x = random.choice([3, 5, 7, 9], p=[0.1, 0.3, 0.6, 0.0], size=(3, 5))

print(x)
```
<img width="1196" height="364" alt="image" src="https://github.com/user-attachments/assets/6adaa76b-0afa-4581-bb26-888de5135568" />
