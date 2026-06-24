[Back]( https://github.com/igheyas/PythonTutorial/wiki/SciPy-Tutorial_New)

Source: https://www.w3schools.com/python/scipy/scipy_optimizers.php

# SciPy Optimizers

<img width="1958" height="910" alt="image" src="https://github.com/user-attachments/assets/d345ba33-4e64-4e33-af34-71115dab2b2c" />
<img width="1998" height="916" alt="image" src="https://github.com/user-attachments/assets/4021ce38-0a4e-4df9-8c2e-18e87c54e26b" />

# Explanation of root: Start
<img width="1758" height="908" alt="image" src="https://github.com/user-attachments/assets/242be4b5-0fdb-4dff-8f2d-1908798b1ace" />
<img width="1628" height="1188" alt="image" src="https://github.com/user-attachments/assets/404ab2e2-269e-4f37-a5e8-59bbb1a34f6e" />
<img width="1638" height="832" alt="image" src="https://github.com/user-attachments/assets/177fe8a7-eba6-4b14-b9ce-89c9a2917b29" />
<img width="1672" height="1050" alt="image" src="https://github.com/user-attachments/assets/700c6a16-25bf-4809-a6f9-3dd821bd453d" />
<img width="1620" height="656" alt="image" src="https://github.com/user-attachments/assets/b3964bcb-d001-4679-bb30-7c7eb8c0560d" />

# Explanation of root: Start: End 

<img width="1024" height="250" alt="image" src="https://github.com/user-attachments/assets/8af21555-b9f2-4761-92b8-b6473546e4fc" />

```python
from scipy.optimize import root
from math import cos

def eqn(x):
  return x + cos(x)

myroot = root(eqn, 0)

print(myroot.x)
```
<img width="2632" height="464" alt="image" src="https://github.com/user-attachments/assets/a10d056f-7aa1-4035-9c56-a1face2e24a4" />

# Explanation of the above code: Start
<img width="1806" height="638" alt="image" src="https://github.com/user-attachments/assets/6032b5d4-d0ea-4417-8763-fa30d4986c3a" />
<img width="1714" height="1238" alt="image" src="https://github.com/user-attachments/assets/641e75de-dc81-4475-ae3d-61c346d9f1fe" />
<img width="1806" height="1232" alt="image" src="https://github.com/user-attachments/assets/031f1643-cf0b-4e37-b0d1-2db72fc44d9e" />
<img width="916" height="118" alt="image" src="https://github.com/user-attachments/assets/377f404f-f5cb-4373-a1b0-319e543e5d89" />

```python
from scipy.optimize import root
import numpy as np

def eqn(x):
    return x + np.cos(x)

myroot = root(eqn, 0)
print(myroot.x)

```
<img width="850" height="388" alt="image" src="https://github.com/user-attachments/assets/785bf514-3271-40ed-a619-5088c62b3ffe" />
<img width="1400" height="444" alt="image" src="https://github.com/user-attachments/assets/ab8ea11f-486b-4b0e-97b1-4da881067a74" />

```python
print(myroot)
```

<img width="1074" height="432" alt="image" src="https://github.com/user-attachments/assets/8829c771-22a1-4b10-96b8-c356b92db97d" />

# Explanation of the above code: End