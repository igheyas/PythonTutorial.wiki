Source:https://www.w3schools.com/python/numpy/numpy_ufunc_products.asp
<img width="1266" height="660" alt="image" src="https://github.com/user-attachments/assets/377fe67c-e3c4-4b4e-baeb-7888421a853f" />

```python
import numpy as np

arr = np.array([1, 2, 3, 4])

x = np.prod(arr)

print(x)
```

<img width="706" height="364" alt="image" src="https://github.com/user-attachments/assets/3a07c459-5812-4c97-be04-659358c6caeb" />
<img width="866" height="370" alt="image" src="https://github.com/user-attachments/assets/0d59dbd4-f69b-4988-a1dc-ac5dbe15d9ff" />

```python
import numpy as np

arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([5, 6, 7, 8])

x = np.prod([arr1, arr2])

print(x)
```
<img width="812" height="446" alt="image" src="https://github.com/user-attachments/assets/4f2ff451-0488-438b-bfb5-5a6889dc61de" />
<img width="1750" height="812" alt="image" src="https://github.com/user-attachments/assets/40931991-64c6-482b-807c-595bad647d92" />
<img width="1304" height="810" alt="image" src="https://github.com/user-attachments/assets/4d3c796f-d5d6-4e0f-a597-5092517fdecc" />
<img width="1604" height="882" alt="image" src="https://github.com/user-attachments/assets/cd7f3d36-55a2-4a47-975e-67b0a86b4240" />
<img width="1494" height="288" alt="image" src="https://github.com/user-attachments/assets/44d2120a-e57a-4e55-9af7-448556ad1236" />
<img width="1118" height="618" alt="image" src="https://github.com/user-attachments/assets/68b6df0c-09c7-4488-b1cf-3e96382e6a10" />
<img width="994" height="590" alt="image" src="https://github.com/user-attachments/assets/4dd6d2a6-cc68-414e-9649-b227def8ac57" />

```python
import numpy as np

arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([5, 6, 7, 8])

newarr = np.prod([arr1, arr2], axis=1)

print(newarr)
```

<img width="878" height="436" alt="image" src="https://github.com/user-attachments/assets/443a75db-a5b6-4ee8-b87b-2e6fd140bd81" />
<img width="502" height="184" alt="image" src="https://github.com/user-attachments/assets/e35831c2-2c4f-4b92-98b9-5ae5d0021d08" />
<img width="1802" height="896" alt="image" src="https://github.com/user-attachments/assets/ef749cd3-6b59-48e1-bba6-0e01160353a0" />
<img width="994" height="810" alt="image" src="https://github.com/user-attachments/assets/dbe9b7f0-742b-423e-acc4-2b38cb6aac05" />
<img width="858" height="674" alt="image" src="https://github.com/user-attachments/assets/ba9e43b0-b230-4bf4-9125-4e6409ab7e8e" />
<img width="1216" height="540" alt="image" src="https://github.com/user-attachments/assets/f849c8b5-40dd-4f3f-abd8-7707afabdbac" />

```python
import numpy as np

arr = np.array([5, 6, 7, 8])

newarr = np.cumprod(arr)

print(newarr)
```
<img width="650" height="378" alt="image" src="https://github.com/user-attachments/assets/8c444906-76f0-4cd9-ba74-f4fc87468dc9" />

