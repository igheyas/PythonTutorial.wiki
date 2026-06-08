# Numpy Stacking
# 3D 

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=2)
print(ax)

```
<img width="1352" height="738" alt="image" src="https://github.com/user-attachments/assets/5a047b3b-4af6-4c7a-87d2-982e5a542955" />


```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.dstack((a1,a2))
print(ax)
```
<img width="1294" height="434" alt="image" src="https://github.com/user-attachments/assets/21a1884c-c6e5-4ea5-83ee-ac5e3356150d" />

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=1)
print(ax)

```
<img width="1328" height="728" alt="image" src="https://github.com/user-attachments/assets/6e6f76b8-f4d3-4373-8549-79edb23df34f" />

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.hstack((a1,a2))
print(ax)
```
<img width="1216" height="610" alt="image" src="https://github.com/user-attachments/assets/2aa3cd74-d0f6-495d-991f-df5fe8fd27a0" />

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=0)
print(ax)
```
<img width="1578" height="734" alt="image" src="https://github.com/user-attachments/assets/0bd4381a-17c6-44cc-a8d9-a0f217766029" />


```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.vstack((a1,a2))
print(ax)
```
<img width="1294" height="656" alt="image" src="https://github.com/user-attachments/assets/25874a79-0612-4599-b342-5ad38d4953cf" />

