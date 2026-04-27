Source: https://www.w3schools.com/python/numpy/numpy_ufunc_logs.asp

<img width="1858" height="404" alt="image" src="https://github.com/user-attachments/assets/95c910b9-2413-434d-86fe-8373a0e52fb8" />

```python
from math import log
import numpy as np

nplog = np.frompyfunc(log, 2, 1)

print(nplog(100, 15))
```

<img width="760" height="330" alt="image" src="https://github.com/user-attachments/assets/deebd15e-9d58-4b28-b414-f3efcf072f15" />
<img width="1788" height="986" alt="image" src="https://github.com/user-attachments/assets/9c8d1f02-a2d7-4ffa-b815-bf6f3c197b83" />
<img width="1390" height="606" alt="image" src="https://github.com/user-attachments/assets/7953bab9-a861-4705-8d28-20bbe0e170fe" />
<img width="1590" height="608" alt="image" src="https://github.com/user-attachments/assets/1120fc32-bfc8-4151-b7ea-39251312aa78" />
<img width="1638" height="706" alt="image" src="https://github.com/user-attachments/assets/a8d5259e-35fd-481d-91bc-ba6522694732" />
