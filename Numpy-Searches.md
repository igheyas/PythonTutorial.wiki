[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Source: https://www.w3schools.com/python/numpy/numpy_array_search.asp
<img width="1242" height="510" alt="image" src="https://github.com/user-attachments/assets/aea9fb78-dab4-4868-8850-09fc41a714f8" />
<img width="872" height="196" alt="image" src="https://github.com/user-attachments/assets/3d5b38f9-079e-4f1e-aa0a-16b4164f4b51" />

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 4, 4])

x = np.where(arr == 4)

print(x)
```
<img width="804" height="328" alt="image" src="https://github.com/user-attachments/assets/84cd9f6e-379b-4525-84e1-9799e655075e" />

<img width="838" height="360" alt="image" src="https://github.com/user-attachments/assets/a32ce9ba-377e-4266-b4f9-c0c5834f0bc0" />

```python
import numpy as np

arr = np.array([10, 14, 93, 41, 8, 7])

x = np.where(arr%2 == 1)

print(x)
```
<img width="792" height="356" alt="image" src="https://github.com/user-attachments/assets/4f4b42ea-1770-45eb-ab64-77c3ff2d2c90" />
<img width="650" height="180" alt="image" src="https://github.com/user-attachments/assets/fd0a55f7-2901-466e-9d3e-7d1b461a75b1" />

```python
import numpy as np

arr = np.array([10, 14, 93, 41, 8, 7])

x = np.where(arr%2 == 0)

print(x)
```
<img width="854" height="352" alt="image" src="https://github.com/user-attachments/assets/26b4841b-9d6f-4246-b94c-89d8e0080027" />

<img width="1910" height="620" alt="image" src="https://github.com/user-attachments/assets/c3dd34aa-e7f0-4aad-be54-19c21317dbcf" />

```python
import numpy as np

arr = np.array([6, 7, 8, 9])

x = np.searchsorted(arr, 7)

print(x)
```
<img width="704" height="334" alt="image" src="https://github.com/user-attachments/assets/31421232-b5f0-4cb9-8e3a-85530bc85e4a" />
<img width="936" height="350" alt="image" src="https://github.com/user-attachments/assets/0095c3a0-90e3-4ed3-9f98-e497b51881b4" />
<img width="1684" height="520" alt="image" src="https://github.com/user-attachments/assets/77d110b2-3e00-4977-abdd-df73e94ea00b" />

```python
import numpy as np

arr = np.array([6, 7, 8, 9])

x = np.searchsorted(arr, 7, side='right')

print(x)
```
<img width="854" height="366" alt="image" src="https://github.com/user-attachments/assets/2ab752fb-47f7-4745-9627-11646caff284" />
<img width="1586" height="498" alt="image" src="https://github.com/user-attachments/assets/fb149494-1a29-41fe-a577-0f6dba08f6b3" />

```python
import numpy as np

arr = np.array([1, 3, 5, 7])

x = np.searchsorted(arr, [2, 4, 6])

print(x)
```

<img width="928" height="368" alt="image" src="https://github.com/user-attachments/assets/7a28281f-288c-4eb5-b39f-8e85387fe668" />

Here first you consider where 2 should be put--after 1 and 1's index is 0 so 2's location index should be 1
Then consider where 4 should be put as if you did not insert 2--for everything just consider original array. so 4 should be after 3. 3's index is 1, so 4's location index should 2.
<img width="1854" height="144" alt="image" src="https://github.com/user-attachments/assets/95bc5bcd-c868-4a89-b040-b8445188a282" />
