Source: https://www.w3schools.com/python/numpy/numpy_random_multinomial.asp
<img width="1468" height="808" alt="image" src="https://github.com/user-attachments/assets/dbcbd1e7-0fa3-49ac-8f8d-4dbf37f84602" />

Draw out a sample for dice roll:

```python

from numpy import random

x = random.multinomial(n=6, pvals=[1/6, 1/6, 1/6, 1/6, 1/6, 1/6])

print(x)
```
<img width="1072" height="252" alt="image" src="https://github.com/user-attachments/assets/4d0d5cef-bd55-4569-948f-a50f2fa341ab" />

<img width="1534" height="380" alt="image" src="https://github.com/user-attachments/assets/e6b44f6c-19cc-4ac6-88c3-fd94aa7b5153" />

