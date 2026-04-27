Source: https://www.w3schools.com/python/numpy/numpy_ufunc_lcm.asp
<img width="1510" height="640" alt="image" src="https://github.com/user-attachments/assets/1a8c6e89-1bab-4b55-a677-ac35fa22f2b6" />

```python
import numpy as np

num1 = 4
num2 = 6

x = np.lcm(num1, num2)

print(x)
```
<img width="744" height="414" alt="image" src="https://github.com/user-attachments/assets/d72c0508-54df-47d5-b4ff-f9820157bbad" />
<img width="1778" height="780" alt="image" src="https://github.com/user-attachments/assets/a0d7f344-2eb0-4d85-9d76-e920dcdc0293" />

```python
import numpy as np

arr = np.array([3, 6, 9])

x = np.lcm.reduce(arr)

print(x)
```
<img width="758" height="382" alt="image" src="https://github.com/user-attachments/assets/db49c77a-74d3-435c-8e79-5ee3bcb10461" />
<img width="1468" height="372" alt="image" src="https://github.com/user-attachments/assets/10ee7775-6170-4907-9a57-5590ab77d9dc" />

```python
import numpy as np

arr = np.arange(1, 11)

x = np.lcm.reduce(arr)

print(x)
```
<img width="674" height="370" alt="image" src="https://github.com/user-attachments/assets/f45fe478-cb88-4468-a201-7e7e4859de6e" />
<img width="1482" height="1038" alt="image" src="https://github.com/user-attachments/assets/6984550d-bfa5-4fa9-a76c-dd1fb409c1a7" />
<img width="1006" height="720" alt="image" src="https://github.com/user-attachments/assets/b197054e-2c7c-436b-968c-1ad9465a995c" />
<img width="1622" height="392" alt="image" src="https://github.com/user-attachments/assets/ef621da8-dff3-4c93-8b30-f55550ee0148" />
