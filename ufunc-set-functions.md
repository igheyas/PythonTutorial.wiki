[Back](https://github.com/igheyas/PythonTutorial/wiki/Numpy)


source: https://www.w3schools.com/python/numpy/numpy_ufunc_set_operations.asp

<img width="1894" height="966" alt="image" src="https://github.com/user-attachments/assets/44d85504-23b5-499b-ad72-6d2f0ed927bc" />

```python
import numpy as np

arr = np.array([1, 1, 1, 2, 3, 4, 5, 5, 6, 7])

x = np.unique(arr)

print(x)
```
<img width="1070" height="402" alt="image" src="https://github.com/user-attachments/assets/d6593d2c-a1b4-49f0-8623-29c663820e88" />
<img width="1282" height="412" alt="image" src="https://github.com/user-attachments/assets/33fa7445-0e5c-46aa-bbed-cc7e3252ac61" />

```python
import numpy as np

arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([3, 4, 5, 6])

newarr = np.union1d(arr1, arr2)

print(newarr)
```
<img width="780" height="414" alt="image" src="https://github.com/user-attachments/assets/046f6668-8b1b-49b5-939e-8ec74e653622" />
<img width="1144" height="420" alt="image" src="https://github.com/user-attachments/assets/eee38cd4-e3b7-4547-bc12-de26f20c11a1" />

```python
import numpy as np

arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([3, 4, 5, 6])

newarr = np.intersect1d(arr1, arr2, assume_unique=True)

print(newarr)
```
<img width="1022" height="408" alt="image" src="https://github.com/user-attachments/assets/be8716b2-dda5-4975-9fc0-d649e711ca94" />
<img width="1936" height="214" alt="image" src="https://github.com/user-attachments/assets/64388966-582c-4402-8588-dd93029d1c2e" />

<img width="1606" height="382" alt="image" src="https://github.com/user-attachments/assets/185071ab-e0d3-45ee-ae4a-f7a28ff9d898" />

```python
import numpy as np

set1 = np.array([1, 2, 3, 4])
set2 = np.array([3, 4, 5, 6])

newarr = np.setdiff1d(set1, set2, assume_unique=True)

print(newarr)
```
<img width="1056" height="418" alt="image" src="https://github.com/user-attachments/assets/f7a1f0ae-7ca8-48e7-b2ac-c5c54ddb89c2" />
<img width="1844" height="626" alt="image" src="https://github.com/user-attachments/assets/93cee883-7dbd-4dc7-a1fd-6e4345ee0e4d" />
<img width="1296" height="682" alt="image" src="https://github.com/user-attachments/assets/cea422f4-2fe3-462a-84b4-edfcca72e8bc" />
<img width="1610" height="748" alt="image" src="https://github.com/user-attachments/assets/0779c899-3f63-4736-b730-62e8af9f52c8" />
<img width="1516" height="872" alt="image" src="https://github.com/user-attachments/assets/f610a9ae-862d-49f1-a132-89433373e47a" />
<img width="1092" height="338" alt="image" src="https://github.com/user-attachments/assets/cde8cd38-cf57-4e75-aa52-1b439528c3f6" />
<img width="1710" height="898" alt="image" src="https://github.com/user-attachments/assets/d2f47dd7-f8ac-4ecf-aa44-fadfdfe3955e" />
<img width="1502" height="314" alt="image" src="https://github.com/user-attachments/assets/b1deaf58-5aed-4b0c-a00d-6e73eb48fa05" />
<img width="1850" height="636" alt="image" src="https://github.com/user-attachments/assets/d440d158-f4c5-4114-b088-7d5eb59ffb24" />

```python
import numpy as np

set1 = np.array([1, 2, 3, 4])
set2 = np.array([3, 4, 5, 6])

newarr = np.setxor1d(set1, set2, assume_unique=True)

print(newarr)
```
<img width="1128" height="450" alt="image" src="https://github.com/user-attachments/assets/a37a4ca1-a4ff-43a0-b608-0ab4694d1c04" />
<img width="1872" height="266" alt="image" src="https://github.com/user-attachments/assets/3172cecc-0a33-40fc-9c1d-24599d660d94" />

aaaaaaaaaaaaaaaaaaa
<img width="1740" height="860" alt="image" src="https://github.com/user-attachments/assets/feb66f1b-245c-405b-b1a1-d542378a1016" />
<img width="1388" height="790" alt="image" src="https://github.com/user-attachments/assets/2e0bd245-f71d-4cc4-90e6-e100d843d244" />
<img width="1452" height="912" alt="image" src="https://github.com/user-attachments/assets/98186133-8c4a-436e-89b3-63a204725d95" />
<img width="1270" height="808" alt="image" src="https://github.com/user-attachments/assets/7992d47e-3137-4cb0-b446-45661b12b0ee" />
<img width="1702" height="1032" alt="image" src="https://github.com/user-attachments/assets/b5f55eb0-4fe1-4125-8625-0633fd2ccd25" />
<img width="1880" height="1064" alt="image" src="https://github.com/user-attachments/assets/c8fda0bc-dc60-4dc9-b2bb-b1dd49b4f7c3" />

<img width="1770" height="780" alt="image" src="https://github.com/user-attachments/assets/ffe662f3-b06d-444c-a4ae-58fddaf98ab6" />
<img width="1534" height="794" alt="image" src="https://github.com/user-attachments/assets/f0048284-8ddd-4c1d-9dc5-ad82060db66c" />
<img width="1392" height="480" alt="image" src="https://github.com/user-attachments/assets/4128e321-8b8c-457f-b03b-4767edef441d" />
