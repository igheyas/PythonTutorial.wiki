# V-stack

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax=np.stack((a,b,c),axis=0)
print(ax)
```
<img width="802" height="376" alt="image" src="https://github.com/user-attachments/assets/06e14e5c-fb8d-42b5-ae35-6e0e1c8e5b55" />

# split: axis=0

```python
import numpy as np
an=np.array([[4,5,6,7],[7,9,10,13],[14,15,16,17]])
print(an)
anx=np.array_split(an,3, axis=0)
print(anx)
```
<img width="1370" height="388" alt="image" src="https://github.com/user-attachments/assets/f8ac493d-2f87-4a64-ad0d-ee9ff3946929" />

```python
import numpy as np
an=np.array([[4,5,6,7],[7,9,10,13],[14,15,16,17]])
print(an)
anx=np.array_split(an,2, axis=1)
print(anx)
```
<img width="1168" height="550" alt="image" src="https://github.com/user-attachments/assets/a268a515-345a-48f6-bed0-c60fc9ac7395" />

```python
import numpy as np
an=np.array([[4,5,6,7],[7,9,10,13],[14,15,16,17]])
anx=np.array_split(an,2, axis=2)
print(anx)
```
<img width="1774" height="908" alt="image" src="https://github.com/user-attachments/assets/fe810dae-2bc6-4297-8ab0-48a5ebc223fe" />

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax1=np.stack((a,b,c),axis=1)
print(ax1)

```
<img width="702" height="424" alt="image" src="https://github.com/user-attachments/assets/87b2b8a4-e29e-46af-a910-df96e8bd5e7e" />

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax2=np.stack((a,b,c),axis=2)
print(ax2)

```

<img width="1640" height="848" alt="image" src="https://github.com/user-attachments/assets/903e9a78-a551-4b44-80c0-cecc3c8dd1b2" />

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax3=np.dstack((a,b,c))
print(ax3)
```
<img width="1016" height="426" alt="image" src="https://github.com/user-attachments/assets/e9b0fac9-8712-47c3-b04a-c1cdd50fede7" />

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax4=np.hstack((a,b,c))
print(ax4)
```
<img width="950" height="298" alt="image" src="https://github.com/user-attachments/assets/9f7a8e4a-3493-4c7f-b417-2f997dfdaa59" />

```python
import numpy as np
a=np.array([4,5,6,7])
b=np.array([7,9,10,13])
c=np.array([14,15,16,17])
ax4=np.vstack((a,b,c))
print(ax4)
```
<img width="1012" height="362" alt="image" src="https://github.com/user-attachments/assets/ac1d8461-da06-4d95-8ac4-359d73299824" />

# Creation of a 3D array

````python
import numpy as np
b=np.array([[[4,5,8],[14,15,18],[24,25,28]],[[34,35,38],[44,45,48],[55,57,58]]])
print(b)
```
<img width="1510" height="426" alt="image" src="https://github.com/user-attachments/assets/554f1182-3a43-4e9f-994b-8585c6920cbb" />

```python
print(b)
bzz=np.array_split(b,3,axis=1)
print(bzz)
```
<img width="1174" height="616" alt="image" src="https://github.com/user-attachments/assets/ebb66a61-3d2e-4bc1-8e8f-76ba698ee3f0" />

```python
print(b)
bz=np.hsplit(b,3)
print(bz)
```
<img width="1010" height="628" alt="image" src="https://github.com/user-attachments/assets/2852bd56-1ab4-4043-90c7-69c11cbf2917" />

```python
print(b)
vz=np.vsplit(b,2)
print(vz)
```

<img width="1250" height="558" alt="image" src="https://github.com/user-attachments/assets/9f87404b-4e6d-441f-906e-38485f09e13c" />

```python
print(b)
vz=np.vsplit(b,3)
print(vz)
```
<img width="1792" height="960" alt="image" src="https://github.com/user-attachments/assets/7843576a-2c7a-4507-9632-766d837fb9aa" />

```python
print(b)
dzz=np.array_split(b,3,axis=2)
print(dzz)
```
<img width="1082" height="1004" alt="image" src="https://github.com/user-attachments/assets/80c25487-9e8c-4209-89ff-2a7346185b5c" />

```python
print(b)
dz=np.dsplit(b,3)
print(dz)
```
<img width="988" height="996" alt="image" src="https://github.com/user-attachments/assets/b303dc45-7ab4-4ede-b721-66608b3a3e5b" />


# Creation of a 3D array

```python
import numpy as np
c=np.array([[[2,4,6,8],[12,14,16,18],[22,24,26,28],[31,33,36,38]],[[41,42,43,44],[51,54,55,56],[61,64,65,67],[72,73,76,78]]])
print(c)
```

<img width="2026" height="454" alt="image" src="https://github.com/user-attachments/assets/7e21b964-2367-418b-8263-7717ae2219bb" />

```python
print(c)
cpp=np.array_split(c,2,axis=2)
print(cpp)
```
<img width="1188" height="978" alt="image" src="https://github.com/user-attachments/assets/5754ab9e-361f-4814-a96a-3a8b7f76e29d" />

```python
print(c)
cp=np.dsplit(c,2)
print(cp)
```

<img width="1178" height="1006" alt="image" src="https://github.com/user-attachments/assets/dbda909d-e37a-4e8e-b84e-0d29bc689bf6" />

