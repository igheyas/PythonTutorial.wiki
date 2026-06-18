[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)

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

```python
import numpy as np
b=np.array([[[4,5,8],[14,15,18],[24,25,28]],[[34,35,38],[44,45,48],[55,57,58]]])
print(b)
```

<img width="1278" height="424" alt="image" src="https://github.com/user-attachments/assets/c1f84e1a-3b30-4d29-8814-6812bcd4fdeb" />

```python
print(b)
bzz=np.array_split(b,3,axis=1)
print(bzz)
```
<img width="1092" height="622" alt="image" src="https://github.com/user-attachments/assets/cdfe9693-e8a0-49d5-9b36-c4da906bbe57" />

```python
print(b)
bz=np.hsplit(b,3)
print(bz)
```
<img width="1138" height="612" alt="image" src="https://github.com/user-attachments/assets/0c1bc502-004c-4b1a-96c6-85b3143438e4" />


```python
print("b:", b)
print("bz",bz)
bzh=np.hstack((bz))
print(bzh)
```
<img width="1168" height="884" alt="image" src="https://github.com/user-attachments/assets/c187986d-b25b-453a-9a14-b1be696346e8" />


```python
print(b)
vz=np.vsplit(b,2)
print(vz)
```
<img width="1202" height="564" alt="image" src="https://github.com/user-attachments/assets/29bd8e7e-3bb8-4b00-9d37-e20f4d97b0a1" />

```python
print(b)
vz=np.vsplit(b,3)
print(vz)
```
<img width="1924" height="936" alt="image" src="https://github.com/user-attachments/assets/d5548d54-9698-419f-8315-273a2584aee0" />

```python
print("b:", b)
print("vz:",vz)
ae=np.vstack(vz)
print(ae)

```
<img width="1136" height="850" alt="image" src="https://github.com/user-attachments/assets/469bb2f5-406c-4623-97d7-a45afa5ef23c" />


```python
print(b)
dzz=np.array_split(b,3,axis=2)
print(dzz)
```
<img width="1032" height="998" alt="image" src="https://github.com/user-attachments/assets/6860a3f5-5950-48ff-803c-d8e04453c358" />

```python
print(b)
dz=np.dsplit(b,3)
print(dz)
```
<img width="920" height="1006" alt="image" src="https://github.com/user-attachments/assets/385e2b2c-3e29-45a9-82ce-0e65eeb66042" />

```python
print("b:",b)
print("dz:",dz)
sdz=np.dstack(dz)
print(sdz)
```
<img width="990" height="1102" alt="image" src="https://github.com/user-attachments/assets/378e81e1-f889-4006-99b3-5fc306369503" />

```python
print(c)
cpp=np.array_split(c,2,axis=2)
print(cpp)
```
<img width="1304" height="1132" alt="image" src="https://github.com/user-attachments/assets/5c1caadf-7bd8-4807-bca4-8abb243b5d86" />

```python
print(c)
cp=np.dsplit(c,2)
print(cp)
```
<img width="1220" height="1084" alt="image" src="https://github.com/user-attachments/assets/60e9b1e4-e82b-4dc0-aafe-f06fcc027515" />

```python
print(c)
cpp=np.array_split(c,4, axis=2)
print(c)
print(cpp)

```
<img width="694" height="1202" alt="image" src="https://github.com/user-attachments/assets/ef7ec122-2e54-4940-98f0-769450ff8315" />

```python
print(c)
cpp=np.array_split(c,2,axis=2)
print(cpp)
```
<img width="1244" height="882" alt="image" src="https://github.com/user-attachments/assets/49667d8a-98ac-4dfa-bc86-bc241b899582" />

```python
print(c)
cp=np.dsplit(c,2)
print(cp)
```
<img width="1176" height="874" alt="image" src="https://github.com/user-attachments/assets/d1f364ec-071c-4807-9df4-18305c1b658a" />

```python
print(c)
cpp=np.array_split(c,4, axis=2)
print(c)
print(cpp)
```
<img width="848" height="686" alt="image" src="https://github.com/user-attachments/assets/d926bb32-1d85-46aa-81bb-e8adc60e819b" />
<img width="690" height="944" alt="image" src="https://github.com/user-attachments/assets/7d80c102-d5ae-4e20-89d8-743ec7ff3215" />

```python
print(c)
cp=np.dsplit(c,4)
print(cp)
```
<img width="1152" height="1206" alt="image" src="https://github.com/user-attachments/assets/c42880c3-850d-47bd-a66d-3c5a54947761" />

```python
print(c)
cp=np.hsplit(c,2)
print(cp)
```
<img width="1270" height="746" alt="image" src="https://github.com/user-attachments/assets/1b67da62-eb99-4c5c-b6d3-f0c87297703c" />

```python
cq=np.array_split(c,2,axis=1)
print(c)
print(cq)
```
<img width="1224" height="744" alt="image" src="https://github.com/user-attachments/assets/5bd99c58-25d8-494b-9caa-8fb430ee7cdd" />

```python
print(c)
cp=np.hsplit(c,4)
print(cp)
```
<img width="1178" height="742" alt="image" src="https://github.com/user-attachments/assets/c03c91a8-278c-40bf-a907-021174aaec7e" />

```python
cqq=np.array_split(c,4,axis=1)
print(c)
print(cp)
```
<img width="1058" height="670" alt="image" src="https://github.com/user-attachments/assets/e8c5895d-722e-4b1f-9e0b-49ac5158bc39" />

```python
cp=np.vsplit(c,2)
print(c)
print(cp)
```
<img width="1162" height="712" alt="image" src="https://github.com/user-attachments/assets/3ae8b6bc-131d-4c93-87cc-19328c514b39" />

```python
cr=np.array_split(c,2,axis=0)
print(c)
print(cr)
```
<img width="1092" height="676" alt="image" src="https://github.com/user-attachments/assets/379c0562-8e82-4043-96e5-dd096d358990" />

```python
import numpy as np
arr1=np.array([[[2,4,5],[6,8,9],[11,12,13],[14,15,16]],[[21,22,23],[24,25,26],[27,28,29],[30,31,32]]])

arr2=np.array([[[7,8,6],[3,1,5],[17,18,19],[20,21,22]],[[41,42,43],[44,45,46],[47,48,49],[50,51,52]]])
x=np.hstack((arr1,arr2))
print("arr1:",arr1)
print("arr2:",arr2)
print("x:",x)
```
<img width="1032" height="1026" alt="image" src="https://github.com/user-attachments/assets/6f10a1bc-a7a0-424a-96c3-cc45b27da4d4" />


```python
import numpy as np
arr1=np.array([[[2,4,5],[6,8,9],[11,12,13],[14,15,16]],[[21,22,23],[24,25,26],[27,28,29],[30,31,32]]])

arr2=np.array([[[7,8,6],[3,1,5],[17,18,19],[20,21,22]],[[41,42,43],[44,45,46],[47,48,49],[50,51,52]]])
x=np.vstack((arr1,arr2))
print("arr1:",arr1)
print("arr2:",arr2)
print("x:",x)
```
<img width="1002" height="1088" alt="image" src="https://github.com/user-attachments/assets/33a77ff2-bc0c-41d5-b159-eae7066a3734" />

# Practice 1

```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.hstack((a,b))
print(c)
```
<img width="1024" height="358" alt="image" src="https://github.com/user-attachments/assets/3635fe41-cf1a-4982-89af-4ecb2a5741e9" />

```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.stack((a,b), axis=1)
print(c)
```
<img width="1188" height="558" alt="image" src="https://github.com/user-attachments/assets/2da0830a-f91c-4b9f-aed4-71a790fc9241" />


```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.dstack((a,b))
print(c)
```
<img width="1108" height="772" alt="image" src="https://github.com/user-attachments/assets/d56ef07a-4503-49b9-bdc8-2c984301bd79" />

```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.stack((a,b),axis=2)
print(c)
```
<img width="1166" height="746" alt="image" src="https://github.com/user-attachments/assets/0f99a330-e24b-408a-a105-2a0cc5c38407" />

```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.vstack((a,b))
print(c)
```
<img width="1034" height="498" alt="image" src="https://github.com/user-attachments/assets/3e424fbc-b24f-495f-b8ac-b89e51e91d46" />

```python
import numpy as np
a=np.array([[3,4,6,7],[9,10,11,12],[13,14,16,17]])
b=np.array([[23,24,26,27],[39,40,41,42],[43,44,46,47]])
c=np.stack((a,b), axis=0)
print(c)
```
<img width="1144" height="530" alt="image" src="https://github.com/user-attachments/assets/a65a49d1-692f-487b-9ed6-2cd28aec0926" />
