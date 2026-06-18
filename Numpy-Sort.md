[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

Source: https://www.w3schools.com/python/numpy/numpy_array_sort.asp
<img width="1634" height="710" alt="image" src="https://github.com/user-attachments/assets/ce311de8-9d61-4470-b57c-399e4bfeda44" />
<img width="318" height="146" alt="image" src="https://github.com/user-attachments/assets/c321824d-1803-49bd-9783-be713e7b32c4" />

```python
import numpy as np

arr = np.array([3, 2, 0, 1])

print(np.sort(arr))
```
<img width="664" height="328" alt="image" src="https://github.com/user-attachments/assets/8dd32c50-e142-4cbf-850f-de9140cd735b" />
<img width="1190" height="436" alt="image" src="https://github.com/user-attachments/assets/e8d42af1-214c-4462-9039-6cd9147cfb9c" />

```python
import numpy as np

arr = np.array(['banana', 'cherry', 'apple'])

print(np.sort(arr))
```
<img width="796" height="300" alt="image" src="https://github.com/user-attachments/assets/21196c37-171b-4dc1-a1c4-8afb2e449f94" />

<img width="594" height="210" alt="image" src="https://github.com/user-attachments/assets/524dacd7-ff33-4b43-aa1b-526182ba7027" />

```python
import numpy as np

arr = np.array([True, False, True])

print(np.sort(arr))
```
<img width="850" height="292" alt="image" src="https://github.com/user-attachments/assets/513a9a2e-1c7c-4bfa-83e0-708a56bd97b0" />
<img width="966" height="372" alt="image" src="https://github.com/user-attachments/assets/be76043b-9591-47c3-be0b-2715d0137f9f" />

```python
import numpy as np

arr = np.array([[3, 2, 4], [5, 0, 1]])

print(np.sort(arr))
```
<img width="768" height="276" alt="image" src="https://github.com/user-attachments/assets/e0d7b00b-a06e-4a1e-bd60-b47520aa80af" />

# sort in descending order
<img width="1542" height="624" alt="image" src="https://github.com/user-attachments/assets/4e923812-ed6d-41aa-8cab-1416ebe74b1b" />

```python
arr = np.array([[3, 2, 4], [5, 0, 1]])

# ascending first, then flip
print(np.sort(arr)[::-1])        # flips rows
print(np.sort(arr)[:, ::-1])     # flips columns (descending within each row)
```

<img width="1004" height="324" alt="image" src="https://github.com/user-attachments/assets/a9f93b4b-0af6-43ca-9a5c-decb8217fb91" />
<img width="1388" height="780" alt="image" src="https://github.com/user-attachments/assets/3937ea01-f54b-46b5-b980-100620beb21e" />
<img width="738" height="122" alt="image" src="https://github.com/user-attachments/assets/7a0e7734-bf76-4656-b0cd-6bea5eba42f0" />

<img width="756" height="148" alt="image" src="https://github.com/user-attachments/assets/ca37fac2-60af-4979-8ffd-223c720b4acf" />

```python
import numpy as np

arr = np.array([[3, 2, 4], [5, 0, 1]])
print(-np.sort(-arr))
```
It will first make everything negative. The negative higher values means lower value. Then sort--so the negative higher values will come first and then we have kept -np.sort--this first negative sign makes everythin positive. 
<img width="762" height="280" alt="image" src="https://github.com/user-attachments/assets/a9402ba9-6cc9-4f4a-84a5-d65bbcd01873" />
<img width="842" height="328" alt="image" src="https://github.com/user-attachments/assets/f55f0213-4f7e-4235-8a7a-12fddf04af71" />
<img width="780" height="284" alt="image" src="https://github.com/user-attachments/assets/e7e717f3-17a0-4f86-922f-7558619e8647" />

```python
import numpy as np

arr = np.array([[3, 2, 4], [5, 0, 1]])
print(np.flip(np.sort(arr)))
```
<img width="782" height="276" alt="image" src="https://github.com/user-attachments/assets/6e4437ba-48b2-4a52-9239-155d1d11a038" />
<img width="1448" height="794" alt="image" src="https://github.com/user-attachments/assets/60a7878c-7374-46d1-8f4b-017c3d920d17" />
