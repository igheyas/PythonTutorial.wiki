source: https://www.w3schools.com/python/numpy/numpy_ufunc_trigonometric.asp
<img width="1734" height="456" alt="image" src="https://github.com/user-attachments/assets/02814efc-01fa-4f09-beca-7fece613ee80" />
<img width="426" height="180" alt="image" src="https://github.com/user-attachments/assets/b192432b-4ff0-48c6-b4ad-0b2cbaa3551e" />

```python
import numpy as np

x = np.sin(np.pi/2)

print(x)
```
<img width="636" height="318" alt="image" src="https://github.com/user-attachments/assets/eb7bec0a-6e45-4f96-928b-a0a4895e00d2" />
<img width="1838" height="1226" alt="image" src="https://github.com/user-attachments/assets/bc1617cc-5bc0-4e5e-8b4a-35201f5352c3" />
<img width="1416" height="394" alt="image" src="https://github.com/user-attachments/assets/b12a4a6a-fc73-481b-8e5f-0d69d539ba88" />
<img width="1524" height="674" alt="image" src="https://github.com/user-attachments/assets/df4c9f8a-d830-4ad2-96fe-0d80d75d95bd" />
<img width="1158" height="622" alt="image" src="https://github.com/user-attachments/assets/9ddc4cdf-5260-4b76-bb05-8a6f2e16e8aa" />
<img width="1040" height="712" alt="image" src="https://github.com/user-attachments/assets/6055d4e0-24ef-4dbb-85c8-f41a68cba7ae" />
<img width="1014" height="990" alt="image" src="https://github.com/user-attachments/assets/41eb5151-8136-4eb8-a5c0-ba9bad232949" />
<img width="1590" height="568" alt="image" src="https://github.com/user-attachments/assets/ce85104a-92a2-43a5-9060-f14d2a40dedd" />
<img width="1476" height="1016" alt="image" src="https://github.com/user-attachments/assets/8a060bb5-0390-4142-a96c-5863e0b39b80" />
<img width="1546" height="634" alt="image" src="https://github.com/user-attachments/assets/aebd9a48-0d92-4d5a-9b7a-abfec0c3a013" />
<img width="1334" height="896" alt="image" src="https://github.com/user-attachments/assets/efcbaf0f-eae7-447c-8c9e-1300f2c22a0e" />
<img width="678" height="206" alt="image" src="https://github.com/user-attachments/assets/81bb2b8e-550f-4780-b767-882ed886d611" />

```python
import numpy as np

arr = np.array([np.pi/2, np.pi/3, np.pi/4, np.pi/5])
print(arr)

x = np.sin(arr)

print(x)
```
<img width="1280" height="476" alt="image" src="https://github.com/user-attachments/assets/06938b4e-72e8-421f-beea-76fa799e52e2" />
<img width="1672" height="620" alt="image" src="https://github.com/user-attachments/assets/acb08c18-db2e-4241-aa29-34ae2b3ee3cb" />
<img width="1634" height="850" alt="image" src="https://github.com/user-attachments/assets/b0886450-3c97-4a36-8af0-fa6b37b0cce6" />
<img width="1512" height="580" alt="image" src="https://github.com/user-attachments/assets/52df0ddc-0a6d-4e37-92e9-88b9bdfc6ff1" />
<img width="1486" height="788" alt="image" src="https://github.com/user-attachments/assets/e51d5c92-b1b3-4b1c-ae00-b5cbbbab2737" />
<img width="1760" height="600" alt="image" src="https://github.com/user-attachments/assets/48bbd47d-9079-46a1-818a-2b13a6ef75e9" />

```python
import numpy as np

arr = np.array([90, 180, 270, 360])

x = np.deg2rad(arr)

print(x)

```
<img width="960" height="430" alt="image" src="https://github.com/user-attachments/assets/27b03b46-74cc-4e8f-a027-a3e610d38aaa" />
<img width="1692" height="444" alt="image" src="https://github.com/user-attachments/assets/fdb5114d-d641-4ab5-b204-0cf836a88070" />

```python
import numpy as np

x = np.arcsin(1.0)

print(x)
```
<img width="660" height="346" alt="image" src="https://github.com/user-attachments/assets/f129434d-fd87-4689-9bce-0b9555bb436a" />
<img width="952" height="364" alt="image" src="https://github.com/user-attachments/assets/2689499a-a375-4ca7-8339-4426f4f6dde5" />

```python
import numpy as np

arr = np.array([1, -1, 0.1])

x = np.arcsin(arr)

print(x)
```
<img width="900" height="390" alt="image" src="https://github.com/user-attachments/assets/49651014-1f60-40aa-9b70-3a07784f32c2" />
<img width="1786" height="492" alt="image" src="https://github.com/user-attachments/assets/6cab5592-5a16-413c-a246-47cbeaf7c196" />

```python
import numpy as np

base = 3
perp = 4

x = np.hypot(base, perp)

print(x)
```
<img width="870" height="432" alt="image" src="https://github.com/user-attachments/assets/5c1b2ccf-18a2-45a3-92f6-d81f55d7984d" />
<img width="1594" height="338" alt="image" src="https://github.com/user-attachments/assets/faf79909-1efe-4184-b514-407970abd2ca" />
<img width="1746" height="694" alt="image" src="https://github.com/user-attachments/assets/1425e42e-aef7-4d0d-ae4f-8210b82ce0fb" />
<img width="1062" height="786" alt="image" src="https://github.com/user-attachments/assets/5cd55807-0482-4785-80ab-ddc50beb3305" />
<img width="1532" height="936" alt="image" src="https://github.com/user-attachments/assets/cf610c0a-641a-4fa3-9057-d22caf710fb9" />
<img width="1462" height="310" alt="image" src="https://github.com/user-attachments/assets/30197e7c-be65-4231-9196-0d4a0e6079cf" />
