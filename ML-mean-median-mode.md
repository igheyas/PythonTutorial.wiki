Source: https://www.w3schools.com/python/python_ml_mean_median_mode.asp
<img width="1818" height="1116" alt="image" src="https://github.com/user-attachments/assets/1b14e1ba-0d61-41c6-a871-6632c24939a8" />
<img width="1840" height="1086" alt="image" src="https://github.com/user-attachments/assets/1b350e34-ca4e-41a6-9587-b71e3a1a9394" />

```python
import numpy

speed = [99,86,87,88,111,86,103,87,94,78,77,85,86]

x = numpy.mean(speed)

print(x)
```
<img width="1038" height="406" alt="image" src="https://github.com/user-attachments/assets/6844e7c1-32c1-4873-9b7a-f6947808f63b" />

# Median
<img width="1762" height="1106" alt="image" src="https://github.com/user-attachments/assets/07a3737a-e91b-4234-a71c-1449fa7570bf" />

```python
import numpy

speed = [99,86,87,88,111,86,103,87,94,78,77,85,86]

x = numpy.median(speed)

print(x)
```
<img width="944" height="392" alt="image" src="https://github.com/user-attachments/assets/10a50d00-43a7-450a-a8a1-2589a1b8513b" />
<img width="1750" height="872" alt="image" src="https://github.com/user-attachments/assets/961ac10d-4879-4ca3-9916-e643c60909d7" />

```python
import numpy

speed = [99,86,87,88,86,103,87,94,78,77,85,86]

x = numpy.median(speed)

print(x)

```
<img width="820" height="288" alt="image" src="https://github.com/user-attachments/assets/5b24a5b9-4321-4658-a188-a46ca851c7a9" />

# Mode
<img width="1658" height="836" alt="image" src="https://github.com/user-attachments/assets/1e3280c4-e154-49d5-9fbd-812670fd4d83" />

```python
from scipy import stats

speed = [99,86,87,88,111,86,103,87,94,78,77,85,86]

x = stats.mode(speed)

print(x)
```
<img width="2136" height="656" alt="image" src="https://github.com/user-attachments/assets/087f10b3-8dc4-49c8-b22c-5a29a00ec4ed" />
<img width="1784" height="314" alt="image" src="https://github.com/user-attachments/assets/cec1d102-c7fd-44cc-afde-d4f559db84b9" />
