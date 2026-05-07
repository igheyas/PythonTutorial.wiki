Source: https://www.w3schools.com/python/pandas/pandas_series.asp

<img width="1326" height="910" alt="image" src="https://github.com/user-attachments/assets/ea1920ce-4d4e-4b5f-bd5c-c1c63af4e6ad" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a)

print(myvar)
```
<img width="688" height="550" alt="image" src="https://github.com/user-attachments/assets/46475d96-8fee-4dba-a720-d0469888d1a5" />
<img width="1904" height="644" alt="image" src="https://github.com/user-attachments/assets/ccf721a3-6654-4850-bb11-42de9b7af89a" />

```python
print(myvar[0])
```
<img width="630" height="658" alt="image" src="https://github.com/user-attachments/assets/4341d0ca-4ea6-4030-95e2-cb874b61a34b" />
<img width="1088" height="540" alt="image" src="https://github.com/user-attachments/assets/27f8d977-8e75-4059-83dc-bda599b6a2fc" />

```python
import pandas as pd

a = [1, 7, 2]

myvar = pd.Series(a, index = ["x", "y", "z"])

print(myvar)
```

<img width="1046" height="484" alt="image" src="https://github.com/user-attachments/assets/416c0352-9039-46b5-8efe-eb669eae6bef" />
<img width="1394" height="406" alt="image" src="https://github.com/user-attachments/assets/8ef7eccc-66c1-4897-a30b-c55387c1f205" />

```python
print(myvar["y"])
```
<img width="820" height="550" alt="image" src="https://github.com/user-attachments/assets/13e23223-e3d5-4ec8-9d20-2b961e83e85c" />
<img width="1400" height="506" alt="image" src="https://github.com/user-attachments/assets/dfd13cc4-fac2-455b-a97d-2e2be052ecb7" />

```python
import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories)

print(myvar)
```
<img width="1028" height="538" alt="image" src="https://github.com/user-attachments/assets/e5832da9-4a2e-42e5-9975-4109b0635dd4" />
<img width="1922" height="676" alt="image" src="https://github.com/user-attachments/assets/4911baa8-625e-4dae-a376-e61d4f536da1" />

```python
import pandas as pd

calories = {"day1": 420, "day2": 380, "day3": 390}

myvar = pd.Series(calories, index = ["day1", "day2"])

print(myvar)
```

<img width="1152" height="492" alt="image" src="https://github.com/user-attachments/assets/9a7352fb-e76c-4832-9a1f-e3b0a47b8970" />

<img width="1642" height="594" alt="image" src="https://github.com/user-attachments/assets/5dc1e21a-de93-4b8b-aa47-e41e15c4c25e" />

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

myvar = pd.DataFrame(data)

print(myvar)
```
<img width="956" height="608" alt="image" src="https://github.com/user-attachments/assets/67797b5d-7a2e-4556-987e-cacb6b880946" />
<img width="1586" height="456" alt="image" src="https://github.com/user-attachments/assets/c1156039-fd20-4b98-a359-2226e805d55a" />
